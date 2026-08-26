Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Manage

Manage covers the mission assurance functions that hold the security program accountable and keep it improving rather than static. Where Protect builds defenses and Operate runs them, Manage governs both, establishing who decides what an acceptable posture is and how that decision is documented and defended. The pillar is organized into three domains. Governance defines the policies, roles, third-party and AI/ML oversight, and authorization artifacts that give the program its structure. Risk analyzes threats and vulnerabilities, records and prioritizes findings, and drives remediation to a resourced conclusion. Compliance collects evidence, monitors control effectiveness, and demonstrates that requirements continue to be met over time. Together these domains translate the PMO ISSE's JSIG-derived, AO-scoped requirements into an oversight structure that the Protect and Operate pillars can be held against.

## GV Governance

Governance establishes the policies, organizational structures, and authorization artifacts that determine how the security program is designed and who is accountable for its decisions. It makes the technical choices in Protect and Operate traceable to a named authority rather than to implicit engineering convention. The domain spans five areas of scope. The security governance structure and policy and awareness capabilities define the policy hierarchy, roles and responsibilities, steering committee, and training that set expectations across the program. Third-party and supply chain governance extends that oversight to vendors and the software and hardware supply chain, including the supply chain risk management plan, and AI/ML governance adds a dedicated approval layer for AI/ML use cases, responsible AI principles, and a governance review board. Authorization management carries the program toward an Authorization to Operate, producing the Security Architecture and Design Document, the Security Implementation Plan, the System Security Plan, categorization, traceability matrix, and Body of Evidence that an AO adjudicates. These capabilities fit together as one accountable line from policy through authorization.

### GV-1 Security Governance Structure

Security Governance Structure is where the program's authority is constituted rather than exercised. It establishes the tiered policy hierarchy that the family-level policy citations made throughout the Protect and Operate pillars resolve to, the security roles the program staffs and the letters that formally confer them, the governing body that adjudicates decisions no engineering team can settle on its own, and the zero trust maturity baseline and roadmap against which the Protect pillar's architecture is measured. Nothing in it is a technical control: what it produces is the authority under which the technical controls elsewhere are selected, resourced, and enforced. It is placed first in the domain because an assessor following any other outcome's mapping far enough arrives at a policy, a role, or a decision made here.

#### GV-1.1 Security Policy Framework

- **Description:** A control citation that defers to the program's overarching policy is worth exactly as much as the document behind it. Establish the tiered policy, standard, and procedure structure that governs security documentation for the program, map each policy in that structure to the JSIG-tailored control families it satisfies, and define the taxonomy and scope statements that fix which policy binds which system, enclave, and population. This is the top of the document tree every plan-type deliverable in the Protect and Operate pillars hangs beneath. What is recorded here remains design intent: the policy documents this outcome produces become evidence only through the separately maintained JSIG traceability artifact and the SSP.
- **NIST Control Mapping:**
  - **PM-1 (partial):** claimed for the organization-wide program plan's structure and its description of the program management and common controls in place, which the policy hierarchy and the control-family mapping below together produce. Its remaining clauses are split by design and tracked jointly: the identification and assignment of roles, responsibilities, and coordination among organizational entities is the sibling Security Roles and Responsibilities, and the periodic review, update, and protection of the plan belong to Policy and Awareness's Policy Lifecycle Management. The senior-official approval clause is retained inside this claim rather than opened as a separate one, since what the sibling Security Governance and Steering Committee supplies there is the forum in which the approval is exercised rather than a second slice of the control. PM-1 has no enhancements in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity, as is true of every policy-and-procedures control cited here.
  - **AC-1 (partial):** the counterpart claim the Identity domain's Account Management Plan (AMP) has been deferring to by name, the pairing disjoint by layer, that plan operationalizing the family's procedures while the family-level policy is issued here.
  - **CM-1 (partial):** paired the same way with the Device and Infrastructure domain's Configuration Management Plan (CMP).
  - **RA-1 (partial), SI-1 (partial):** both paired with the Device and Infrastructure domain's Vulnerability and Patch Management Plan (VPMP), that one plan operationalizing the procedures of both families.
  - **SC-1 (partial):** paired with the Data domain's Key Management Plan (KMP).
  - **MP-1 (partial):** paired with the Data domain's Media Protection Policy and Procedures.
  - **IR-1 (partial):** paired with the Response domain's Incident Response Plan (IRP).
  - **CP-1 (partial):** paired with the Recovery domain's Contingency Plan (CP).
  - **AT-1 (partial), AU-1 (partial), CA-1 (partial), IA-1 (partial), PL-1 (partial), SA-1 (partial), SR-1 (partial):** seven further families claimed here for the policy tier alone, with no procedures counterpart yet anywhere in the framework, each residual recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes rather than treated as satisfied. AT-1's awareness and training procedures await the Policy and Awareness capability's Security Awareness and Training Program, which claims AT-2 through AT-4 without opening AT-1; AU-1's audit procedures the Detection domain's still-bare SIEM Platform capability; CA-1's assessment procedures the Compliance domain's Continuous Monitoring Plan (ConMon) and Control Assessment Scheduling; PL-1's planning procedures the Authorization Management capability's System Security Plan (SSP); SA-1's acquisition procedures Third-Party and Supply Chain Governance's Contract Security Requirements; SR-1's supply chain procedures that capability's Supply Chain Risk Management Plan (SCRM); and IA-1's identity procedures the AMP, which claimed AC-1 without opening IA-1.
  - **Declined:** three policy controls are deliberately not claimed. PE-1 and PS-1 are the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual. PT-1 is left to the Compliance domain's Privacy Program Charter and Policy Development, whose subject is the privacy policy itself rather than the hierarchy it sits in.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a policy framework that names only the enterprise IT estate leaves the control-system enclave and the isolated enclave governed by nothing, which is the failure the scope and applicability activity exists to prevent.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, a hierarchy written around the enterprise IT estate leaving the model estate and the control-system estate governed by nothing.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, every policy-and-procedures control cited here being drawn into every categorization tier's baseline.

##### GV-1.1.1 Policy Framework Structure Definition

- **Description:** Define the tiered structure of the program's security documentation, fixing what a policy, a standard, and a procedure each are, which authority approves each tier, and how a document at one tier cites the tier above it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The distinction that pays downstream is the one between a standard and a procedure: a standard states a mandatory value the program is assessed against, whereas a procedure states the steps a person follows, and programs that blur the two bury assessable requirements inside step lists no assessor reads.

  Machine-enforceable policy is out of scope here and belongs to Policy and Awareness's Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable, which encodes decisions this structure holds rather than restructuring it.

##### GV-1.1.2 Policy-to-Control Mapping

- **Description:** Map each policy and standard in the framework to the JSIG-tailored control families and controls it satisfies, and record the mapping so that a change to the tailored control set identifies the policies that must change with it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is what the outcome's family-level policy claims actually rest on, since a policy nobody has traced to a control family satisfies that family only by assertion. The mapping runs in the opposite direction from the framework's own NIST Control Mapping field: that field starts at an outcome and names the controls it addresses, while this one starts at the AO-tailored control set and asks which policy covers each family, so a family with no policy behind it surfaces as a gap rather than staying invisible.

  Its Event-Driven cadence is deliberate, the mapping being re-run when the AO retailors the control set or applies an overlay rather than on a calendar.

##### GV-1.1.3 Policy Taxonomy and Scope/Applicability Definition

- **Description:** Classify every document in the framework under a defined taxonomy, and write the scope and applicability statement that names which systems, enclaves, environments, and personnel populations each policy binds.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Applicability statements are where a program's least conventional environments are either covered or quietly lost: one written around the enterprise IT estate leaves the control-system enclave and the air-gapped enclave governed by nothing, which is why both populations are named explicitly rather than left to a general clause.

  This activity is what makes the breadth recorded in the outcome's Deployment Type and Affected Components real rather than nominal.

#### GV-1.2 Security Roles and Responsibilities

- **Description:** Security work that is everyone's responsibility is reliably no one's. Name the security functions the program requires, including the ISSO, ISSM, ISSE, and AO roles JSIG uses, state what each is accountable for and which decisions each may make on its own, and bind every named function to a specific position through a responsibility matrix that separates who performs the work from who approves it. Review the result on a cadence, since role structures decay through reorganization faster than any other governance artifact.
- **NIST Control Mapping:**
  - **PM-1 (partial):** claimed for the clause requiring the program plan to include the identification and assignment of roles, responsibilities, management commitment, and coordination among organizational entities, which the sibling Security Policy Framework's own PM-1 claim expressly left here. The designate-an-official clause each policy-and-procedures control carries is discharged through the assignment made here and the letter issued next door, which supports the Security Policy Framework's claims on those controls rather than opening a second set of claims on them.
  - **PM-2 (partial):** claimed for the definitional and assignment half of the appointment obligation: this outcome establishes that a role exists, what it is accountable for, and which position holds it, while the sibling ISSO/ISSM Appointment Letters issues the instrument that actually confers it. Neither satisfies the control alone, so both are partial and tracked together, and PM-2 has no enhancements in SP 800-53 Rev 5. The role titles here are JSIG and DoW vocabulary rather than SP 800-53 vocabulary, and the mapping is to the control's roles and senior-official clauses rather than to any title match.
  - **Declined:** PS-2 is not claimed, position risk designation being the PSO's under JSIG, and what this outcome records is the clearance or qualification a role presumes rather than the designation itself.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every deployment type is listed because accountability is assigned across whatever the program operates, and the control-system estate is among the surfaces most often left unowned, its responsible position sitting outside the security organization.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, the model estate joining the control-system estate as the surface whose responsible position most often sits outside the security organization.
- **Security Impact:** High because an unassigned control has no implementer, and PM-2 applies at every categorization tier.

##### GV-1.2.1 Role Definition for Security Functions

- **Description:** Define each security function the program requires, including the ISSO, ISSM, ISSE, and AO roles JSIG names, stating for each its accountabilities, its decision authority, and the clearance or qualification it presumes.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A definition earns its place by saying what the role decides, not by restating its title: the question a program has to answer is which of the ISSM and the ISSE signs off on a design change, and no control text settles it.

  Roles the PSO owns under JSIG, personnel and physical security among them, are named here as interfaces so the boundary is explicit, but they are defined by the PSO rather than in this document.

##### GV-1.2.2 Role Assignment and RACI/Responsibility-Matrix Documentation

- **Description:** Bind every defined security function to a named position in a responsibility matrix that separates who performs each activity from who approves, is consulted on, and is informed of it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Bind to positions rather than to individuals wherever the program can, since a matrix built on names goes stale the first time someone changes jobs while one built on positions survives it, and the sibling ISSO/ISSM Appointment Letters is where the person currently filling a position is recorded.

  A cell in which the same party is both responsible and accountable for a security decision is what an assessor looks for, and resolving it at authoring time costs far less than resolving it at assessment time.

##### GV-1.2.3 Roles and Responsibilities Periodic Review

- **Description:** Review the role definitions and the responsibility matrix on the program's defined cadence and after any reorganization, contract change, or boundary change, correcting assignments that no longer match how the program operates.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** The review's most useful finding is rarely a corrected name; it is an unowned activity, a responsibility that fell between two positions during a reorganization and stayed invisible until someone read the matrix against the current organization chart.

  A gap that cannot be closed by reassignment, typically because the position no longer exists and has not been refunded, goes to the Risk domain's risk register rather than being left open in the matrix.

#### GV-1.3 ISSO/ISSM Appointment Letters

- **Description:** Formal conferral is what turns a defined role into an accountability someone has accepted in writing. Issue signed appointment letters naming the individual, the role, the systems and boundary the appointment covers, the authority conferred, and the effective date, and maintain a register of every letter in force. Reissue and terminate letters on personnel change so that the register and the responsibility matrix never disagree about who currently holds a role. Letters in force are part of the Body of Evidence (BOE) Compilation the Authorization Management capability assembles.
- **NIST Control Mapping:**
  - **PM-2 (partial):** this outcome holds the second and disjoint slice of the control, and it carries an independent citation rather than being folded into the sibling Security Roles and Responsibilities as a supporting activity because the control's operative verb is appoint, which no amount of role definition discharges. The letter is the instrument that performs it, and the two slices divide cleanly by function: definition and assignment there, conferral and its currency here. PM-2's literal subject is a senior agency information security officer appointed at the organizational level, and where the program operates under such an official appointed above it, that letter is filed in this register rather than reissued; what the program itself confers under JSIG is the ISSM and ISSO appointment, which is the conferral claimed here. PM-2 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity, and the designate-an-official clause the policy-and-procedures controls carry is discharged through these letters in support of the Security Policy Framework's claims on those controls, not as a second claim on them.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every letter names the boundary it covers, and each environment the program operates has an ISSO or ISSM accountable for it, so the register spans the whole footprint rather than the enterprise IT estate alone.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** the letters confer accountability over the systems themselves, so every component class the program fields falls under some appointment, and a class no letter reaches is a class with no named ISSO behind it.
- **Security Impact:** Moderate rather than High because the accountability itself is established by the sibling outcome and is independently visible in the responsibility matrix, leaving this outcome's own contribution the currency and provability of the record; its activities are nonetheless Level 1, since an authorization package without current appointment letters will not be accepted, which is a statement about ATO necessity rather than about posture significance.

##### GV-1.3.1 Appointment Letter Template Development

- **Description:** Develop the appointment letter template, fixing the fields every letter must carry: the individual, the role, the system or boundary the appointment covers, the authority conferred, the responsibilities accepted, the effective date, and the signatures of both the appointing official and the appointee.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Every letter inherits the template's defects, which makes this worth getting right once: a template that omits the covered boundary produces a file of letters unable to answer which system a given ISSO was appointed over, and that is the question an assessor actually asks.

  The appointee's own signature line is not decorative, since a letter the appointee never signed records an intent rather than an acceptance.

##### GV-1.3.2 Appointment Letter Issuance and Tracking

- **Description:** Issue a signed letter for every security role the responsibility matrix assigns, and maintain a register recording each letter's holder, role, covered boundary, effective date, and current status.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the conferral half of the outcome's PM-2 (partial) mapping, and the register is what makes the appointments assessable as a set rather than as a drawer of individual documents.

  Reconcile it against the sibling Role Assignment and RACI/Responsibility-Matrix Documentation output rather than maintaining two independent lists of who holds what: the two disagreeing is the common failure, and the register governs on the question of who currently holds a role.

##### GV-1.3.3 Appointment Letter Renewal/Update on Personnel Change

- **Description:** Reissue or terminate the affected letters whenever an appointee departs, changes position, or has their covered boundary or authority changed, and update the register within the period the program sets.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Termination matters as much as issuance and is the half programs skip: a lapsed letter left in force means the register asserts an accountability nobody holds.

  That is why a departure is worth wiring to this activity through the same personnel trigger the Identity domain's Deprovisioning-on-Termination Automation runs on, rather than discovering it at the next periodic review. Where a role would otherwise sit vacant, issue an interim appointment instead of leaving the position unfilled on paper.

#### GV-1.4 Security Governance and Steering Committee

- **Description:** Decisions that cross team boundaries stall indefinitely when no body has the standing to settle them: a risk acceptance one program element wants and another objects to, or a control the delivery schedule cannot accommodate, sits unresolved until someone with authority adjudicates it. Charter a governance and steering committee with named membership, a stated decision authority, and a standing meeting cadence, hold it to a tracked record of every decision and action item it produces, and give leadership a posture view current enough that the committee is deciding against real numbers. This is the program's risk executive function in practice.
- **NIST Control Mapping:**
  - **PM-29 (partial):** claimed for establishing a risk executive function that views and analyzes risk from an organization-wide perspective and keeps risk management consistent across the program, which is what the charter, membership, and decision-authority activities produce. The appointment of a Senior Accountable Official for Risk Management that the control's other clause requires is made above the program at the organizational level and is recorded in the charter rather than performed here, so the claim stays partial; where the program does make it, the sibling ISSO/ISSM Appointment Letters supplies the instrument. PM-29 has no enhancements in SP 800-53 Rev 5.
  - **PM-6 (partial):** claimed for the leadership-facing measures of performance the dashboard activity develops, monitors, and reports, scoped to the program-level view rather than to the registers behind it, with the Risk domain's Enterprise Risk Posture Dashboard and the Compliance domain's Compliance Posture Dashboard producing the feeder views whose own slices settle when those capabilities are populated. PM-6 has no enhancements in SP 800-53 Rev 5 either.
  - **Declined:** three nearby controls are deliberately not claimed. PM-9 is the Risk domain's, produced by Risk Assessment Methodology and Risk Appetite and Tolerance Definition: this committee consumes the appetite and tolerance thresholds those outcomes set rather than setting them, and the acceptances it grants run through Risk Acceptance Process's authority tiers. PM-31 is the Compliance domain's Continuous Monitoring Plan (ConMon), whose reporting clause is discharged against that plan's own cadence; what is reported here is program posture to leadership, which PM-6 describes more precisely. CA-7 is not reopened, being held extensively across the Protect and Operate pillars for system-level continuous monitoring, and this outcome performs no assessment of its own.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every deployment type is listed because the committee's remit is the program rather than any one surface, and the decisions most likely to reach it, an OT containment restriction or an isolated enclave's inability to host a required service, come from exactly the surfaces a narrower list would drop.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, the committee adjudicating against whatever the program fields rather than against a chosen subset of it.
- **Security Impact:** Moderate, since the committee changes how quickly and how defensibly decisions are made rather than closing a technical exposure, and a program without one still has the AO and the ISSM as decision authorities.

##### GV-1.4.1 Committee Charter and Membership Definition

- **Description:** Charter the committee, stating its purpose, scope, standing membership by position, quorum, and its relationship to the AO, the ISSM, and the program's other decision forums.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Membership is stated by position on the same reasoning the sibling responsibility matrix records for role assignment.

  The charter's most load-bearing clause is the one stating what the committee cannot decide: a body that appears to hold authority the AO actually retains will produce decisions that later have to be unwound, and naming the reserved authorities explicitly costs one paragraph.

##### GV-1.4.2 Meeting Cadence and Decision-Authority Definition

- **Description:** Set the committee's standing meeting cadence and the out-of-cycle escalation path, and define which decisions it makes itself, which it recommends to the AO, and what risk-level, cost, or schedule threshold moves a decision from one tier to the other.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the substance of the outcome's PM-29 (partial) mapping, since what makes a body a risk executive function rather than a status meeting is a defined authority to decide.

  Its thresholds align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a second, competing set, and where the two would disagree the risk tolerance statement governs. An escalation path that works between meetings is what keeps the cadence from becoming the program's critical path.

##### GV-1.4.3 Governance Decision/Action Item Tracking

- **Description:** Record every committee decision and action item with its owner, due date, and current status, and carry open items forward to each subsequent meeting until they close.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** A decision that was made but never written down is indistinguishable at assessment time from a decision that was never made, and this record is what lets an ISSE point at the authority behind an architecture choice years after the meeting.

  Items that resolve into accepted risk are handed to the Risk domain's Risk Acceptance Documentation and Expiration Tracking rather than carried in the committee's log indefinitely, so that an acceptance inherits an expiration date instead of becoming permanent by inattention.

##### GV-1.4.4 Security Program Metrics/Posture Dashboard for Leadership Reporting

- **Description:** Build the leadership-facing dashboard that reports the program's security posture measures, drawing its figures from the risk register, the POA&M, compliance status, and the Operate pillar's detection and response feeds rather than recomputing them.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** It is tagged Visualize as a dashboard that surfaces program posture in a consumable form, and it carries the outcome's PM-6 (partial) mapping, the measures of performance being what it develops, monitors, and reports.

  It aggregates rather than calculates: the Risk domain's Enterprise Risk Posture Dashboard and the Compliance domain's Compliance Posture Dashboard hold the register-level and control-level views, and reproducing their arithmetic here would give leadership two answers to the same question, which is the failure a decision-support view can least afford.

  It is Level 2 because PM-6's reporting obligation can be met by a periodic written report, with the dashboard form strengthening the committee's ability to decide against current rather than quarter-old figures.

#### GV-1.5 Configuration Control Board

- **Description:** A change reviewed and approved by whoever happened to be available is not the coordinated oversight CM-3 requires; the review, approval, testing, and documentation steps Device and Infrastructure's Asset Lifecycle Change Control, Network and Environment's Network Resource Configuration Governance, and the Artificial Intelligence domain's System Prompt Governance each perform still need a standing body behind them that convenes on a defined cadence, holds named authority over the changes routed to it, and can be pointed to when an assessor asks who controls the baseline. Charter a configuration control board with named membership, a stated decision authority, and a standing meeting cadence, distinct from the asset-level review and approval work it oversees, and hold it to a tracked record of the changes and escalations it has coordinated.
- **NIST Control Mapping:**
  - **CM-3 (partial):** claimed for the control's coordination clause, the configuration change control element (committee or board) through which oversight of configuration change control activities is coordinated and which convenes at a defined frequency; this is a disjoint dimension from the review, approve, disapprove, document, and test clauses the framework already holds elsewhere, Device and Infrastructure's Asset Lifecycle Change Control for compute, storage, and platform-service assets, Network and Environment's Network Resource Configuration Governance for network resources, and the Artificial Intelligence domain's System Prompt Governance for the system prompt as its own asset class, each of which is scoped to partial rather than full now that this outcome opens the coordination clause none of the three performed. One board is chartered rather than three, since the coordination-and-oversight function CM-3 describes is a single standing body regardless of how many disjoint asset-scoped review processes route changes to it, and a program that stood up a separate board per asset class would be chartering the same clause three times over. The claim sits in Governance rather than in either asset-scoped domain for the same reason the Security Governance and Steering Committee's does: chartering a body, defining its membership and authority, and keeping its decision record are governance work, while the technical review, testing, and validation the board's decisions set in motion remain where the assets live. The board is narrower and more technical than that committee, which is the program's risk executive function.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the environments listed match the union of the three asset-scoped outcomes this board coordinates rather than the program-wide scope the Steering Committee lists. Cyber-Physical System (OT/ICS) is excluded because none of Asset Lifecycle Change Control, Network Resource Configuration Governance, or System Prompt Governance reaches the OT estate, the first two being governed instead by their own change discipline under IT/OT Zone and Conduit Segmentation and OT/Legacy Passive Monitoring and the third having no system prompt to govern on a control-system inference path with no natural-language interface, on the reasoning its own guidance records.
- **Affected Components:**
  - **Compute, Storage/Database, Application/API:** cited at the parent level, Asset Lifecycle Change Control reaching the whole of each, the union being taken across the same three coordinated outcomes rather than across the program entire.
  - **Routing/Switching Fabric, Network Firewall:** the network surface is cited at the sub-value level for the same reason the union is taken at all, Network Centralization and Standardization, the outcome Network Resource Configuration Governance sits under, being itself scoped to these two rather than to the connectivity fabric entire, so a board coordinating its changes reaches no more than that.
  - **Prompt/Instruction Layer:** the single AI sub-value System Prompt Governance routes here.
- **Security Impact:** Moderate on the same basis the Steering Committee records, the board changing how defensibly and how consistently a change decision is made rather than closing a technical exposure on its own, and a program without one still having the individual asset-scoped review processes functioning, only without a coordinating authority behind them.

##### GV-1.5.1 Board Charter and Membership Definition

- **Description:** Charter the configuration control board, stating its purpose, scope, standing membership by position, quorum, and the authority threshold above which a change escalates to the Security Governance and Steering Committee or the AO.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Membership is stated by position rather than by name for the same reason the sibling Steering Committee's charter is, and should include the asset owners and technical leads whose changes the board reviews alongside the ISSM or ISSE, so the body has both the authority and the technical standing to adjudicate what it is shown.

  The escalation threshold is the clause that keeps the board from either rubber-stamping a change with program-wide risk implications or, in the other direction, referring routine changes upward that it has clear authority to decide itself.

##### GV-1.5.2 Meeting Cadence and Coordination Scope Definition

- **Description:** Set the board's standing meeting cadence, the out-of-cycle path for changes routed through the Emergency Change Process, and which asset-scoped review processes, Asset Lifecycle Change Control, Network Resource Configuration Governance, and the Artificial Intelligence domain's System Prompt Governance among them, route their changes through the board's coordination.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the substance of the outcome's CM-3 (partial) mapping, since the defined convening frequency is what the control's coordination clause names explicitly. A cadence set without regard to the volume of changes it has to clear becomes the bottleneck the emergency path then absorbs by default, which defeats the purpose of having a standard path at all.

  Naming which processes route through the board is what keeps the coordination real rather than nominal: a board that meets on schedule but that no asset-scoped process actually reports to is chartered in name only.

##### GV-1.5.3 Board Decision and Escalation Log

- **Description:** Record every change the board coordinates or escalates, its disposition, and the asset-scoped process it originated from, distinct from the individual change records Asset Lifecycle Change Control and Network Resource Configuration Governance each keep.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** This log is the board's own oversight record rather than a duplicate of either asset-scoped change log; what it shows is that the coordination clause is being exercised in fact, not only chartered on paper, which is the distinction an assessor is checking for when a CCB is named in a change-control narrative but nothing behind the name is producible.

  It is Level 2 because the mandatory obligation is carried by the charter and cadence activities; this log strengthens the evidence behind them rather than gating ATO on its own.

#### GV-1.6 Zero Trust Maturity Assessment and Roadmap

- **Description:** The Protect pillar is named for and built against the DoW zero trust strategy, and a program that has adopted that architecture without measuring itself against it holds an aspiration rather than a plan. Assess current maturity across the reference architecture's pillars, identify the distance between that assessment and the target level the program is required to reach, and sequence the closure work into a roadmap carrying owners, dependencies, and dates. Reassess on a cadence so the roadmap reflects capability actually delivered rather than capability once projected.
- **NIST Control Mapping:** None
  - **Declined:** no SP 800-53 Rev 5 control describes maturity self-assessment against an external reference architecture or the development of a roadmap toward a target maturity level. Zero trust is a DoW strategic and architectural initiative this framework is grounded in (Section 7 of the introduction) rather than a control family, and the catalog's nearest neighbors were each considered and declined. PM-7 and PL-8 cover developing an enterprise architecture and the system's own security architecture, which is the Authorization Management capability's Security Architecture and Design Document (SADD), not an assessment of an existing estate against someone else's model. CA-2 covers assessing implemented controls against the tailored baseline, which is the Compliance domain's Control Assessment Scheduling and Annual Security Review, and a maturity tier is not a control assessment result. SA-8 is held by the Application domain's Security Requirements Definition and is not reopened for a single architectural property, on the reasoning the Data domain's Post-Quantum Cryptography Readiness recorded when it declined the same control. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped and recorded as strategy alignment work, its value sitting upstream of the control mapping rather than inside it: the gaps it produces become work in the Protect and Operate pillars' own outcomes, which do carry citations, and the roadmap is what tells the PMO ISSE which of those to sequence first.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the reference architecture's pillars assume the identity, device, network, application, and data posture the program's enterprise estate presents in each of these. Cyber-Physical System (OT/ICS) is excluded because a fielded controller does not present that posture, and the equivalent maturity work for that estate is the Network and Environment domain's IT/OT Zone and Conduit Segmentation (IEC 62443).
  - **Air-Gapped/Isolated:** retained deliberately, since the reference architecture's assumption of continuously reachable, cloud-delivered policy decision services is exactly the assumption an isolated enclave breaks, and recording that as a scoped deviation is a more useful result there than a permanently unachievable target.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** the surfaces the reference architecture's pillars are written against. OT/ICS Device is excluded for the reason its deployment type is, the pillars assuming an identity, device, and application posture a fielded controller does not present, and AI/ML System is excluded on the same basis, the model-serving path being assessed against the Artificial Intelligence domain's own outcomes.
- **Security Impact:** Moderate

##### GV-1.6.1 Zero Trust Maturity Self-Assessment

- **Description:** Assess the program's current maturity against each pillar of the DoW zero trust reference architecture, evidencing every rating from the Protect and Operate pillars' implemented outcomes rather than from opinion.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A rating sourced from the outcomes the program has actually implemented is defensible and one sourced from a workshop is not, so each pillar score should name the outcomes standing behind it.

  Ratings covering the isolated enclaves are recorded with the scoped deviation the outcome's guidance describes rather than scored against a capability the environment structurally cannot host, which keeps a legitimate architectural constraint from reading as neglect.

##### GV-1.6.2 Target-Level Gap Identification and Roadmap Development

- **Description:** Compare the current maturity assessment against the target level the program is required to reach, and sequence each resulting gap into a roadmap entry with an owner, its dependencies, and a target date.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Express each gap as a named Protect or Operate pillar outcome that is missing or only partly implemented rather than as a score to be raised, so that the roadmap entry and the issue-tracker story it becomes are the same unit of work.

  A gap whose closure requires funding the program does not hold goes to the Risk domain's risk register as recorded exposure with a review date, rather than sitting on the roadmap as perpetually unstarted.

##### GV-1.6.3 Roadmap Progress Tracking and Reassessment

- **Description:** Track roadmap entries to closure and re-run the maturity assessment on the program's defined cadence, updating the roadmap to reflect delivered capability and any revision to the target level.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Reassessment is what separates a roadmap from a one-time briefing slide: the target level itself moves as DoW guidance is revised, and a roadmap measured only against its original target will report success against a standard that no longer applies.

  Progress is reported to the sibling Security Governance and Steering Committee through its posture dashboard rather than through a separate reporting line into leadership.

### GV-2 Policy and Awareness

Policy and Awareness puts the governance structure into circulation and keeps it current. Where the preceding capability constitutes the policy hierarchy, the roles, and the forum that decides, this one runs the machinery around them: the workflow that drafts, approves, publishes, and retires a policy document, the route by which a requirement that cannot be met is deviated from openly rather than quietly, the training that puts each policy in front of the population it binds, and the rules of behavior every user acknowledges before access is granted. Its outcomes are what make a policy a live obligation rather than an artifact filed for an assessor. One boundary is worth naming at the outset: an exception granted here is a bounded deviation from a written requirement, while the residual risk that deviation leaves is carried through the Risk domain's Risk Acceptance Process under that domain's tolerance thresholds.

#### GV-2.1 Policy Lifecycle Management

- **Description:** Every policy the program issues has a date after which it describes a system that no longer exists. Establish the workflow that carries a security policy from draft through review and approval to publication, hold each document to a review cadence and to the event triggers that force an off-cycle revision, and retire or supersede documents so that only one version of a requirement is ever in force. Publish through a version-controlled repository every bound population can actually reach, and encode into machine-enforceable form the subset of policy statements a system can evaluate on its own.
- **NIST Control Mapping:**
  - **PM-1 (partial):** claimed for the slice the sibling capability's Security Policy Framework expressly left here, the periodic review, update, and protection of the program's security policy: that outcome builds the hierarchy, this one keeps it current and controls the copies in circulation, and the two claims are disjoint and tracked jointly. PM-1 has no enhancements in SP 800-53 Rev 5, so the base citation is already the maximum available specificity.
  - **Declined:** the review-and-update clause every policy-and-procedures control carries is discharged through the cadence set here in support of that outcome's claims on AC-1, AU-1, CA-1, CM-1, CP-1, IA-1, IR-1, MP-1, PL-1, RA-1, SA-1, SC-1, SI-1, and SR-1, rather than opening a second set of fourteen claims on them, on the same reasoning Security Roles and Responsibilities applied to the designate-an-official clause. SI-12 is not claimed for the repository, retention of the program's records belonging to the Compliance domain's Compliance Evidence Collection and Retention. CM-3 is not reopened for the approval workflow, its subject being changes to the system rather than to the documents that govern it. No SP 800-53 Rev 5 control describes the authoring of machine-enforceable policy either, so Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable carries no citation of its own: the enforcement points that consume an encoded rule keep their own mappings, among them the Application domain's pipeline gates and the Network and Environment domain's Network Policy Verification, and what is added here is a single authoritative expression of the rule rather than a second enforcement mechanism.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the drafting, review, retirement, and publication activities run identically wherever the program operates, and an isolated enclave changes the distribution path to the repository rather than the obligation to reach it.
  - **Cyber-Physical System (OT/ICS):** the control-system estate is bound by the same policy set and its operators read from the same authoritative repository, though Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable is narrower in applicability than the outcome as a whole, a fielded controller presenting no policy engine to evaluate a rule; the outcome-level value is the union across activities, and the other four apply in every environment listed.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System:** the policy set issued and kept current here governs every estate the program fields, and these are the same surfaces the machine-enforceable subset is expressed against once a statement has a checkable value.
  - **OT/ICS Device:** cited because control-system operators are a bound population that has to be able to reach a current copy through their own enclave's distribution path, not because an encoded rule is evaluated on the device itself.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, PM-1 being drawn into every categorization tier's baseline, and because a policy tier nobody has revised undermines every family-level claim resting on it.

##### GV-2.1.1 Policy Drafting/Authoring Workflow

- **Description:** Define the workflow by which a new or revised security policy is drafted, naming the author, the required contributors, the template each tier uses, and the coordination a draft completes before it enters formal review.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The template is what makes the workflow cheap to run: a drafting process that leaves structure to the author produces a policy set in which no two documents state their scope, their applicability, or their enforcement consequence the same way, and an assessor reads all of them.

  Draft against the tier definitions the sibling capability's Policy Framework Structure Definition fixes rather than deciding at authoring time whether a document is a policy, a standard, or a procedure.

##### GV-2.1.2 Policy Review and Approval Cadence

- **Description:** Set the review cadence each policy tier is held to and the event triggers that force an off-cycle revision, and fix the approval authority that must sign a document at each tier before it takes effect.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review-and-update half of the outcome's PM-1 (partial) mapping, and it is the half an assessor tests directly by asking when a named policy was last reviewed and by whom.

  The event triggers matter more than the calendar: a boundary change, a re-categorization, an AO retailoring of the control set, or a serious incident each invalidate policy content faster than an annual cycle will catch it, so name those triggers explicitly rather than relying on the anniversary.

  Approval runs to the authority the sibling capability's structure definition assigns to that tier rather than to whoever is available to sign.

##### GV-2.1.3 Policy Retirement/Supersession Process

- **Description:** Establish how a policy is retired or superseded, requiring the superseding document to name what it replaces, the retired version to be withdrawn from circulation, and an archived copy to be retained for the period the program sets.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Two versions of the same requirement in force at once is the failure this prevents, and it is more common than an absent policy because retirement is nobody's deliverable.

  Withdrawal has to reach the places users actually read, the shared drives and wiki pages a superseded copy tends to survive on, rather than only the authoritative repository.

  Retaining the archived version is what later lets the program show which rule was in force on the date an event occurred, which is the question an investigation or an adverse action turns on.

##### GV-2.1.4 Policy Publication and Version Control

- **Description:** Publish approved policies to a version-controlled, access-controlled repository every bound population can reach, recording each document's version, effective date, approving authority, and change history.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the protection half of the outcome's PM-1 (partial) mapping, the control requiring the plan be protected from unauthorized disclosure and modification, which is a question of who may publish rather than of who may read.

  Reachability is the design constraint an enterprise repository usually fails: a policy published only to a network an isolated enclave or a control-system operator cannot reach binds a population with no way to read it, so each enclave needs its own distribution path and a means of showing that the copy it holds is current.

##### GV-2.1.5 Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable

- **Description:** Express the subset of policy statements a system can evaluate, such as required configuration values, permitted regions, and mandatory tagging, as version-controlled code that enforcement points consume directly rather than as prose an engineer transcribes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Policy-as-code is a named automation-engineering practice, which is the basis for the Automate discipline here, and it carries no independent control citation for the reason the outcome's guidance sets out.

  The sibling capability's Policy Framework Structure Definition records the relationship from the other side, that this activity encodes decisions the policy structure holds rather than restructuring it, so every rule expressed here traces to an approved policy statement rather than originating in the codebase.

  Only a minority of policy is machine-enforceable, and a program that tries to encode judgment-bearing prose produces rules nobody trusts and everybody overrides; scope it to statements with a checkable value.

  Applicability is narrower than the outcome's Deployment Type suggests, since a fielded controller offers no policy engine to evaluate the rule, and the machine-enforceable slice of control-system policy is carried instead by the Network and Environment domain's IT/OT Zone and Conduit Segmentation (IEC 62443).

#### GV-2.2 Policy Exception Management

- **Description:** A requirement that cannot be met is met on paper whenever the program offers no honest way to say otherwise. Open a route by which a system owner requests a bounded, time-limited deviation from a specific policy requirement, have each request assessed for the risk it creates and approved at an authority proportionate to that risk, and record every granted exception with its scope, its compensating measures, and the date it expires. Enforce those expirations and report on the population as a whole, since the shape of an exception register is the most direct evidence available of where the program's policy set and its operational reality disagree.
- **NIST Control Mapping:** None
  - **Declined:** no SP 800-53 Rev 5 control takes exception or waiver management as its subject, the catalog treating a deviation as a clause inside the control being deviated from rather than as a process in its own right, and the nearest neighbors were each considered and declined. CA-5 and PM-4 are the tempting parallel and are the wrong one: both are the plan of action and milestones, reserved by name for the Risk domain's Plan of Action and Milestones (POA&M), a reservation the Application domain's STIG Risk Tracking records from the other side while holding the application-layer STIG finding register as CA-5 (partial). The distinction this framework relies on is between a proactive, approved, time-bound deviation from a written requirement, which is what is granted here, and reactive remediation planning for a control deficiency an assessment discovered, which is what a POA&M item is; an exception that reaches its expiration without the underlying requirement being met stops being a deviation and becomes a deficiency, and it is handed to the POA&M rather than renewed a third time. CM-6 carries the catalog's closest language in its clause on identifying, documenting, and approving deviations from established configuration settings, but its subject is configuration values and it is held for that scope by the Identity domain's Identity Platform Threat Detection and Hardening and Directory and Tier 0 Infrastructure Hardening and the Application domain's ASD STIG Compliance; a configuration deviation approved under those claims is recorded in this register rather than re-claimed here. PM-9 is not reopened, the risk management strategy belonging to the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning the sibling capability's Zero Trust Maturity Assessment and Roadmap recorded when it did the same; its value to the control mapping is indirect and real, a well-kept exception register being the fastest way to find the controls whose implementation statements in the SSP no longer describe what is deployed.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** a deviation can be requested against any requirement in the tailored set, so the intake, the approval ladder, and the register have to be open to every system owner regardless of where their system runs.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the requests most likely to arrive come from these two enclaves, where a required control frequently has no implementable form and the honest route is a bounded, compensated deviation rather than an implementation statement nobody can support.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** every component class is listed for the same reason every deployment type is, that the requirement being deviated from can bear on any surface the program operates.
  - **AI/ML System, OT/ICS Device:** cited with the rest but carrying the densest share of the register in practice, a fielded model or a vendor-supported controller often offering no form of the required control at all.
- **Security Impact:** Moderate: the outcome closes no technical exposure of its own, but without it the deviations still happen and simply become invisible, which is the condition it exists to prevent.

##### GV-2.2.1 Exception Request and Risk-Based Approval Workflow

- **Description:** Define the exception intake, requiring each request to cite the specific policy requirement being deviated from along with its justification, scope, proposed compensating measures, and requested duration, and route it to an approval authority tiered by the risk the deviation creates.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Requiring a specific requirement rather than a general area is what keeps the register assessable, since an exception written against the hardening standard as a whole can never be checked for closure.

  The approval tiers align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a competing ladder, and a request whose residual risk exceeds the tolerance that alignment sets goes to Risk Acceptance Process instead of being approved at a lower tier.

  A duration is mandatory on every request: an exception granted with no expiry is a policy change made through the wrong instrument.

##### GV-2.2.2 Exception Tracking and Expiration Enforcement

- **Description:** Maintain the register of granted exceptions with each entry's owner, scope, compensating measures, and expiration date, and act at expiry by requiring remediation, re-justification, or escalation rather than letting the entry lapse unnoticed.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Expiration enforcement is the substance of this activity, because an exception register without it is a list of permanent deviations that happen to have dates on them.

  Notify the owner and the approving authority ahead of expiry rather than at it, so the choice among remediation, re-justification, and escalation is made deliberately instead of by default.

  An exception renewed more than once is evidence that the requirement, the architecture, or the tailoring is wrong, and it belongs in front of the sibling capability's Security Governance and Steering Committee rather than in a third renewal.

##### GV-2.2.3 Exception Trend Reporting

- **Description:** Report the exception population on a defined cadence by requirement, control family, owning organization, age, and renewal count, so that concentrations of deviation surface as a design signal rather than as a series of individual approvals.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Cross-Cutting Discipline is None rather than Visualize because what is delivered is a reported determination rather than a view.

  Group the report by requirement rather than by requester, since five teams excepted from the same control is a statement about the control, not about the teams, and it is the one finding this report produces that nothing else in the program will.

  Feed the aggregate into the sibling capability's Security Program Metrics/Posture Dashboard for Leadership Reporting rather than opening a second reporting line to leadership.

  It is Level 2 because the register and its expirations satisfy the mandatory obligation on their own, with the trend report improving the quality of the decisions made against them.

#### GV-2.3 Security Awareness and Training Program

- **Description:** Most of the program's controls are enforced by a system; the ones that are not are enforced by people acting on what they were taught. Give every person with access a general literacy curriculum at onboarding and on an annual cycle thereafter, built around the behaviors a user is the only available sensor for: social engineering, insider threat indicators, and anomalous system activity they are expected to recognize and report. Add role-based curricula for the populations whose mistakes carry more consequence than a general audience's, and reconcile completion against the access roster so the obligation is enforceable rather than merely offered.
- **NIST Control Mapping:**
  - **AT-2 (full):** the framework's first citation of the control, this outcome being the only place a general literacy training obligation is discharged.
  - **AT-2(1) (full):** carried by Simulated Social Engineering Exercise, this capability now running a simulated-event exercise as part of literacy training rather than declining the enhancement as a gap.
  - **AT-2(2) (full):** recognizing and reporting potential insider threat indicators, content the baseline curriculum carries rather than a separate program; the reports it produces are received and worked by the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection under its PM-12 (full) claim.
  - **AT-2(3) (full):** recognizing and reporting social engineering and social mining, likewise a content dimension of the baseline curriculum rather than a program of its own.
  - **AT-2(4) (full):** suspicious communications and anomalous system behavior, the third such content dimension the baseline curriculum carries alongside the base claim.
  - **AT-3 (full):** claimed here by prior reservation: the Response domain's Incident Response Team Structure and Training holds IR-2 for its own population and states that the program's general role-based training obligation sits with this capability, which its team training feeds rather than duplicates, and the same relationship holds for the role-specific instruction every other pillar builds.
  - **AT-4 (full):** the documentation, monitoring, and retention of individual training activity, which has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity.
  - **Declined:** AT-2(5) and AT-2(6) are unclaimed; where the AO tailors either in, the threat content is added to this curriculum, drawn from the Risk domain's Threat Landscape Monitoring, rather than given an outcome of its own. AT-3(1) and AT-3(2) are not claimed, environmental and physical security training being the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual. AT-3(3) is not claimed either, hands-on exercises for the population most in need of them running under the Response domain's IR-3(3) claim, and AT-3(5) is left to the Compliance domain's Privacy Program Management, which determines the personnel processing personally identifiable information and the content their instruction requires, delivered through this outcome's curricula. AT-1 is not claimed here: the framework issues family-level policy and procedures controls through the sibling capability's Security Policy Framework hierarchy rather than in the operational capability, and AT-1 is now among the families that outcome claims for the policy tier, its procedures counterpart still absent from the framework and recorded as a gap there rather than here, the same treatment Security Policy Framework already applies to AU-1, CA-1, PL-1, SA-1, SR-1, and IA-1.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the general literacy obligation attaches to every person with access wherever the program operates, and the role-based curricula are written per estate rather than once against an enterprise norm.
  - **Cyber-Physical System (OT/ICS):** listed because the populations the role-based curricula name include control-system operators, whose instruction has to be written against the equipment they actually touch.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** the baseline curriculum reaches every user of every surface, and the privileged administrator and developer curricula are written against these estates specifically.
  - **AI/ML System, OT/ICS Device:** cited on the strength of Role-Based Specialized Training alone, model developers and control-system operators being the populations a narrower list would drop and the ones whose reporting line most often sits outside the security organization.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, AT-2, AT-3, and AT-4 each being drawn into every categorization tier's baseline.

##### GV-2.3.1 Baseline Security Awareness Training

- **Description:** Deliver the general literacy training every person with system access completes at onboarding and annually thereafter, covering the program's rules of behavior, its reporting paths, and the recognition of social engineering, insider threat indicators, and anomalous system behavior.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AT-2, AT-2(2), AT-2(3), and AT-2(4) claims, and the content dimensions those three enhancements name are what keep it from being an annual click-through.

  Refresh the material on the program's cycle and after any incident whose cause a user could plausibly have recognized, since a curriculum that never changes teaches its audience that the obligation is ceremonial.

  Delivery into an isolated enclave needs a locally hosted course rather than a link to an enterprise learning platform, and the annual obligation applies to that population identically.

##### GV-2.3.2 Simulated Social Engineering Exercise

- **Description:** Run a simulated phishing or social-engineering exercise against the user population on a defined cadence, and target follow-up training at the individuals and units each round identifies rather than revising the general curriculum alone.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AT-2(1) (full) mapping, previously declined and recorded as a gap.

  Cross-Cutting Discipline is recorded as None rather than Automate: a phishing-simulation platform may script and deliver the exercise, but what it delivers is a human-crafted pretext assessing human judgment rather than a tool-driven check replacing manual review, the same reasoning this framework applies elsewhere in declining to tag penetration testing and red teaming as Automate, and delivery through a tooled platform does not change the substance being assessed.

  Results feed back into Baseline Security Awareness Training's curriculum and into Training Completion Tracking and Enforcement's individual record, so a person who repeatedly fails the exercise receives targeted refresher content rather than being counted alongside a population that passed.

  It is Level 2 because the baseline literacy curriculum already satisfies AT-2's mandatory obligation on its own; the simulated exercise strengthens the program's evidence that the training actually changes behavior rather than gating ATO by itself.

##### GV-2.3.3 Role-Based Specialized Training

- **Description:** Establish and run the role-based curricula the program's higher-consequence populations complete before their role is authorized and on the cycle thereafter, covering privileged administrators, developers, control-system operators, and the personnel who build and operate the program's models.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AT-3 (full) mapping and is the general role-based obligation the Response domain's Incident Response Team Structure and Training defers to by name; specialized instruction other pillars build for their own populations is delivered as curricula under this activity rather than as parallel training programs with their own records.

  Before authorizing access is the operative timing, which means a curriculum has to exist before the role is filled rather than being assembled after the first cohort is already working.

  The populations easiest to miss are those whose reporting line sits outside the security organization, control-system operators and model developers in particular, and their instruction has to be written against the equipment and artifacts they actually touch rather than against enterprise systems.

##### GV-2.3.4 Training Completion Tracking and Enforcement

- **Description:** Track individual completion of the baseline and role-based curricula against the program's access roster, retain the records for the period the program sets, and apply the access consequence policy defines when the obligation goes unmet.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AT-4 (full) mapping, whose obligation is documenting, monitoring, and retaining individual training activity rather than delivering the training itself.

  Reconciling against the access roster rather than against the roster the learning platform holds is what turns a record into an enforceable control, since the population that never enrolled is invisible in any report the platform can produce on its own.

  The consequence for non-completion has to be stated in policy and then actually applied, which in practice means account suspension executed through the Identity domain's account lifecycle machinery rather than a reminder sequence with no terminus.

#### GV-2.4 Rules of Behavior and Acceptable Use Policy

- **Description:** Holding a user to a limit presumes the user was told the limit in writing and said so. Author the rules of behavior and the acceptable use provisions stating what a person with access may and may not do, including the handling of organizational information, the use of external sites and social media, and the prohibition on using organization-issued identifiers and authenticators to create accounts elsewhere. Collect a documented acknowledgment from every individual before access is authorized, re-collect it on the program's cycle and whenever the rules are revised, and give non-acknowledgment and violation a defined escalation path.
- **NIST Control Mapping:**
  - **PL-4 (full):** the framework's first citation of the control, whose elements map onto this outcome's activities almost one for one: establishing and providing the rules is Rules of Behavior Drafting and Publication, the documented acknowledgment before access is authorized and the re-acknowledgment on revision are User Acknowledgment Collection and Tracking, and the review and update of the rules runs on the cadence Policy Lifecycle Management's review activity sets for this document alongside the rest of the policy set.
  - **PL-4(1) (full):** the acceptable use half of this outcome is precisely that enhancement's subject: restrictions on social media and external sites, on posting organizational information publicly, and on using organization-provided identifiers and authenticators to create accounts on external applications. A program whose rules stop at system usage and say nothing about external sites should not carry the PL-4(1) claim, and the drafting activity is where that content is either written or knowingly omitted.
  - **Declined:** PS-6 is the closest neighbor, its subject being the access agreements an individual signs, but the PS family is the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope; PL-4 is the planning-family control whose subject is the rules themselves, which is what this outcome authors. PS-8 is declined on the same basis for the sanctions a violation draws, the escalation activity here carrying the security-side referral rather than the personnel action that follows it. AC-8 is not claimed here: the logon banner is a technical notification configured on the system rather than the rules document, and it is claimed instead by the Protect pillar's Identity domain, User Authentication Controls outcome, whose System Use Notification Banner Configuration activity implements it. PL-1 is not reopened, the planning family's policy tier being held by the sibling capability's Security Policy Framework.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** one rules set binds every person with access to anything the program operates, and the acknowledgment gates provisioning identically wherever the systems that access reaches are hosted.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the acknowledgment most often missing is the control-system operator's or the vendor engineer's, whose access arrived through a path the enterprise onboarding process never touched.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the rules bind the person rather than the surface, and there is no estate whose users the document exempts from acknowledging them.
- **Security Impact:** High on the baseline-compliance clause of the rating scale: PL-4 is drawn into every categorization tier's baseline, and an unacknowledged rule set is what an adverse action against a user founders on.

##### GV-2.4.1 Rules of Behavior Drafting and Publication

- **Description:** Write the rules of behavior and their acceptable use provisions, stating the responsibilities and expected behavior for information and system usage, the restrictions on external sites, social media, and public posting, and the prohibition on reusing organization-issued identifiers and authenticators elsewhere, then publish them where every bound population can reach them.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the establish-and-provide element of the outcome's PL-4 (full) mapping and the whole of its PL-4(1) claim.

  Write for the reader rather than for the assessor: a rules document a user cannot finish is one they will acknowledge without reading, which forfeits the acknowledgment's entire evidentiary value and is the most common defect in the artifact.

  Publication and versioning run through Policy Lifecycle Management's repository rather than a separate distribution, so that the exact version an individual acknowledged can be identified later.

##### GV-2.4.2 User Acknowledgment Collection and Tracking

- **Description:** Collect a documented acknowledgment from each individual that they have read, understood, and agree to abide by the rules before their access is authorized, and re-collect it on the program's defined cycle and whenever the rules are revised.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the acknowledgment and re-acknowledgment elements of the outcome's PL-4 (full) mapping, and before authorizing access is a sequencing requirement rather than a preference, which puts the acknowledgment inside the provisioning path the Identity domain's account lifecycle machinery runs instead of in a parallel process that catches up afterward.

  Record which version each individual acknowledged, since a re-acknowledgment obligation triggered by revision is unenforceable against a record that says only that the person once signed something.

  Populations onboarded outside the enterprise process, vendor engineers and control-system operators among them, are the ones this record most often misses.

##### GV-2.4.3 Non-Acknowledgment/Violation Escalation Workflow

- **Description:** Define the escalation path for an individual who has not acknowledged the rules within the required period or is found to have violated them, naming the access consequence, the security-side referral, and the point at which the matter leaves the security organization.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** The workflow's boundary is the part worth fixing in writing: the security organization withholds or suspends access and refers the matter, while any personnel action or sanction runs through the PSO's own process under JSIG, which is why the outcome declines PS-8.

  A violation indicating deliberate misuse rather than error is handed to the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection investigation workflow rather than resolved as an access-administration matter.

  Non-acknowledgment is the more common case and needs a terminus: a reminder sequence with no access consequence produces a standing population of unacknowledged users, which is the condition the outcome's PL-4 claim cannot survive.

### GV-3 Third-Party and Supply Chain Governance

Most of what a program fields, it did not build, and every control in the Protect and Operate pillars is layered on top of components someone else designed, manufactured, and delivered. This capability governs the parties on the far side of that boundary: the vendors whose security posture the program inherits along with their products, the contracts that are the only instrument through which a requirement reaches an organization the program has no authority over, the concentration and provenance exposure the resulting supply chain carries, and the supply chain risk management plan (SCRM) that consolidates the whole of it. Its layer is organizational and contractual rather than technical, and the technical supply chain work is deliberately not repeated here. Composition records, component acceptance, build provenance, and artifact signing belong to the Application domain's Development and Continuous Integration capability, through SBOM Generation and Enrichment, Vendor SBOM Intake, Dependency Review, Build Provenance and Attestation (SLSA), and Image Signing, and their model-estate counterparts belong to the Artificial Intelligence domain, through AI-BOM Generation, Model Provenance and Integrity Verification, and Trusted Model Registry Source Validation. What none of those outcomes can do is oblige a supplier to disclose anything, qualify the supplier in the first place, or reach hardware that never passes through a build pipeline, which is where this capability begins.

#### GV-3.1 Vendor Security Risk Assessment

- **Description:** A vendor's security posture becomes the program's the moment its product is fielded, and none of that transfer is visible from inside the boundary. Assess each vendor in the program's general supplier population against a defined security questionnaire, tier the population so that assessment depth and reassessment frequency follow the consequence of a vendor's compromise rather than the value of its contract, and drive the findings each assessment returns to a tracked disposition. What this produces is the record that makes a supplier decision reviewable later, when the question is no longer whether to onboard the vendor but why the program ever did.
- **NIST Control Mapping:**
  - **PM-30(1) (partial):** claimed for the prioritization and assessment of suppliers of critical or mission-essential products and services, which the tiering and questionnaire activities perform; the identification half of that enhancement, determining which components and services are critical in the first place, is held by the sibling Supply Chain Risk Assessment and Dependency Mapping, and the two are tracked together.
  - **SR-6 (partial):** claimed as a fourth slice, disjoint by population from the three the Protect pillar's Artificial Intelligence domain already holds: Model Selection and Justification assesses the supplier of a model or pretrained checkpoint before adoption, Label Integrity Verification assesses an external labeling supplier, and Third-Party/Foundation Model API Dependency Governance performs the recurring review of a foundation-model API vendor. This outcome holds the general supplier population none of them reaches, and the relationship is additive rather than alternative: an AI/ML vendor is assessed here on the same baseline as any other supplier and then receives the model-specific scrutiny those outcomes and the sibling AI/ML Governance capability add on top. All four are partial and tracked together, since the control's obligation is to assess and review supply chain risks associated with suppliers at a defined frequency and no one population discharges it. The base is cited on the reasoning those three outcomes already recorded, SR-6(1) addressing testing and analysis of delivered elements rather than review of the supplier, and testing a delivered element is work the Application and Artificial Intelligence domains perform under their own claims.
  - **Declined:** SA-9 is not claimed here: its subject is the external system service specifically rather than the supplier population generally, and it is held by the sibling Contract Security Requirements for the compliance obligation and its monitoring, and by the Artificial Intelligence domain's foundation-model API outcome for that vendor. CA-5 and PM-4 are not claimed by the remediation-tracking activity, both being the plan of action and milestones, reserved by name for the Risk domain's Plan of Action and Milestones (POA&M); a vendor finding the program cannot close through the vendor becomes an accepted risk or a POA&M item there rather than a second plan of action maintained here.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the supplier population supplies the whole estate, and the vendors most often assessed by nobody are the ones behind the control-system equipment and the isolated enclave, whose procurement frequently runs outside the enterprise vendor process.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because a supplier stands behind every class the program fields, and the questionnaire, tier criteria, and findings register apply to a vendor without regard to which of them its product lands in.
- **Security Impact:** Moderate rather than High, because the assessment informs and constrains a supplier decision without preventing anything itself, and the program's compensating position is that anything a vendor delivers still passes the technical acceptance gates the Protect pillar operates. SR-6 is allocated to the Moderate and High baselines rather than to Low, so a Low-categorized program carries this outcome only where the AO tailors the control in.

##### GV-3.1.1 Vendor Security Questionnaire/Assessment Process

- **Description:** Establish the security questionnaire and assessment process every vendor completes before onboarding, fixing the questions asked, the evidence and attestations accepted in place of an answer, the reviewer who adjudicates the response, and the disposition that lets an engagement proceed.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the assessment element of the outcome's SR-6 (partial) mapping. Accepting an independent audit report or a recognized certification in place of a completed questionnaire is worth building in deliberately, because a questionnaire the vendor's sales team answers from a template is the most common form this artifact takes and the least informative; naming which third-party attestations substitute for which sections is what keeps the process proportionate without making it ceremonial.

  Foreign ownership, control, or influence and the vendor's own subordinate suppliers are the two subjects an assessment most often omits and an AO most often asks about, and both belong in the question set from the first version rather than being added after the first finding.

  What this activity owns for FOCI is narrower than it sounds: recording a vendor's disclosed FOCI status and the state of any DCSA-issued mitigation instrument (a Special Security Agreement, Board Resolution, Voting Trust, or Proxy Agreement) as a risk-tiering input, not the determination or mitigation itself, which is a facility-clearance process the PSO and DCSA own under JSIG (Section 1.2 of the introduction) rather than a technical risk assessment this outcome performs.

##### GV-3.1.2 Vendor Risk Tiering and Periodic Reassessment

- **Description:** Define the criteria that place each vendor in a risk tier, covering the sensitivity of the data it handles, the access its products or personnel hold, and the mission consequence of its failure, and set the reassessment frequency each tier carries so that the highest-consequence suppliers are revisited on a schedule rather than at renewal.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the recurring-review element of the outcome's SR-6 (partial) mapping and the prioritization element of its PM-30(1) (partial) mapping.

  Tiering by contract value is the failure mode worth naming, since the supplier with the smallest invoice is routinely the one with the widest access, and a tier model that produces that inversion will be ignored by the people it is meant to direct.

  Reassessment on a tier's cadence rather than at contract renewal is the operative distinction: renewal cycles are set by procurement for reasons unrelated to risk, and a multi-year agreement otherwise means a vendor is assessed once and then trusted indefinitely.

##### GV-3.1.3 Vendor Assessment Findings Remediation Tracking

- **Description:** Record every finding an assessment or reassessment returns with its severity, the vendor commitment and date attached to it, and its current state, and escalate a finding the vendor will not or cannot close to the risk decision that either accepts it or ends the engagement.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control claim beyond the outcome's, on the reasoning the outcome records for CA-5 and PM-4.

  It has a terminus the other tracking registers in this framework do not: the program cannot remediate on a vendor's behalf, so an open finding resolves as a vendor fix, a compensating control the program builds around the product, an accepted risk carried through the Risk domain's Risk Acceptance Process, or a decision not to use the vendor, and a register whose items simply age is recording the fourth of those without anyone having chosen it.

  Findings that recur across several vendors are the ones worth reading as a clause problem rather than a vendor problem, and they belong back in the sibling Contract Security Requirements clause library.

#### GV-3.2 Contract Security Requirements

- **Description:** Everything else in this capability is advisory until it appears in an executed agreement, because a supplier owes the program only what the contract says it owes. Maintain the library of standard security clauses the program's acquisitions draw from, verify that each executed contract and each subcontract beneath it actually carries the clauses its scope requires, and monitor supplier performance against those obligations for the life of the agreement. This is the single instrument through which any requirement in this framework reaches a party outside the program's authority.
- **NIST Control Mapping:**
  - **SA-1 (partial):** claimed here by prior reservation: Security Governance Structure's Security Policy Framework holds the acquisition family's policy tier and names this outcome as the counterpart holding the family-specific procedures, the same disjoint-by-layer pairing that outcome records for AC-1 with the Account Management Plan (AMP) and CP-1 with the Contingency Plan (CP). SA-1 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity.
  - **SA-4 (partial):** claimed as a third slice of a base control the framework divides by function: the Application domain's Security Requirements Definition produces the security functional, strength-of-mechanism, and assurance requirements for software the program specifies, the Artificial Intelligence domain's Model Selection and Justification produces the eligibility criteria a candidate model must satisfy, and this outcome holds the contractual instrument that carries either into an acquisition and adds the elements neither produces, namely the documentation requirements, the allocation of responsibility for security, privacy, and supply chain risk management, and the acceptance criteria. Both of those outcomes named this capability from their own side as owning the flow-down, and all three are partial and tracked together. The base is cited rather than any enhancement because SA-4's enhancements each name a specific deliverable an acquisition may demand back from a developer, and which of them a given acquisition includes is a tailoring decision recorded in the clause library rather than a separate outcome; a program whose AO has tailored in SA-4(1), SA-4(2), or SA-4(8) satisfies them through clauses maintained under this outcome and should cite them here at that point.
  - **SA-9 (partial):** claimed for the requirement that external system service providers comply with the program's security requirements and for the definition of provider oversight and user roles, which is clause content, together with the compliance-monitoring element applied to the general provider population; the Protect pillar holds the same monitoring element for three narrower populations, the Artificial Intelligence domain's Third-Party/Foundation Model API Dependency Governance for a foundation-model API vendor, the Application domain's External Runtime Service and Client-Side Code Governance for the conventional external services an application calls in its request path, and the Identity domain's AI Agent Identities for the external tool-providing servers an AI agent's tool-calling loop reaches, the four are disjoint by population, and all are tracked together.
  - **SR-3(3) (full):** claimed full because sub-tier flow down, ensuring the controls in a prime contractor's contract also appear in its subcontractors' contracts, is precisely the flow-down verification activity below and is unheld elsewhere; the base SR-3 is not reopened here, being held by the sibling Supply Chain Risk Assessment and Dependency Mapping and by three Application domain outcomes.
  - **SR-5 (partial):** claimed for the contract tools element of employing acquisition strategies, contract tools, and procurement methods against supply chain risk, joint with the sibling Hardware and Firmware Provenance Verification, which holds the procurement-methods element for trusted-supplier and authorized-reseller sourcing; the two are disjoint and tracked together.
  - **SR-8 (full):** claimed full and the framework's first citation of the control, whose subject is establishing agreements and procedures with supply chain entities for notification of supply chain compromises and of assessment or audit results; both halves are clause content maintained here and performance monitored below, and SR-8 has no enhancements in Rev 5.
  - **Declined:** SA-9(2) is not claimed anywhere in the framework: the enhancement obliges an external service provider to identify the functions, ports, protocols, and services their service requires, which is a disclosure requirement written into an acquisition rather than a design activity, and the program-side decision about what a provider-managed service is then permitted inside the network is the CM-7 base claim the Network and Environment domain's Platform Service Network Integration holds; a program whose AO has tailored SA-9(2) in satisfies it through the clause library maintained under this capability. SR-5(1) and SR-5(2) are not claimed here either, the first being unheld anywhere in the framework and the second belonging to Dependency Review and Model Selection and Justification for their own artifact classes. PS-7 is deliberately not claimed: the security requirements imposed on external personnel, and the screening and notification obligations that follow them, are the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual; where a clause in the library carries a personnel requirement, it carries the PSO's language rather than language written here.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because an acquisition can be for anything the program operates, and the agreements most often lacking security clauses are the ones for control-system equipment and for isolated-enclave hardware, bought through vendors whose contract templates predate the program's security requirements.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the clause library, the flow-down check, and the compliance monitoring attach to the agreement rather than to the asset class the agreement delivers, and there is no class the program fields that no contract reaches.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, SA-4 being drawn into every categorization tier's baseline, and because a control the program cannot enforce against a supplier by any other means is enforceable only through this outcome or not at all.

##### GV-3.2.1 Standard Security Clause Library

- **Description:** Build and maintain the library of reusable security clauses acquisitions draw from, covering the security functional and assurance requirements, documentation and its protection, allocation of responsibility for security, privacy, and supply chain risk management, acceptance criteria, right-to-audit and assessment access, compromise and audit-result notification obligations, personnel and data handling terms, and the obligation to flow the same clauses down to subcontractors.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-4 (partial), SA-9 (partial), SR-5 (partial), and SR-8 (full) mappings, and the clause it is most often missing is the right to assess: without it, the sibling Vendor Security Risk Assessment can request a questionnaire response and cannot compel one, and the audit-result notification half of SR-8 has no mechanism behind it.

  Clause language is drafted with contracting and legal counsel rather than by the security organization alone, which is a sequencing constraint on the whole outcome and the reason its effort and duration exceed anything else in this capability.

  Tier the library so that a clause set matches the acquisition rather than attaching every clause to every purchase, since a template that makes a commodity purchase uneconomic is the template a program routes around.

##### GV-3.2.2 Contract Security Requirement Flow-Down Verification

- **Description:** Verify before award, and at each modification, that the executed contract carries the clause set its acquisition tier requires, and that the prime contractor has flowed the same obligations down into its subcontracts.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-3(3) (full) mapping and the verification half of its SA-4 (partial) mapping.

  The sub-tier is where the obligation is actually lost, because a prime that accepted a clause has an incentive to accept it and no particular incentive to pass it on, and a program that has verified only the prime contract has verified the layer least likely to be the problem.

  Verifying before award is the point that matters: after award the only available remedy is a modification the supplier must agree to, which converts a security requirement into a negotiation the program has already lost leverage in.

##### GV-3.2.3 Contract Security Compliance Monitoring

- **Description:** Monitor each supplier's performance against the security obligations its contract carries for the life of the agreement, collecting the attestations, assessment results, and notifications the clauses require and recording non-performance as a finding against the vendor.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the monitoring element of the outcome's SA-9 (partial) mapping and the performance half of its SR-8 (full) mapping.

  Its annual cadence covers the attestation and assessment-result collection only; a supplier compromise notification arriving under SR-8 is event-driven and is handled as an incident through the Operate pillar's Response domain rather than absorbed into a compliance review, which is the distinction most worth building into the intake path before the first notification arrives.

  Findings raised here are recorded against the vendor in the sibling Vendor Security Risk Assessment's remediation register rather than in a second register maintained by contracting, so that assessment history and contract performance resolve to one view of the supplier.

#### GV-3.3 Supply Chain Risk Assessment and Dependency Mapping

- **Description:** Concentration is the exposure a supply chain hides best, because each individual acquisition looks reasonable and only the aggregate shows how much of the mission rests on one supplier, one component, or one country of origin. Run the standing supply chain risk assessment across the software and hardware the program acquires, map the components, services, and vendors the mission depends on so that single-source and concentration exposure is visible before it is load-bearing, and drive what the assessment finds to a tracked disposition. The assessment here is organizational and continuing, distinct from the per-component checks the build pipeline performs on a manifest change.
- **NIST Control Mapping:**
  - **PM-30(1) (partial):** claimed for the identification of suppliers of critical or mission-essential technologies, products, and services, which the dependency mapping activity performs; the prioritization and assessment of those suppliers is the sibling Vendor Security Risk Assessment's tiering and questionnaire work, and the two are tracked together.
  - **RA-3(1) (partial):** claimed as a second slice, disjoint by subject from the Artificial Intelligence domain's Model Selection and Justification, which assesses the supply chain risk of a candidate model, its producer, and its declared training corpus; what is claimed here is the general assessment across the software and hardware the program acquires, together with the update obligation the enhancement attaches on significant supply chain change, and the two are tracked together.
  - **SR-3 (partial):** claimed as a fourth slice of a base control the framework divides by altitude rather than by artifact: the Application domain's Dependency Review holds the component acceptance policy enforced at a pull request, Vendor SBOM Intake holds the supplier-manifest intake process, and Trusted Internal Package Repository holds the controlled ingress path a language-ecosystem component enters the program through, all three of which are pipeline-triggered moments, while this outcome holds the standing organizational process the control's first and third elements describe, establishing a process to identify and address weaknesses in supply chain elements and documenting the selected supply chain processes and controls. All four are partial and tracked together, and the distinction is worth stating because a program that has only the three pipeline checks has a supply chain process that runs when a developer changes a manifest or fetches a package and at no other time, which leaves every acquired appliance, service, and piece of equipment unexamined.
  - **Declined:** RA-9 is not claimed even though critical-component identification is nominally its subject: the Operate pillar's Asset Criticality and Business Impact Assessment holds the general criticality analysis and states that the rating should be drawn from one shared asset register rather than rated twice on scales that disagree, a position the Recovery domain's Backup Coverage Strategy and Recovery Objective Definition (RTO/RPO) each honored in turn, and what this outcome adds is the supplier and component dependency graph laid over that register rather than a fresh criticality rating. SR-3(1) is not claimed: identifying where the program has no diverse supply base is work performed here, but employing a diverse set of sources is a procurement action this outcome informs rather than executes, and it is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes. SR-5(1) is declined on the same basis for ensuring adequate supply of critical components. SR-7 is not claimed either: supply chain operations security, protecting information about what the program buys and from whom, runs through the program's OPSEC discipline under the PSO in a SAP context rather than through any FSSDF outcome, and the findings this outcome produces are marked and handled accordingly. CA-5 and PM-4 are not claimed by the remediation-tracking activity, both being reserved by name for the Risk domain's Plan of Action and Milestones (POA&M).
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the assessment covers whatever the program acquires, and the dependencies that surface last are the ones underneath the control-system estate, where a single vendor frequently supplies the equipment, its firmware, its engineering software, and its maintenance.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the dependency graph is only useful if it is drawn across the whole acquired estate, a concentration exposure being invisible precisely when one of the classes carrying it has been left out of the picture.
- **Security Impact:** Moderate, because the assessment produces visibility and prioritization rather than an enforcement mechanism, and the enforcement that acts on it lives in the sibling contract and provenance outcomes.

##### GV-3.3.1 Software/Hardware Supply Chain Risk Assessment

- **Description:** Assess the supply chain risk carried by the software, hardware, and services the program acquires, examining each source's origin, ownership and control, development and delivery practices, and support commitments, and update the assessment on the program's cadence and whenever the supply chain, the system, or its operating environment changes materially.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3(1) (partial) mapping and the process-establishment element of its SR-3 (partial) mapping.

  Scope it against the acquisition population rather than the code population: the components a build pipeline already resolves are assessed by Dependency Review on every manifest change and need no second treatment here, whereas the appliance, the managed service, the engineering workstation, and the OT controller reach the program through a purchase order and are otherwise assessed by nobody.

  Assessment results are scored on the program's existing scale from the Risk domain's Risk Assessment Methodology rather than on a supply-chain-specific scale, so that a supply chain finding is comparable against the rest of the register when it competes for the same remediation budget.

##### GV-3.3.2 Critical Component/Vendor Dependency Mapping

- **Description:** Map which components, services, and vendors the program's mission-essential functions actually depend on, reading criticality from the program's shared asset register rather than rating it again, and record where a single supplier, component, or country of origin carries more of that dependency than the program has decided to accept.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-30(1) (partial) mapping and is the identification half tracked jointly with Vendor Risk Tiering and Periodic Reassessment.

  The mapping is worth at least one level below the direct supplier, because concentration usually appears there rather than at the prime: several independent vendors resolving to one upstream manufacturer, one certificate authority, or one cloud region is the pattern that looks like diversity on a vendor list and behaves like a single point of failure in an outage.

  Where the program lacks visibility below the prime, the gap itself is the finding, and the clause that would close it belongs in the sibling Contract Security Requirements library.

##### GV-3.3.3 Supply Chain Risk Finding Remediation Tracking

- **Description:** Record each supply chain risk finding with its owner, its planned treatment, and its target date, and track it to closure or to an explicit risk decision when the treatment available to the program does not reduce the exposure.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control claim beyond the outcome's, on the reasoning the outcome records for CA-5 and PM-4.

  Supply chain findings resist closure more than most, because the treatments available are slow ones, qualifying a second source, migrating off a component, or renegotiating a term at renewal, and a register that only counts open items will show this population as permanently failing.

  Recording the treatment path alongside the finding is what makes the difference legible to the AO, and a finding whose only honest treatment is acceptance is escalated to the Risk domain's Risk Acceptance Process rather than carried open indefinitely.

#### GV-3.4 Hardware and Firmware Provenance Verification

- **Description:** Hardware arrives having passed through hands the program never sees, and a component substituted, modified, or counterfeited in transit sits beneath every control layered above it. Restrict procurement to suppliers and resellers the program has qualified, inspect what arrives and what returns from vendor service for the counterfeit and tamper indicators the program defines, and authenticate firmware cryptographically against its producer before it is installed. The equipment in scope is the program's own: the hardware underneath a cloud-hosted workload belongs to the provider and is reached through supplier assessment rather than through inspection.
- **NIST Control Mapping:**
  - **SI-7(15) (partial):** claimed for the cryptographic authentication of firmware prior to installation, which is that enhancement's literal subject, joining the group tracked jointly with the Application domain's Image Signing and the Artificial Intelligence domain's Model Provenance and Integrity Verification, Signed/Hashed Reference Models, and Training Artifact Signing, split from all of them by artifact class.
  - **SR-4 (partial):** claimed for the hardware and firmware artifact class, which is the one the framework's eight existing SR-4 (partial) claimants do not reach: those cover software packages, container images, build artifacts, registry content, models, AI-BOMs, and datasets across the Application, Artificial Intelligence, and Data domains, and none of them documents or maintains provenance for a physical component or the firmware loaded onto it.
  - **SR-5 (partial):** claimed for the procurement-methods element of the control, the authorized-reseller and qualified-supplier sourcing requirement, joint with the sibling Contract Security Requirements' contract-tools element and tracked together.
  - **SR-9 (partial):** a tamper protection program spans the full life of a component, and what this outcome implements is its delivery, receipt, and in-service inspection portion.
  - **SR-10 (full):** claimed full for the inspection of systems and components to detect tampering, covering both the receipt case and the indication-triggered case the control contemplates, equipment returning from vendor service or from travel among them.
  - **SR-11 (full):** claimed full and the framework's first citation of the control: the anti-counterfeit policy and procedures its first element requires are produced across the sourcing and receipt activities below, and the reporting of a detected counterfeit to its source and to the roles the program names is part of the receipt activity's disposition path.
  - **SR-11(1) (full):** claimed full for training the receiving and engineering personnel who perform detection, with the instruction itself delivered as a curriculum under Policy and Awareness's Role-Based Specialized Training rather than as a parallel training program, which is the arrangement that activity states and the same pattern the Compliance domain's Privacy Program Management uses for AT-3(5).
  - **SR-11(2) (partial):** claimed for the inspection a serviced or repaired component receives before it returns to service, the custody and configuration record of the component while it is out for service running through the Device and Infrastructure domain's asset inventory and Configuration Management Plan (CMP) rather than here.
  - **SR-11(3) (full):** claimed full and carried by Periodic Counterfeit Component Rescan, closing the gap this outcome previously recorded: the receipt and indication-triggered inspection above covers custody-change moments, and this activity adds the standing, fixed-frequency rescan of the fielded population the enhancement requires. SR-11(3) is allocated to the High baseline only, so a Low- or Moderate-categorized program carries the activity only where the AO tailors the enhancement in.
  - **SR-12 (partial):** claimed for the physical disposition of a hardware or firmware component retired from service or replaced for a supply-chain reason, carried by Component Disposal and Sanitization Verification, and it is disjoint by subject from the Device and Infrastructure domain's Resource Decommissioning Governance, whose MP-6 (partial) claim wipes and reclaims the data a decommissioned compute, storage, or platform-service resource held rather than the full physical-media-disposal breadth MP-6 also spans, by that outcome's own account; what this outcome claims under SR-12 is the adjacent ground neither claim reaches on its own, dispositioning the physical component itself so it cannot be harvested for counterfeit re-introduction elsewhere in the supply chain or retained for the intelligence value its design and configuration carry. The claim is partial because it covers the disposal decision and its verification rather than every disposal technique and method the control contemplates for every asset class the program holds. It is also the outcome's only physical-disposal claim reaching the OT and legacy device population Resource Decommissioning Governance's own Deployment Type excludes, that population retiring through vendor and physical processes its Secure Decommissioning Procedures and Orphaned Resource Detection activities do not reach. A third slice is held by the Artificial Intelligence domain's Model Decommissioning and Disposal for the artifact class this outcome's own Affected Components excludes, a trained model having no physical article for Component Disposal and Sanitization Verification to inspect.
  - **Declined:** SR-9(1) is not claimed, employing anti-tamper technologies throughout the system development life cycle being developmental program protection engineering that no FSSDF outcome currently performs, and it is recorded as a gap. PE-3 and the rest of the physical protection family are not claimed either: the security of the receiving area and the custody of equipment inside the facility are the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope, and what is claimed here is the security inspection performed on the article rather than the physical control of the space it is inspected in.
- **Deployment Type:**
  - **On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** each is an environment whose equipment the program procures, receives, inspects, and eventually dispositions itself, and a program with any hybrid footprint carries this outcome for that equipment.
  - **Cloud:** excluded, because a cloud-hosted system's underlying hardware is the provider's and is neither procured, received, nor inspected by the program; the provider's hardware supply chain is reached through the sibling Vendor Security Risk Assessment instead.
- **Affected Components:**
  - **Virtual Machine/Server, Cryptographic Hardware/HSM:** cited rather than bare Compute, a container, a serverless function, and an account or subscription boundary presenting nothing to source, receive, or disposition.
  - **Object/File Storage, Removable Media:** cited rather than bare Storage/Database, the physical articles in that category being the SAN and NAS volumes the program racks and the portable media it accepts into and destroys out of an enclave, while a database service, a cache, a search index, and a SIEM platform are software the program runs on hardware already counted elsewhere in this list. Removable Media rests on Counterfeit and Tamper Detection at Receipt and Component Disposal and Sanitization Verification rather than on Firmware Provenance and Integrity Verification, a passive medium carrying no firmware image to authenticate against a producer.
  - **Network Infrastructure, Endpoint/Workstation, OT/ICS Device:** kept at the parent level, each spanning a device population that arrives through a purchase order and is received, rescanned, firmware-verified, and dispositioned as a physical article across most of its sub-values.
  - **Application/API, AI/ML System:** excluded as artifact classes with no physical article to inspect.
- **Security Impact:** High, because SR-11 and its first two enhancements are drawn into every categorization tier's baseline, and a counterfeit or tampered component defeats controls that sit above it without any of them registering a failure. SR-9 and SR-10 are High-baseline allocations, so a Low or Moderate program carries the tamper-inspection content of this outcome only where the AO tailors those controls in, while the counterfeit content under SR-11 applies regardless.

##### GV-3.4.1 Trusted Supplier and Authorized Reseller Sourcing Requirements

- **Description:** Define the sourcing requirement that binds procurement to original manufacturers, authorized resellers, and suppliers the program has qualified, name the evidence a supplier provides to establish that status, and state the approval path for the exceptions a sole-source or obsolescence situation forces.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the prevention element of the outcome's SR-11 (full) mapping and its SR-5 (partial) mapping, restricting the path a component can take into the program being the cheapest counterfeit control available.

  The exception path is the part that has to exist rather than the part that has to be strict: end-of-life OT and legacy equipment is frequently obtainable only through secondary markets, and a sourcing rule with no sanctioned exception produces undocumented grey-market purchases instead of compliance.

  An exception granted here is recorded through Policy and Awareness's Policy Exception Management and carries a heightened inspection requirement at receipt rather than standing on its own.

##### GV-3.4.2 Counterfeit and Tamper Detection at Receipt

- **Description:** Inspect incoming hardware and components on receipt, and again when a serviced or repaired component returns, against the program's defined counterfeit and tamper indicators, covering packaging and seal integrity, markings, serial and lot verification against the supplier's record, and physical characteristics, and report a detected counterfeit to its source and to the roles the program names.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-10 (full), SR-11(2) (partial), and SR-11(1) (full) mappings together with the detection and reporting elements of SR-11 (full), and the SR-9 (partial) claim's receipt and in-service portion.

  Inspection has to happen before the component is placed into service and before its packaging is discarded, which makes it a receiving-dock process rather than an engineering one, and the personnel who perform it are frequently logistics staff rather than security staff, which is exactly why SR-11(1)'s training obligation is claimed by this outcome.

  Indication-triggered inspection is the other half worth writing down: equipment returning from vendor service, from a repair depot, or from travel outside program control has left custody and is inspected on return whether or not anything looks wrong.

  A detected counterfeit is quarantined rather than returned to the seller as a first move, since returning it destroys the only evidence available to the incident and the reporting obligation both.

##### GV-3.4.3 Periodic Counterfeit Component Rescan

- **Description:** Rescan the program's fielded hardware and firmware inventory against the defined counterfeit and tamper indicator set on a fixed, standing frequency, independent of the receipt and in-service indication triggers that drive Counterfeit and Tamper Detection at Receipt, and record each rescan's results and disposition in the device inventory.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-11(3) (full) mapping, closing the gap the outcome previously recorded.

  Counterfeit and Tamper Detection at Receipt inspects a component only at the moments it changes custody, receipt or return from service, and this activity adds the standing scan of the fielded population the enhancement requires regardless of whether any such moment has occurred.

  SR-11(3) is allocated to the High baseline only, which is why Maturity Model is recorded as Level 2 rather than Level 1; a Low- or Moderate-categorized program carries this activity only where the AO tailors the enhancement in.

  Prioritize the annual rescan against equipment installed in physically less-controlled or higher-risk locations first, since a rescan program that reaches the whole fielded estate only once every several years satisfies the letter of a fixed frequency while defeating the enhancement's intent.

##### GV-3.4.4 Firmware Provenance and Integrity Verification

- **Description:** Obtain firmware only from the manufacturer or an authorized distribution channel, verify its signature or published hash against the producer before installation, and record the verified version, source, and verification result for each device so the provenance of what is running is answerable later.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-7(15) (partial) and SR-4 (partial) mappings.

  Cross-Cutting Discipline is recorded as None because the verification is procedural wherever the device cannot enforce it: where the platform supports signed firmware and secure update, the activity is realized as an automated gate in the update path and is properly recorded as Automate at that point, but the OT and legacy population this outcome exists for largely cannot, and a manual hash check against a manufacturer-published value is the honest form the control takes there.

  The version and source record produced here is written into the same device inventory the Device and Infrastructure domain's Secure OT/Legacy Device Baselines tracks approved firmware levels in, rather than a second inventory maintained by this capability; that outcome establishes which version is approved and this one establishes that the bytes installed are the manufacturer's.

  Boot-time verification of the running image is not claimed here, the Device and Infrastructure domain's Endpoint Detection holding SI-7(9) for the endpoint and compute fleet.

  Applicability is narrower than the outcome's Affected Components in one respect: Removable Media carries no firmware image for this activity to authenticate, and that sub-value is reached instead by the receipt inspection and disposal activities beside it.

##### GV-3.4.5 Component Disposal and Sanitization Verification

- **Description:** Dispose of a hardware or firmware component retired from service or replaced for a supply-chain reason using the defined destruction or disposal technique its classification requires, verify and record that disposition, and confirm the component cannot be recovered for counterfeit re-introduction elsewhere in the supply chain or retained for the intelligence value its design and configuration carry.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-12 (partial) mapping and closes the loop the sourcing, receipt, and in-service activities above open but do not themselves close: a component qualified at sourcing and inspected at receipt still leaves the program's custody eventually, and what happens to it then is this activity's subject rather than theirs.

  It is disjoint by subject from the Device and Infrastructure domain's Resource Decommissioning Governance, whose MP-6 (partial) claim wipes and reclaims the data a decommissioned compute, storage, or platform-service resource held; that outcome's own guidance records that its claim reaches data sanitization rather than the full physical-media-disposal breadth MP-6 also spans, and this activity is where that adjacent ground, the physical component's own disposition, is actually claimed.

  Event-driven cadence follows from the trigger: disposal is performed per retirement or replacement event rather than on a fixed calendar, and it reaches the OT and legacy device population that Resource Decommissioning Governance's own Deployment Type excludes, that population retiring through vendor and physical processes its Secure Decommissioning Procedures and Orphaned Resource Detection activities do not reach.

#### GV-3.5 Supply Chain Risk Management Plan (SCRM)

- **Description:** Author the supply chain risk management plan (SCRM) as this capability's governing deliverable, consolidating the vendor assessment questions and tiering criteria, the contract clause standards and flow-down obligations, the supply chain risk assessment method and the critical component and vendor dependency picture, the sourcing, inspection, and firmware verification requirements, and the team that leads the work with the roles it holds. Approve it, distribute it to the elements it names, protect it from unauthorized disclosure and modification, and revise it as the determinations feeding it change. The plan consolidates rather than originates, each contributing outcome depositing into it from its own side, and the SR-8 supplier notification terms Contract Security Requirements produces are recorded in it beside the reporting path the Response domain's IRP holds so that no responder has to infer which document governs a supplier compromise. A program that made every determination in this capability and recorded none of them has, from the position an assessor reads from, made none of them.
- **NIST Control Mapping:**
  - **PM-30 (partial):** claimed for the supply chain risk management strategy dimension the SCRM carries at program level: the risk appetite for supply chain risk, the mitigation approaches the program will accept, and the roles that own the work. The control's own subject is an organization-wide strategy sitting above any single system, and where the program operates beneath such a strategy the SCRM implements it rather than replacing it, which is why the claim is partial.
  - **SR-1 (partial):** claimed for the supply-chain-family procedures dimension, closing a gap Security Governance Structure's Security Policy Framework opened by name: that outcome holds SR-1's policy tier and records this outcome as the still-missing procedures counterpart, and the pairing is the same disjoint-by-layer arrangement it records for SC-1 with the Key Management Plan (KMP) and IR-1 with the IRP. SR-1 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity.
  - **SR-2 (full):** claimed full, and the reasoning is the clause-by-clause one the Response domain's Incident Response Plan (IRP) applied to IR-8 and the Recovery domain's Contingency Plan (CP) applied to CP-2 rather than either conclusion carried across. SR-2's three clauses map onto the three activities below without residue: developing the plan for managing supply chain risks across research and development, design, manufacturing, acquisition, delivery, integration, operations and maintenance, and disposal is SCRM Development and Authoring, reviewing and updating it at a defined frequency or as threat, organizational, or environmental change requires is SCRM Periodic Review and Revision, and protecting it from unauthorized disclosure and modification is met by holding it under the marking, version control, and access restriction the program applies to its other authorization artifacts. The comparison that decides the claim is the one CP-2 forced: CP-2 carries seven live enhancements, three of them held by sibling outcomes, which made the base claim a statement about division rather than about completeness.
  - **SR-2(1) (full):** SR-2 carries exactly one enhancement, and unlike IR-8(1), whose subject is a breach population the framework does not assume, SR-2(1)'s subject is the SCRM team itself, which this outcome constitutes; it is therefore claimed full alongside the base rather than left to a tailoring decision, and no sibling holds any share of either.
  - **Declined:** PM-30(1) is not claimed here, being held jointly by the siblings Vendor Security Risk Assessment and Supply Chain Risk Assessment and Dependency Mapping, which perform the identification, prioritization, and assessment it requires.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the plan governs acquisition for the whole estate, and the content that exists in it for no other reason is the OT and legacy sourcing exception path and the isolated enclave's media and equipment transfer terms.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the plan is the capability's governing document rather than a control applied to an asset, and each determination it consolidates reaches whichever classes its originating outcome reached.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, SR-2 and SR-2(1) both being drawn into every categorization tier's baseline, and because every determination this capability made is reachable, by an assessor or by the person who has to apply it, only through this document.

##### GV-3.5.1 SCRM Development and Authoring

- **Description:** Author the supply chain risk management plan, consolidating the vendor assessment and tiering criteria, contract clause and flow-down standards, supply chain risk assessment method and dependency picture, and sourcing, inspection, and firmware verification requirements this capability produced, naming the supply chain risk management team, its members' roles and responsibilities, and the activities it leads, and marking and storing the result at the classification and access restriction its content requires.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the plan-development clause of the outcome's SR-2 (full) mapping, the whole of its SR-2(1) (full) mapping, and the protection clause SR-2c requires, which is why marking and storage are stated in the Description rather than assumed: a document naming the program's critical suppliers, its single-source dependencies, and the components it inspects most closely is a targeting aid for anyone who obtains it, and that is the exact concern SR-7's operations security subject describes.

  It is authored once the determinations it consolidates exist and does not make them itself.

  The team named under SR-2(1) is a standing cross-functional group rather than a new organization, drawing the ISSE, contracting, procurement, logistics, and the engineering owners of the OT estate, and naming its members by position rather than by individual follows the same rule Security Governance Structure's Security Roles and Responsibilities applies to its responsibility matrix.

##### GV-3.5.2 SCRM Review and Approval

- **Description:** Route the drafted SCRM through stakeholder review, secure formal approval from the accountable authority, and distribute the approved plan to the contracting, procurement, logistics, and engineering elements it assigns responsibilities to.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Approval fixes the frequency at which the plan must be reviewed again, and that frequency is the cadence SCRM Periodic Review and Revision runs on rather than a separate schedule chosen there.

  Distribution matters more for this plan than for most, because the people whose behavior it governs sit largely outside the security organization: a receiving clerk who never received the inspection requirement will not perform it, and a contracting officer who never received the clause library will award without it.

  Where the plan's supplier and dependency content is more sensitive than its procedural content, distribute a procedural extract to the operating elements and hold the full document to the approving authority and the SCRM team rather than restricting the whole plan to the point where nobody who needs it can read it.

##### GV-3.5.3 SCRM Periodic Review and Revision

- **Description:** Review the SCRM on the cadence its approval fixed, and revise it when a threat to the supply chain, a change in the program's supplier base or dependency picture, an organizational or contracting change, or a problem encountered in applying the plan makes any determination it records wrong.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries SR-2b of the outcome's mapping and supersedes the One-Time issuance SCRM Development and Authoring produces.

  The annual cadence is a floor, and the trigger that actually drives revision here is external rather than internal: a supplier acquisition, an ownership change, a public compromise, or a component reaching end of support all invalidate plan content without anything inside the program having changed, which is a pattern the framework's other plan-type deliverables do not share.

  Revisions are fed by the two sibling remediation registers and by the dependency mapping refresh, so a finding that could only be closed by changing the plan resolves here rather than staying open against an outcome that cannot close it.

### GV-4 AI/ML Governance

An AI/ML system is settled as a mission decision well before it becomes an engineering one, and every control the Artificial Intelligence domain operates presumes that decision was taken deliberately by someone entitled to take it. What is governed here sits above those controls rather than inside them, spanning the inventory of what the program is actually doing with AI/ML and how much risk each use carries, the responsible AI principles it commits to, the board that admits a use case by tier before data engineering begins, the crosswalk to the AI-specific frameworks the program answers to, and the escalation path for supplier and model risk the technical assessments can surface but not dispose of. Nothing technical is built here: model registration, robustness and adversarial testing, red teaming, model cards, and drift monitoring belong to the Artificial Intelligence domain and are referenced by name rather than restated.

#### GV-4.1 AI/ML Use Case Inventory

- **Description:** A program cannot govern AI it does not know it is running, and the uses that reach a fielded decision path without ever having looked like a project are the ones no control has touched. Maintain the authoritative inventory of the AI/ML use cases the program operates or has proposed, fed by the engineering intake path and by active discovery of work already underway, and assign each entry a risk tier from documented criteria covering mission consequence, data sensitivity and authority, human oversight, and autonomy. Reassess the inventory and its tiers on a cadence, since a use case's tier moves when its purpose, its data, or its degree of autonomy changes rather than when its code does.
- **NIST Control Mapping:**
  - **PM-5 (partial):** the framework's first citation of this control, whose subject is an organization-wide inventory of systems rather than of components. What is held here is the AI/ML portion of that inventory together with the defined-frequency update the control requires; the program's full system inventory beyond that slice is a deliberate scope decision rather than an open gap. PM-5 is not allocated to any SP 800-53 Rev 5 baseline, and in a single-system JSIG-accredited program, the FSSDF's target context, the organization-wide inventory PM-5 asks for has limited independent value beyond the boundary the SSP already defines: there is ordinarily one system to inventory rather than a portfolio, so a dedicated cross-system inventory outcome would mostly restate the SSP's own system-identification content. A program operating multiple distinct authorization boundaries under one PMO would need to extend this scoping, and the AI/ML slice held here remains the one portion of PM-5 the framework carries. The base is cited because PM-5(1)'s subject is an inventory of personally identifiable information, which belongs to the Compliance domain's Privacy Program Management rather than to this outcome.
  - **PM-11 (partial):** claimed for the control's second element, the determination of the information protection needs arising from the program's defined mission and business processes, which is precisely what the tier criteria encode when they fix what review depth and control rigor an AI/ML-enabled mission process requires. It is disjoint by element from the sibling AI/ML Governance Review Board, which holds PM-11c; both are partial and tracked together, and PM-11 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity.
  - **RA-3 (partial):** claimed as a third slice of a base control the framework divides by granularity, and both prior claimants are named because the distinction only holds if all three are read together: the Application domain's Deployment Risk Threshold Evaluation assesses a candidate release of the program's own software and the Artificial Intelligence domain's identically named outcome assesses a candidate trained model version, both being system-level assessments of a specific deployable unit performed at a promotion gate. What is claimed here is the assessment performed on a use case at the business and mission level, before a model has been selected or a system exists to score, which is the perspective RA-3b names when it requires risk assessment results and risk management decisions taken from the organization and mission and business process perspectives to be integrated with system-level assessments; the two gate outcomes consume the tier this one assigns rather than producing it, and the control's review and update elements are held here at use-case granularity by the reassessment activity. A fourth slice is held by the sibling Program-Level AI Threat Assessment for the organization tier of the same three-tier model, an aggregate, architecture-wide assessment of the AI estate as a whole rather than of any one use case or deployable unit within it; all four are tracked together. The Artificial Intelligence domain's Self-Reported AI Risk and Data Profile Questionnaire declined RA-3 on the reasoning that a pre-development declaration reaches neither of the two existing granularities, and that reasoning is left undisturbed: what that activity collects is an unverified statement from the requesting team, and what is claimed here is the adjudicated determination the governance function makes against documented criteria, which is the difference between an input and an assessment.
  - **Declined:** CM-8 and CM-8(1) are deliberately not reopened: the Artificial Intelligence domain's Model Registration and Inventory Logging holds them for the trained model version written at the certification gate, and the Device and Infrastructure domain's Asset Inventory and Discovery holds them for the compute, storage, and platform-service estate underneath it. A use case is neither of those, and the two registers are linked rather than merged, an entry here pointing at the model versions registered against it, while a registered model version with no use-case entry above it is exactly the finding the discovery activity exists to produce. RA-2 is not claimed: the impact-level categorization of a system and its information types is the Authorization Management capability's Security Categorization, and a governance tier decides how much oversight a use case receives rather than issuing a categorization against the program's information-type definitions, which is the basis the Artificial Intelligence domain's intake questionnaire and the Data domain's Data Discovery, Labeling, and Classification both recorded.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a model is fielded wherever the program operates, and a use case reaching a fielded decision path in any of those environments owes the same inventory entry and the same tier.
- **Affected Components:**
  - **AI/ML System:** cited at the parent level, an inventory of use cases reaching every hosting, training-state, retrieval, and interface form the estate holds; the surfaces named beside it are where a use case is realized rather than the register that records it.
  - **First-Party/Custom Application Code:** cited at the sub-value level for the program's own application a use case is built into.
  - **Self-Hosted Third-Party Application (COTS):** rests on AI/ML System/Use-Case Discovery and Inventory Intake Process alone, that activity being the one that hunts for a model a vendor switched on inside a product the program bought for another reason, while the tiering and reassessment activities beside it act on use cases already submitted.
  - **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category, an AI use case on the control-system estate being a model fielded on embedded hardware rather than the controller as an asset class.
- **Security Impact:** Moderate, because the inventory and its tiers direct where the Artificial Intelligence domain's controls are applied and at what depth without enforcing anything themselves, and the compensating position is that a use case arriving through the engineering path still meets that domain's AI Use Case Intake and Onboarding; the PM family is also not allocated to the Low, Moderate, or High baselines in SP 800-53 Rev 5, being deployed organization-wide independently of any one system's categorization, so neither PM-5 nor PM-11 carries the baseline-compliance argument the framework's High ratings usually rest on, and RA-3, which is allocated to every baseline, is contributed to here rather than satisfied.

##### GV-4.1.1 AI/ML System/Use-Case Discovery and Inventory Intake Process

- **Description:** Establish the inventory's intake path with the Artificial Intelligence domain's AI Use Case Intake and Onboarding submissions as its primary feed, and run periodic discovery across procurement records, cloud AI service usage, and the features vendors have enabled inside products the program already owns, so that AI/ML already in use but never submitted is found rather than assumed absent.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-5 (partial) mapping.

  Discovery rather than intake is what earns it: an intake path only ever sees the teams that used it, and the two populations it structurally cannot see are the commercial AI service reachable with a corporate card and an API key, and the model a vendor switched on inside a product the program bought for another reason and never re-reviewed.

  Both are found through procurement and egress records rather than through engineering channels, which makes this the one activity in the capability whose sources sit outside the security and engineering organizations.

  The unit registered here is the use case rather than the artifact, so an entry persists across retraining and across model substitution, and it is linked to the model versions Model Registration and Inventory Logging writes rather than duplicating them.

  This activity is the sole basis for the outcome's Self-Hosted Third-Party Application (COTS) citation, the vendor-enabled model inside an already-owned product being visible to discovery and to nothing else in the capability.

##### GV-4.1.2 Risk Tiering Methodology and Criteria Definition

- **Description:** Define the criteria that place each use case in a risk tier, covering the mission consequence of an incorrect or manipulated output, the sensitivity and processing authority of the data involved, whether a person reviews the output before it is acted on, and who can reach the inference interface, and state what each tier buys in review depth, control rigor, and reassessment frequency.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) and PM-11 (partial) mappings, and a tier that does not resolve to a stated consequence is a label rather than a criterion, which is why the required review depth and control rigor are written into the criteria themselves.

  Tiering on model sophistication is the failure mode worth naming: a small regression model informing a targeting or safety decision outranks a large language model summarizing meeting notes, and a scheme that inverts those two will be overridden by the people it is meant to direct.

  Autonomy and human oversight do more work than any other criterion, since the same model recommending an action and taking one are different risks with identical technical properties.

  The criteria consume the answers the Artificial Intelligence domain's Self-Reported AI Risk and Data Profile Questionnaire collects and adjudicate them against evidence rather than accepting them, which is what makes the assigned tier a determination rather than a restatement of what the requesting team declared.

##### GV-4.1.3 Inventory Periodic Review and Reassessment

- **Description:** Review the inventory on the program's cadence and reassess an entry's tier whenever its purpose, data sources, degree of autonomy, or user population changes, closing out entries for use cases the program no longer runs.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the update elements of the outcome's PM-5 (partial) and RA-3 (partial) mappings. Repurposing is the change most likely to move a tier without producing anything a release process would notice, since a model already fielded for one decision and pointed at another has new data authority, a new consequence profile, and frequently a new user population while its weights and its code are untouched; the reassessment trigger is therefore written against purpose and data rather than against deployment.

  Closing out entries matters as much as opening them, because an inventory that only grows overstates the estate and dilutes the attention each entry receives, and retiring a use case is a governance act distinct from disposing of the artifacts behind it, which runs through the Artificial Intelligence domain's Model Decommissioning and Disposal.

  Where the program's tolerance thresholds are revised by the Risk domain's Risk Appetite and Tolerance Definition, the review is re-run against the new thresholds rather than waiting for the annual cycle.

  Where a reassessment raises a use case's tier, the use case is routed back through the sibling AI/ML Governance Review Board's Use-Case Review/Approval Workflow for a fresh board decision rather than carried forward under the approval it already holds.

#### GV-4.2 Program-Level AI Threat Assessment

- **Description:** An adversary rarely stays inside the boundary of one model, and a program that only threat-models each system in isolation never asks what its AI estate looks like from the outside, as one architecture with one set of trust zones and external interfaces. Assess the program's AI estate as a whole against the taxonomy the Artificial Intelligence domain's own threat modeling has adopted, mapping system boundaries, data flows, trust zones, and external interfaces drawn from the SADD and ranking the resulting findings by likelihood and impact, and revise the assessment whenever a new data domain, deployment path, or external interface materially changes that architecture. Route the result to the ISSO and the AI/ML Governance Review Board for review, into the AO's evidence package, and to the outcomes that consume it, the risk tolerance bands it recalibrates and the per-model test scope it informs.
- **NIST Control Mapping:**
  - **RA-3 (partial):** claimed as a fourth slice of a base control the framework already divides by granularity: the Application and Artificial Intelligence domains' two Deployment Risk Threshold Evaluation outcomes hold the system tier, a specific deployable unit assessed at a promotion gate, and the sibling AI/ML Use Case Inventory holds the mission and business process tier, a use case assessed before a model has been selected or a system exists to score. What NIST SP 800-39 names as the third tier of the same risk model, the organization tier, an assessment of the program's risk posture as a whole rather than of any one system or process within it, is unclaimed by either, and it is what this outcome opens: an aggregate, architecture-wide view no per-model or per-use-case assessment produces by construction, however many of either are performed. All four slices are tracked together before RA-3 is treated as satisfied for the AI population.
  - **Declined:** the Authorization Management capability's Security Architecture and Design Document (SADD) holds PL-8 (full) and that mapping is not reopened here: the SADD allocates the program's tailored controls to the architecture it describes, while this outcome ranks adversarial threat categories against that same architecture, a different question performed over the same map rather than a second map. The Artificial Intelligence domain's AI Threat Modeling is likewise not reopened, its SA-11(2), SA-15, and SA-15(2) claims remaining that outcome's alone, nor is its Red Teaming, whose SA-11(5) claim remains that outcome's alone; both are per-model exercises gated at design review or performed against a fielded configuration, and what this outcome adds is the aggregate, program-wide rollup of what they have already found, plus the exposure a single model's threat model has no vantage point to see, an attack category that scores low against every individual model and high once the same weakness is counted across the whole estate.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the list matches the sibling AI/ML Use Case Inventory's, the two outcomes assessing the same AI population at different tiers rather than different populations.
- **Affected Components:**
  - **AI/ML System, First-Party/Custom Application Code, Edge/Embedded AI Device:** the sibling AI/ML Use Case Inventory's components less Self-Hosted Third-Party Application (COTS), which rests on that outcome's discovery activity rather than on anything performed here: what this outcome maps is the architecture the SADD describes, and a vendor-enabled feature enters that map only once the inventory has found it.
- **Security Impact:** Moderate on the same reasoning the sibling AI/ML Use Case Inventory records: this assessment directs where the domain's threat modeling, red teaming, and risk tolerance work concentrate without detecting, containing, or removing anything itself, and a program without it still has every per-model and per-use-case assessment functioning, only without an aggregate picture behind them.

##### GV-4.2.1 AI Program Architecture and Trust Zone Mapping

- **Description:** Draw the AI program's system boundaries, data flows, trust zones, and external interfaces from the SADD, document them as the assessment's architecture baseline, and update them whenever a new data domain, deployment path, or external interface constitutes a material change.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent citation, drawing its content from the SADD rather than re-deriving it; the SADD's own architecture is authored at the whole-estate level, so this activity is an AI-scoped extract rather than a competing document, and it stays current by inheriting the SADD's own revision trigger rather than being reviewed on a separately invented schedule.

  The material-change triggers named in the Description are deliberately the same class of event the SADD's own periodic review responds to, applied at the AI-specific grain, so an architecture change significant enough to revise the SADD revises this baseline in the same pass rather than on its own delayed cycle.

##### GV-4.2.2 MITRE ATLAS Program-Level Threat Ranking

- **Description:** Assess the mapped architecture against the taxonomy the Artificial Intelligence domain's AI Threat Modeling has adopted, MITRE ATLAS ordinarily, ranking each applicable attack category by likelihood and impact at the program level, and roll the findings AI Threat Modeling and Red Teaming have already produced per model into that ranking rather than re-deriving them.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) mapping, performing the organization-tier assessment the outcome's own guidance describes. A category ranked from the architecture's exposure alone, without the per-model findings AI Threat Modeling and Red Teaming have already produced, double-counts what those outcomes already measured and misses what only their aggregate reveals, a category that scores low at every individual model and high once the same weakness is counted across the whole estate.

  Rank by likelihood and impact rather than by finding count, since the category with the most individual findings is not necessarily the one that would do the most damage if realized, and a ranking that conflates the two produces a priority list nobody can defend under review.

##### GV-4.2.3 Assessment Review, Distribution, and Consumption

- **Description:** Route the completed assessment through the ISSO and the AI/ML Governance Review Board for review, link it into the AO's evidence package, and deliver its ranked findings to Risk Appetite and Tolerance Definition as a threat-picture input to its tolerance bands and to AI Threat Modeling and Red Teaming as the priority weighting for per-model test scope.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent citation, distributing rather than producing the assessment's findings. Its consumption by the sibling capability's Risk Appetite and Tolerance Definition is the same threat-picture trigger that outcome's own periodic review already names as a revision cause, so a revised ranking here reaches the tolerance bands without either outcome adding a new pathway.

  Delivery to AI Threat Modeling and Red Teaming is a priority weighting rather than a scope substitute: those outcomes still threat-model and test every model their own gates already require, and what this activity adds is which attack categories deserve the deepest attention in a given cycle, drawn from a program-wide picture neither of those per-model exercises can see from inside one design review.

  Linking into the AO's evidence package is what the Authorization Management capability's Body of Evidence (BOE) Compilation performs from its side, this activity supplying the artifact rather than performing the compilation itself.

#### GV-4.3 Responsible AI Policy and Principles

- **Description:** Principles a program never wrote down are the ones it will be accused of abandoning and unable to show it held. Author the responsible AI policy stating the program's commitments on fairness and unwanted bias, on transparency about when and how an AI system participates in a decision, on accountability for what a model produces, and on safety and human oversight, expressed specifically enough that a reviewer can tell whether a given design meets them. Trace each commitment to the technical control that enforces it, then publish the result through the program's existing policy machinery and put it in front of the populations whose decisions it constrains.
- **NIST Control Mapping:** None
  - **Declined:** no SP 800-53 Rev 5 control takes responsible AI principles as its subject. Fairness across affected populations, disclosure that an automated system participated in a decision, and accountability for a model's output are not obligations the catalog expresses anywhere, which is why NIST issued the AI RMF as a separate framework rather than as a control family, and the catalog's nearest neighbors were each considered and declined. PM-9 is not opened here even though it is unclaimed: the risk management strategy is reserved by name for the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition, a reservation the sibling capability's Security Governance and Steering Committee and Policy Exception Management have both already honored, and a statement of ethical commitments is not a determination of risk tolerance in any case. The policy-and-procedures controls are not reached either: the framework issues family-level policy through Security Governance Structure's Security Policy Framework, and Rev 5 has no AI family for that hierarchy to issue, so the responsible AI policy takes its place in the hierarchy as a program policy with no control family standing behind it. PT-1 is left to the Compliance domain's Privacy Program Charter and Policy Development, and PT-2, PT-3, and RA-8 to the Artificial Intelligence domain's Privacy Requirements Definition; this outcome's subject is deliberately not privacy, and it neither restates nor competes with those determinations. SA-8 is not reopened, being held by the Application domain's Security Requirements Definition and having been declined for a single design property by both the Data domain's Post-Quantum Cryptography Readiness and the sibling capability's Zero Trust Maturity Assessment and Roadmap; its enhancements each name a security engineering principle, and none of them is fairness, transparency, or human oversight. AT-2 and AT-3 are not claimed by the awareness activity, the Security Awareness and Training Program holding both full, with instruction on this policy delivered as curriculum content under its Role-Based Specialized Training rather than as a parallel training program, the same arrangement Hardware and Firmware Provenance Verification records for SR-11(1). Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap and Policy Exception Management both recorded when they did the same; its contribution to the control mapping is indirect and real, the principle-to-control mapping activity being what converts an unmappable commitment into named Artificial Intelligence domain outcomes that do carry citations, and a principle that survives that activity with nothing behind it is a gap the program can see.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a principle that applies only to the enterprise-hosted model estate leaves the control-system autonomy stack and the isolated enclave's models governed by nothing, which is the same applicability failure the Policy Taxonomy and Scope/Applicability Definition activity exists to prevent for the policy set generally.
- **Affected Components:**
  - **AI/ML System:** cited at the parent level, the commitments binding the whole model estate rather than any one hosting, training-state, or interface form within it.
  - **First-Party/Custom Application Code:** narrower than its category and cited accordingly, being the program's own application a commitment on disclosure or human oversight is designed into.
  - **Edge/Embedded AI Device:** likewise narrower than the bare OT/ICS Device category, standing for the control-system autonomy stack, since a principle binds the model fielded on that equipment rather than the equipment itself.
- **Security Impact:** Moderate, since the outcome closes no exposure of its own, and what it prevents is a board and a set of engineers deciding fairness, transparency, and oversight questions case by case with no written commitment to be measured against.

##### GV-4.3.1 Responsible AI Policy Development

- **Description:** Author the responsible AI policy, stating the program's commitments on fairness and unwanted bias, on disclosing when and how an AI system participates in a decision, on who is accountable for a model's output, and on safety and human oversight, and write each commitment as something a reviewer can test a design against rather than as an aspiration.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A principle no design could fail is not a principle, and the test to apply while drafting is whether a reviewer holding the document could reject a specific proposal with it; a fairness commitment in particular needs a named affected population and a stated measure or it cannot be evaluated by anyone.

  It is Level 2 as written and rises to Level 1 for any program bound by a departmental responsible AI directive, where the policy is an obligation the program already carries rather than an improvement on its posture.

  Drafting draws mission owners, legal counsel, and the privacy function alongside the security organization, since most of these commitments constrain what the mission may do rather than how a system is built, and a policy written by the security organization alone will be read as advisory by the people whose choices it is meant to bound.

  The document takes its place in the tier structure Security Policy Framework defines and is approved, versioned, and reviewed through Policy Lifecycle Management rather than through a workflow of its own.

##### GV-4.3.2 Principle-to-Control Mapping

- **Description:** Map each principle in the policy to the specific Artificial Intelligence domain outcomes that enforce it, so that transparency resolves to Model Card Generation, safety resolves to the robustness suites, Red Teaming, and the Rollback/Kill-Switch Mechanism, and a principle with nothing behind it surfaces as a gap rather than standing as a claim.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no control claim of its own and is the reason the outcome carries none either, the enforcement being held entirely by the outcomes it names, each of which brings its own mapping.

  The direction of travel is what makes it useful: running principle to outcome exposes a commitment nothing implements, while running outcome to principle only confirms that the controls the program already built can be described in the policy's vocabulary.

  Fairness is the principle most often left mapped to nothing, since the Artificial Intelligence domain's validation suites test robustness, jailbreak resistance, poisoning, and privacy leakage rather than disparate performance across populations, and a program in that position should record the gap in the sense the Control Mapping Methodology's gap identification step describes rather than mapping the principle to the nearest available test and calling it covered.

  Its cadence is event-driven because the mapping is re-run when the policy is revised or a Artificial Intelligence domain outcome is added or retired, not on a calendar.

##### GV-4.3.3 Policy Publication and Awareness

- **Description:** Publish the approved responsible AI policy through the program's existing policy repository, and have its content reach the model developers, data scientists, and mission owners it binds as part of their role-based curriculum rather than as a one-time briefing.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** This activity carries no independent claim, publication running through Policy Lifecycle Management's Policy Publication and Version Control and instruction through Security Awareness and Training Program's Role-Based Specialized Training, both of which hold the corresponding mappings.

  The audience worth naming explicitly is the mission owner who proposes a use case rather than only the engineers who build one, because the decisions this policy actually constrains, whether to automate a judgment at all and whether a person will review the result, are taken before any engineering starts.

  A policy circulated only inside the security organization reaches the population least able to violate it, and in an isolated enclave it needs the locally hosted delivery path Baseline Security Awareness Training already establishes rather than a link to an enterprise platform the enclave cannot reach.

#### GV-4.4 AI/ML Governance Review Board

- **Description:** An assigned risk tier is an observation until someone is empowered to act on it, and a use case that reaches engineering on an informal nod leaves no record of what the program agreed to. Charter the board that adjudicates AI/ML use cases, with membership drawn from the mission, security, legal, privacy, and data science functions, a stated decision authority, and a committed turnaround fast enough that teams submit rather than route around it. Decide each use case against the responsible AI policy and its assigned tier by approving it, approving it with named conditions, or rejecting it, and track every decision and condition through to verified closure so that nothing proceeds into the Artificial Intelligence domain's lifecycle on an unrecorded understanding.
- **NIST Control Mapping:**
  - **PM-11 (partial):** claimed for the control's third element, reviewing and revising the mission and business processes until an achievable set of protection needs is obtained, which is exactly what a board does when it returns a use case with conditions: inserting a human review step before an output may be acted on, withdrawing a data source, or capping the autonomy of what the model drives are revisions to an AI/ML-enabled mission process made because its protection needs were otherwise unachievable. The claim is disjoint by element from the sibling AI/ML Use Case Inventory (risk tiering), which holds PM-11b; both are partial and tracked together, and PM-11 has no enhancements in SP 800-53 Rev 5.
  - **Declined:** CA-6 was examined at length and is deliberately not claimed, and the conclusion is reached independently rather than carried over from the two engineering gates that reached it before. Those two, the Application and Artificial Intelligence domains' Deployment Risk Threshold Evaluation outcomes, declined the control because a per-build or per-model promotion operates inside an authorization the AO has already granted, and treating it as the authorization act would misstate who authorized what. This board sits at the opposite end of the same lifecycle, deciding before any system, model, or boundary exists, and that timing difference does not produce a different answer: there is nothing yet to authorize, and the control's elements are unperformed either way, no authorizing official being assigned, no system authorized to operate, no inheritance of common controls accepted, and no authorization updated at a defined frequency. What the board issues is permission to begin engineering work under the authorization the program already holds, and the system eventually built from an approved use case still reaches the AO through the Authorization Management capability's Authorization to Operate (ATO) Process, where CA-6 is reserved by name; the Artificial Intelligence domain's Governance Risk-Tier Routing and Review Board Submission recorded the same conclusion from the submitting side, and PM-10 is likewise left to that capability, the organization's authorization process being its subject rather than this board's. PM-29 is not claimed: the risk executive function is held partial by the sibling capability's Security Governance and Steering Committee, a program has one such function rather than one per subject area, and this board is a subordinate body whose unresolved decisions escalate to that committee and whose thresholds align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a competing ladder.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the board adjudicates whatever the program proposes, and the submissions that most need it, an autonomy or sensor model destined for a control system and a model to be fielded inside an isolated enclave where independent review is scarcest, come from exactly the environments a narrower list would drop.
- **Affected Components:**
  - **AI/ML System:** cited at the parent level on that same reasoning, the board taking whatever the program proposes rather than a bounded slice of the model estate.
  - **First-Party/Custom Application Code:** the application a conditioned approval's human-review step or autonomy cap is actually built into.
  - **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category for the control-system submission above, the board deciding whether a model may be fielded on that equipment rather than governing the equipment itself.
- **Security Impact:** Moderate, because the board changes which use cases exist and on what terms rather than closing a technical exposure, and a program without one still has the Artificial Intelligence domain's intake and certification gates, which constrain how a use case is built without ever asking whether it should be.

##### GV-4.4.1 Review Board Charter and Membership Definition

- **Description:** Charter the board, stating its purpose, its standing membership by position across the mission, security, legal, privacy, and data science functions, its quorum, which decisions it makes itself and which it recommends to the AO or the steering committee, and the turnaround it commits to at each risk tier.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Membership is stated by position on the same reasoning Role Assignment and RACI/Responsibility-Matrix Documentation records, and the clause that decides whether the board works is the committed turnaround, since the Artificial Intelligence domain's Governance Risk-Tier Routing and Review Board Submission holds every use case out of data engineering until an answer is recorded and a board that answers in weeks is one teams route around by prototyping first and submitting afterward.

  Naming what the board cannot decide costs a paragraph and prevents decisions that later have to be unwound, which is the point Committee Charter and Membership Definition makes for the steering committee.

  It is Level 2 rather than Level 1 because a program too small to sustain a separate standing body discharges the function as a named recurring agenda item of the Security Governance and Steering Committee, drawing the mission, legal, and data science participants in for it; what is mandatory is the tier-gated decision below, not the existence of a second forum to take it in.

##### GV-4.4.2 Use-Case Review/Approval Workflow

- **Description:** Define the review path each risk tier follows, from a recorded desk review by the ISSE for the lowest tier through full board adjudication for the highest, and record an approval, an approval with named conditions, or a rejection for every use case before any data engineering or training work is authorized to begin.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-11 (partial) mapping, the conditioned approval being where a mission process is revised until its protection needs are achievable.

  Tiering the review depth is what keeps the board from becoming the bottleneck the Artificial Intelligence domain's submission activity warns about, since routing every use case through a full quorum guarantees that low-consequence work queues behind high-consequence work and teaches teams to avoid the queue.

  Approval with conditions is the decision that does the most work and the one most often lost: a condition recorded in meeting minutes and nowhere else is not a condition, so each one is written into the intake record that the Artificial Intelligence domain's Routing and Handoff to Scoping, Requirements, and Design opens downstream work from, with a named owner attached.

  A rejection needs a stated basis and a route back, because a board that only ever says no to a proposal it could have conditioned will stop receiving proposals.

##### GV-4.4.3 Review Board Decision Tracking and Escalation

- **Description:** Record every board decision against its use case with the assigned tier, the conditions imposed, and their owners, verify each condition has been met before the use case reaches certification, and escalate a decision the board cannot reach or a condition a team will not accept to the Security Governance and Steering Committee.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent claim beyond the outcome's, and condition verification is what decides whether the board's decisions mean anything at all.

  The natural verification point is the Artificial Intelligence domain's Continuous Certification to Field capability, where the model card, the validation report, and the acceptance log are already being reviewed before a version is fielded, so a condition attached at approval is checked by a gate that exists rather than by a follow-up nobody owns.

  Escalation follows the pattern Governance Decision/Action Item Tracking sets for the steering committee, and a residual the board is asked to carry rather than resolve goes to the Risk domain's Risk Acceptance Process under its authority tiers instead of being accepted at the board's own table, which is the same boundary Policy Exception Management draws between granting a deviation and accepting the risk it leaves.

  A decision that was made but never recorded is indistinguishable at assessment time from one that was never made, and for this board the record is also the only evidence that a use case was reviewed before the work began rather than after.

#### GV-4.5 AI/ML Regulatory Mapping (NIST AI RMF, DoD RAI)

- **Description:** The obligations an AI system carries arrive through instruments no security control catalog contains, and a program that has mapped only its tailored 800-53 baseline has not answered any of them. Identify which AI-specific frameworks, directives, and departmental policies actually bind the program, decompose each into discrete requirements, and map every requirement to the outcomes and controls that satisfy it, recording what is left over as an owned gap rather than as an assumption, which is the framework's own gap identification step from the Control Mapping Methodology run in the opposite direction: starting from an external requirement and asking which outcome covers it. Keep the resulting traceability current in both directions and re-run the analysis when an instrument is revised or a new one reaches the program, since this is the fastest-moving obligation set the program carries.
- **NIST Control Mapping:** None
  - **Declined:** no SP 800-53 Rev 5 control has conformance to a framework outside the catalog as its subject. The catalog treats itself as the control set and reaches external obligation only through the clause each policy-and-procedures control carries requiring policy to be consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines, which Security Governance Structure's Security Policy Framework holds at the policy tier for the families it enumerates, and the nearest neighbors were each considered and declined. PM-1 is not reopened, its clauses already split three ways across that outcome, Security Roles and Responsibilities, and Policy Lifecycle Management. CA-2 covers assessing implemented controls against the tailored baseline and belongs to the Compliance domain's Control Assessment Scheduling and Annual Security Review; a framework crosswalk is not an assessment result, which is the distinction Zero Trust Maturity Assessment and Roadmap drew when it declined the same control for a maturity rating. SI-5 is not stretched to cover the monitoring activity: its subject is security alerts, advisories, and directives concerning vulnerabilities, held by the Device and Infrastructure domain's Vulnerability and Patch Management and the Operate pillar's Correlated Threat Detection and Analytics, and a revision to an AI policy framework is not a security advisory in that sense. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap and Policy Exception Management recorded. Its relationship to the Compliance domain's Regulatory Compliance Mapping is disjoint by population rather than by method: that outcome holds the program's general obligation set, CNSSI 1253, DFARS, CMMC, and sector-specific instruments among them, and this one holds the AI-specific instruments only, maintained here because the people able to judge whether a requirement is met are the ones running the model estate. The two should produce one combined requirement register rather than two competing ones, and whatever control position that outcome settles on when it is populated applies to its own population and does not extend to this one.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because an obligation attaches to what a model does rather than to where it runs, and a control-system autonomy model and an isolated enclave's model are both in scope of instruments written without either environment in mind.
- **Affected Components:**
  - **AI/ML System:** cited at the parent level on that same reasoning, an AI framework requirement binding the model estate as a whole rather than any one hosting or training-state form within it.
  - **First-Party/Custom Application Code:** cited rather than the bare Application/API category, being the program's own application a disclosure or human-oversight requirement lands in.
  - **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category for the control-system autonomy model named above, neither parent category being something an AI framework requirement reaches except through the model it carries.
- **Security Impact:** Low, and the divergence from Zero Trust Maturity Assessment and Roadmap's Moderate is deliberate: that outcome measures the program against an architecture whose closure work is genuinely absent from the estate, whereas the substantive obligations this crosswalk identifies are implemented by outcomes elsewhere that carry their own ratings, including the sibling policy and board outcomes and the Artificial Intelligence domain's card, red team, and robustness work, so what is added here is the ability to answer an external question rather than a change in posture; a program that finds the crosswalk producing large uncovered areas should treat that as a signal to revisit this rating rather than as a property of the outcome.

##### GV-4.5.1 Regulatory/Framework Requirement Mapping and Gap Analysis

- **Description:** Determine which AI-specific frameworks, directives, and departmental policies bind the program and on what basis, decompose each into discrete testable requirements, and map every requirement to the outcomes that satisfy it, recording each unmatched requirement as a gap with a named owner.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Establishing which instruments actually bind the program is the step most often skipped and the one that sizes everything after it, because a framework the program has voluntarily aligned with and a directive it is obligated by call for very different responses to the same unmet requirement, and recording the basis alongside the instrument is what lets a later reader tell them apart.

  Decompose to the requirement rather than to the function or the principle, since a mapping drawn at the level of a framework's top-level function is unfalsifiable and will be read as coverage by everyone who did not draw it.

  The gaps that recur are governance-side rather than technical, documented human oversight, evaluation of disparate performance across populations, and disclosure to the people an automated decision affects being the three an 800-53-derived baseline will never produce, and each belongs back in the outcome that would close it rather than being carried as a compliance item nobody can build.

  These three are recorded as owned gaps rather than routed to a new technical or testing outcome, and the distinction is deliberate: SP 800-53 has no control whose subject is algorithmic fairness, explainability, or automated-decision disclosure, so mapping one to this framework's control-mapping methodology would be the same false precision this outcome's own guidance above declines for other subjects. The sibling Responsible AI Policy and Principles is where the program's commitment on each is stated, at the same uncontrolled policy tier and for the same reason, but a commitment is not the practice that verifies it, and no outcome anywhere in the framework tests for disparate performance across populations, implements explainability tooling, or builds the mechanism that discloses an automated decision to the person it affects; that is the gap this activity keeps open rather than one Responsible AI Policy and Principles already closes. The practical lever a program has today is the AI/ML Governance Review Board's conditioned-approval mechanism, requiring a bias evaluation or a disclosure statement as a named condition before a use case is fielded, the same mechanism Responsible AI Policy and Principles points to when it traces each commitment to the technical control that enforces it. A program with nothing behind that condition carries these three as permanently open gap items on this outcome's register rather than as a silent absence.

  Requirement rows produced here join the combined register the Compliance domain's Regulatory Compliance Mapping maintains rather than a second one kept by this capability.

##### GV-4.5.2 Control-to-Requirement Traceability Maintenance

- **Description:** Maintain the traceability record in both directions, so that a change to an outcome identifies the AI framework requirements it affects and a revised requirement identifies the outcomes that must change with it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Bidirectionality is the entire value of the record, since a one-way crosswalk answers an auditor's question once and then silently decays as the outcomes underneath it are revised, which is the failure mode Policy-to-Control Mapping records for the policy set.

  The record lives with the program's existing traceability tooling rather than in a document maintained by this capability, and where the program authors its System Security Plan in OSCAL through Authorization Management's SSP Machine-Readable Authoring/Maintenance, the AI framework requirements are carried as an additional requirement set against the same control identifiers rather than as a parallel artifact.

  Reconciliation against the Security Controls Traceability Matrix (SCTM) is what keeps the two from diverging, and the direction of authority is worth fixing in advance: the SCTM governs on what a control's implementation is, and this record governs only on which external requirement that implementation also answers.

##### GV-4.5.3 Regulatory Landscape Monitoring and Update Process

- **Description:** Assign a named position responsibility for watching the AI policy and regulatory landscape, and re-run the mapping and gap analysis whenever an instrument the program is bound by is revised, a new one reaches it, or a use case changes in a way that brings it into scope of requirements that did not previously apply.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** The cadence is quarterly rather than annual because AI policy is currently being written faster than the control catalogs that would otherwise absorb it, and an annual watch on this population will routinely be a year behind.

  An identically named activity sits under the Compliance domain's Regulatory Compliance Mapping for the general obligation set; run the two as one watch with two subject lists rather than as independent functions, since the person who notices a new AI directive is usually the person who notices a new acquisition rule.

  The trigger that matters most is internal rather than external: a use case that becomes autonomous, reaches a public-facing audience, or begins informing a consequential decision moves into scope of requirements that did not previously apply to it, and this activity takes that signal from the sibling AI/ML Use Case Inventory's reassessment rather than from watching for new publications.

#### GV-4.6 AI/ML Vendor/Model Risk Assessment

- **Description:** Four assessments already examine the program's AI/ML suppliers and none of them decides what the program will do about what they returned. Take the findings the Artificial Intelligence domain's Model Selection and Justification, Label Integrity Verification, and Third-Party/Foundation Model API Dependency Governance produce, together with the baseline the sibling Vendor Security Risk Assessment runs on the same vendors, and place each AI/ML supplier and adopted model in an organizational risk tier measured against the program's tolerance. Decide for every open finding whether the program will require a supplier fix, build a compensating control, carry the residual, or stop using the supplier or model, and track that decision through to a recorded disposition.
- **NIST Control Mapping:**
  - **RA-7 (partial):** claimed for responding to the technical assessments' findings in accordance with the program's risk tolerance, a slice disjoint by finding population from the six the framework already holds: remediation prioritization in Vulnerability and Patch Management, compensating-control disposition in Unpatchable/Legacy Asset Compensating Controls, design-risk disposition in Architecture Risk Tracking, the release-level and model-version-level gate responses in the Application and Artificial Intelligence domains' Deployment Risk Threshold Evaluation outcomes, and the per-model-version acceptance record in Risk Acceptance and Approval Log. None of the six reaches a supplier or acquired-model finding, all are partial and tracked together, and RA-7 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity.
  - **Declined:** SR-6 is deliberately not claimed as a fifth slice. The control's obligation is to assess and review supplier risk, and the four slices already tracked jointly, the Artificial Intelligence domain's Model Selection and Justification, Label Integrity Verification, and Third-Party/Foundation Model API Dependency Governance together with the sibling Vendor Security Risk Assessment's general baseline, perform all the assessing there is to perform; what this outcome adds is the disposition of what they found, which is a different verb, and a program that reads this outcome as a fifth questionnaire has built a duplicate of the four. PM-30(1) is not claimed a third time: its prioritization element is held by Vendor Risk Tiering and Periodic Reassessment and its identification element by Critical Component/Vendor Dependency Mapping, and the tier assigned here is an AI/ML overlay folded onto the supplier tier that outcome already assigned rather than a competing rating, since a vendor should carry one tier and what is added are the exposures a general questionnaire does not ask about. CA-5 and PM-4 are not claimed by the tracking activity, both being the plan of action and milestones and reserved by name for the Risk domain's Plan of Action and Milestones (POA&M), the same reservation the sibling capability's Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking honored; a finding the program cannot close through the supplier becomes an accepted risk through the Risk domain's Risk Acceptance Process or an item on that POA&M rather than a third register maintained here. The acceptance authority tiers are likewise the Risk domain's, and this outcome routes a decision into them and records the routing rather than operating a parallel ladder, which is the arrangement Policy Exception Management established for deviations.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the program's mainstream hosting footprint, where a vendor-hosted model endpoint and a supplier-delivered model the program runs itself are both routine and both raise findings that need a disposition.
  - **Cyber-Physical System (OT/ICS):** included because an autonomy or sensor model is as likely to be vendor-supplied as an enterprise one and is frequently supplied by the same vendor that built the equipment it runs on, which concentrates the exposure rather than dividing it.
  - **Air-Gapped/Isolated:** included, and this is where the outcome's footprint differs from the Artificial Intelligence domain's Third-Party/Foundation Model API Dependency Governance, which excludes it for want of a route to a hosted endpoint: a disconnected enclave still runs models it acquired from a supplier and had delivered on media, and the supplier risk travels with the weights whether or not a network path does.
- **Affected Components:**
  - **Third-Party API Model, Self-Hosted Model, Foundation Model:** the three acquired-model populations a supplier finding actually attaches to, whether the program calls the model at a vendor's endpoint, runs a supplier-delivered model on its own infrastructure, or builds on a producer's foundation weights.
  - **Third-Party Runtime Service Dependency:** cited rather than the bare Application/API category, the application-layer surface a supplier finding reaches being the vendor-hosted model endpoint a fielded application calls at request time rather than the program's own code.
  - **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category, the vendor-supplied autonomy or sensor model above being a model fielded on equipment rather than the equipment as an asset class.
- **Security Impact:** Moderate, because the decisions made here direct and bound a supplier relationship without verifying anything themselves, the verification being held by the four assessments upstream and by the Artificial Intelligence domain's Model Provenance and Integrity Verification, and the residual the program elects to carry is recorded and expired in the Risk domain rather than here.

##### GV-4.6.1 Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow

- **Description:** Place each AI/ML supplier and adopted model in an organizational risk tier that folds the AI-specific exposures onto the supplier tier the general vendor process already assigned, and route any residual the program elects to carry into the Risk domain's Risk Acceptance Process for an authority-tiered decision rather than granting it here.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the risk-tolerance element of the outcome's RA-7 (partial) mapping.

  The exposures that distinguish an AI/ML supplier from any other are the ones a general security questionnaire has no question for: what the producer will not attest to about its training corpus, how often the model behind a stable API endpoint changes without notice or version, whether the program may continue using a model whose license or availability the supplier later restricts, and what the fallback is if it cannot. A tier that reduces to the vendor's general security posture has added nothing, since that tier already exists.

  It is Level 2 as written and rises to Level 1 wherever the program's tailored baseline includes SR-6 and the program fields an externally sourced model or a vendor-hosted model API, where the assessments it disposes of are themselves mandatory and a tier is what makes their output actionable.

  The acceptance decision is routed rather than taken here on the outcome's reasoning, and the routing record is what lets an assessor follow a finding from the assessment that raised it to the authority that carried it.

##### GV-4.6.2 Governance-Level Risk Assessment Findings Escalation and Remediation Tracking

- **Description:** Record each AI/ML supplier or model finding escalated from the technical assessments with its severity, its decided treatment, its owner, and its target date, and drive it to a closed disposition of a supplier fix, a compensating control, an accepted residual, or a decision to stop using the supplier or model.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the response element of the outcome's RA-7 (partial) mapping and claims neither CA-5 nor PM-4, on the reservation the outcome records and on the terms the sibling capability's two remediation trackers already set.

  It is Level 1 where the tiering above it is Level 2 because an assessment finding with no recorded disposition is an unanswered control obligation rather than an unrefined one, and it is the condition an assessor reading the four upstream assessments will look for.

  The available termini are narrower here than for a conventional supplier finding and are worth stating before the first one arrives: a model producer will not retroactively fix a training-corpus disclosure gap, and no compensating control removes the exposure of a foundation model whose weights the program cannot inspect, so the honest dispositions for that population are acceptance, substitution for the runner-up the Artificial Intelligence domain's Model Selection and Justification record already names, or withdrawal of the use case through the sibling AI/ML Governance Review Board.

  A finding that recurs across several model suppliers is a clause problem rather than a supplier problem and belongs back in the sibling capability's Standard Security Clause Library, which is the point Vendor Assessment Findings Remediation Tracking records for the general population.

### GV-5 Authorization Management

Everything an AO ever sees of this program arrives through this capability. It carries a tailored requirement set through design, implementation, categorization, and evidence into an adjudicated decision, then keeps that decision current rather than letting it decay into a date on a letter. Two of its artifacts are the framework's own account of where it sits: the Security Architecture and Design Document (SADD) is the design step RMF leaves unnamed between Select and Implement, and the Security Implementation Plan is what Step 3 becomes once tools, products, and sequencing are settled. Nothing technical is enforced here, which is the point: an outcome built anywhere else in the framework and recorded in none of these artifacts is, from the position the AO decides from, an outcome the program cannot show it built.

#### GV-5.1 Security Architecture and Design Document (SADD)

- **Description:** RMF moves from Step 2, which selects and tailors the controls, to Step 3, which implements them, and names nothing in between; the SADD is that missing Step 2.5. Apply the FSSDF against the AO-scoped requirement set to produce it, grouping the tailored controls into coherent subsystems, settling what the architecture looks like across the program's cloud, on-premises, and cyber-physical environments, and building in the automation and posture-visualization disciplines no single control family owns. Approve it, and revise it whenever the requirement set is retailored or the estate stops matching what it describes, because every other artifact in this capability is derived from it.
- **NIST Control Mapping:**
  - **PL-8 (full):** claimed full on the clause-by-clause reading the Third-Party and Supply Chain Governance capability's Supply Chain Risk Management Plan (SCRM) applied to SR-2, the elements mapping onto the three activities without residue: developing an architecture that describes the approach to protecting confidentiality, integrity, and availability, describes how it integrates into and supports the enterprise architecture, and states its assumptions about and dependencies on external systems and services is SADD Development and Authoring; reviewing and updating it at a defined frequency to reflect enterprise architecture change is SADD Periodic Review and Revision; and reflecting planned architecture changes in the program's security plans and procurements is what that same revision hands to the sibling Security Implementation Plan and System Security Plan (SSP).
  - **PL-8(1) (full):** claimed alongside the base rather than left to a tailoring decision, because allocating controls to architectural layers and ensuring the allocated controls operate in a coordinated and mutually reinforcing manner is not an incidental property of the SADD but the reason the introduction gives for the design step existing at all: a tailored control set implemented component by component, each control in isolation, is exactly the result the enhancement forbids.
  - **PM-7 (partial):** claimed partial on the reasoning the SCRM recorded for PM-30: the control's subject is an organization-wide enterprise architecture developed with consideration for security, privacy, and the resulting risk, which sits above any one program, and where such an architecture exists the SADD conforms to it rather than replacing it, PL-8's enterprise-integration clause being what ties the two together. This is the claim the sibling capability's Zero Trust Maturity Assessment and Roadmap reserved here by name when it declined both PL-8 and PM-7, and the reservation is honored in the direction it was written.
  - **Declined:** PL-8(2) is not claimed, its subject being the sourcing of allocated controls from different suppliers, which is a supply chain determination held by that capability's Critical Component/Vendor Dependency Mapping rather than an architectural one. PM-7(1) is not claimed, its subject being the offloading of non-essential functions to other systems or providers. SA-17 is not reopened, the Application domain's Security Requirements Definition holding it partial for the allocation of controls to application components, and SA-8 is held by that same outcome; the SADD sits above both, allocating across the whole estate rather than inside one application. PL-2 is the sibling SSP's and is not touched here, the distinction being that an architecture states what the program will build and the SSP records what it built.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the SADD spans the whole authorization boundary by construction, and one that describes only the enterprise IT estate leaves the control-system enclave and the isolated enclave designed by nobody.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason the deployment field lists every environment, the design allocating controls across the whole boundary rather than a subset of it, and a SADD written against the enterprise IT estate alone leaves the model estate designed by nobody.
- **Security Impact:** High, because PL-8 is drawn into the Moderate and High baselines, and the condition a program without a SADD ends up in is the one the introduction describes, controls implemented reactively and component by component with no one having reasoned about how they interact.

##### GV-5.1.1 SADD Development and Authoring

- **Description:** Apply the FSSDF's pillars, domains, capabilities, and outcomes against the program's AO-scoped requirement set to produce the SADD, recording for each tailored control the outcome or outcomes that satisfy it, the environments it applies in, and the dependencies on external systems and services the design assumes.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the development clause of the outcome's PL-8 (full) mapping together with the whole of its PL-8(1) (full) claim, the allocation of controls to architectural layers being what the framework's hierarchy performs when it is applied.

  Effort is High rather than Moderate because the work is interpretive rather than clerical: a control that three domains partly satisfy has to be resolved into a named owner and named contributors before any of them can be assigned, and that resolution is the product.

  A tailored control the PMO ISSE cannot place under any outcome is a framework gap in the sense the Control Mapping Methodology's gap identification step describes and is recorded as one here rather than deferred to the SSP, where it would first surface as an unimplemented control with no explanation attached.

##### GV-5.1.2 SADD Review and Approval

- **Description:** Put the drafted SADD in front of the performer engineering leads and the ISSM for review, secure approval from the authority the program's policy hierarchy designates, and issue the approved document to the engineers who will build against it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Approval fixes the frequency the sibling revision activity runs on rather than leaving that frequency to be chosen there, which is the arrangement every plan-type deliverable in the framework uses.

  Review by the performer engineering leads is not a courtesy: a design approved without them produces outcomes nobody costed, and the first place that surfaces is the sequencing work the sibling Security Implementation Plan does next.

  Where the program routes architectural decisions through the sibling capability's Security Governance and Steering Committee, approval is taken there under its existing decision authority rather than through a workflow invented for this document.

##### GV-5.1.3 SADD Periodic Review and Revision

- **Description:** Re-examine the SADD on the cadence its approval fixed, revising it when the AO retailors the requirement set, an overlay is applied, the categorization changes, or the architecture in the field diverges from the one the document describes.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review-and-update and change-propagation clauses of the outcome's PL-8 (full) mapping and supersedes the One-Time issuance the authoring activity produces.

  The trigger that fires most often is upstream rather than internal, a retailoring or overlay decision taken by the AO under JSIG invalidating design content without anything inside the program having changed, which is why the review is written against the requirement set and not against the build.

  The change-propagation clause is discharged by pushing each accepted revision into the sibling Security Implementation Plan's sequencing and into the SSP's control-implementation statements, so a design change that reaches neither is caught during the review rather than found during an assessment.

  A change arriving through the Device and Infrastructure domain's Asset Lifecycle Change Control that alters the architecture, rather than a configuration inside it, is routed here rather than absorbed as a configuration change.

#### GV-5.2 Security Implementation Plan

- **Description:** Where the SADD defines what must be built, RMF's Step 3 decides what to build it with and in what order, and in the FSSDF's terms that step is the Security Implementation Plan. Work the SADD through with the performer engineers, choosing the actual tools, cloud services, or on-premises products that realize each outcome, tailoring each choice to the environment it lands in, and sequencing rollout against the program's funding, dependency, and schedule constraints. Approve the result and keep it current as products are substituted and sequencing slips, since this, not the SADD, is the plan whose outcomes become issue-tracker stories and whose activities become their tasks. The introduction's Section 1.2 states that the FSSDF is not the Security Implementation Plan, and nothing here disturbs that: this outcome names the plan as a deliverable the program owes and fixes who authors and approves it, without the framework absorbing the tool and vendor decisions it exists to keep out.
- **NIST Control Mapping:** None
  - **Declined:** no SP 800-53 Rev 5 control takes product selection and rollout sequencing as its subject, and the catalog's nearest neighbors were each considered and declined. PL-2 is the sibling System Security Plan (SSP)'s and describes a different document at a different moment: the SSP records how each control is implemented once these decisions have been carried out, the realized counterpart to the still-prospective choices recorded here, which is the distinction the introduction's Section 5.4 draws. PL-8 is the sibling SADD's, and its clause requiring planned architecture changes to be reflected in procurements is discharged by that outcome's revision activity handing them to this plan rather than by this plan claiming a share of the control. SA-3 is not reached: its subject is a system development life cycle with security and privacy considerations built into it, held partial across the Application and Artificial Intelligence domains at the granularity of the pipeline that builds software, and a control rollout plan is not an SDLC. SA-2 is likewise held partial by the Application domain's Capability Gap Identification and Planning and Security Requirements Definition for the resource and requirement determinations it names, and PM-3's subject is capital planning and investment requests made above the program. CM-9's subject is a configuration management plan, which is the Device and Infrastructure domain's Configuration Management Plan (CMP), and it is left there rather than opened by a plan whose subject is initial build sequencing. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap, Responsible AI Policy and Principles, and AI/ML Regulatory Mapping each recorded.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the plan sequences the whole SADD, and the sequencing most in need of writing down is the environment-specific kind, an isolated enclave receiving a capability months after the connected estate does.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the plan carries a product decision and a position in the rollout sequence for every outcome the SADD allocates, and the SADD reaches all of them.
- **Security Impact:** Moderate, because the plan chooses and orders rather than defines or enforces, the SADD above it holds the design and the SSP below it holds the record, and a program without one still builds to the SADD, just in whatever order each team reaches its own work.

##### GV-5.2.1 Security Implementation Plan Development and Authoring

- **Description:** Take each SADD outcome and record the tool, cloud service, or product that will implement it, the environment-specific tailoring that choice requires, the team accountable for delivering it, and its position in a rollout sequence built around funding, dependencies, and the program's schedule.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Sequencing is where this plan earns its existence, and dependency order is the constraint teams most often discover late: identity is prerequisite to most of the Protect pillar, logging is prerequisite to every Operate pillar detection, and a rollout that funds detection before the telemetry it detects on will spend twice.

  Record the outcome each product decision serves rather than only the product, because a plan listing tools without the outcomes behind them cannot be re-derived when a vendor is dropped.

  This is also the point at which the outline's structure is carried into the issue tracker, each outcome becoming a story and each activity its task, so a plan authored in a form that cannot be imported creates a transcription step that gets performed once and never again.

##### GV-5.2.2 Security Implementation Plan Review and Approval

- **Description:** Circulate the plan to the engineering, contracting, and budget stakeholders whose commitments it assumes, obtain approval from the program authority able to commit those resources, and publish the approved sequence to the teams executing it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The approving authority for this plan is not the same as for the SADD, and the difference matters: a design can be approved inside the security organization, whereas a sequence that assumes money and staff can only be approved by whoever controls them, and a plan approved without them is a schedule nobody is bound to.

  Contracting is named alongside engineering because a product decision recorded here frequently requires a clause the Third-Party and Supply Chain Governance capability's Standard Security Clause Library already holds, and discovering that after award is the expensive order to do it in.

##### GV-5.2.3 Security Implementation Plan Periodic Review and Revision

- **Description:** Revisit the plan on the cadence its approval fixed, and rework the sequence when a selected product is substituted, a SADD revision adds or removes an outcome, a dependency slips, or funding moves, so what is recorded stays what teams are actually working to.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The cadence is quarterly rather than annual because this is the fastest-moving document in the capability: it tracks procurement and delivery reality rather than design intent, and an annual review of a rollout sequence produces a document describing last year's plan and this year's excuses.

  A plan that has silently diverged from what teams are building is worse than none, because the SSP's implementation statements are written from it and will inherit the divergence.

  Where a substitution changes what a control's implementation actually is rather than only which product provides it, the change is carried into the SSP and the sibling Security Controls Traceability Matrix (SCTM) rather than closed here.

#### GV-5.3 System Security Plan (SSP)

- **Description:** An architecture states what a program intends to build and the SSP records what it did. Author the plan that defines the system's components and operational context, names the individuals holding its security roles, identifies the information types it processes, stores, and transmits, carries the categorization and its rationale, names the baseline and overlays in force, and describes how every control in the tailored set is implemented or planned. Have the authorizing official or their designated representative approve it before it governs, distribute it to the people it binds, protect it from unauthorized disclosure and modification, and update it whenever the system, its environment, or an assessment finding makes a statement in it untrue.
- **NIST Control Mapping:**
  - **PL-2 (full):** claimed full, and the reasoning is the clause-by-clause one the SCRM applied to SR-2 rather than that conclusion carried across. The control's development elements are the SSP's own contents and are produced by SSP Development and Authoring; the authorizing official's approval before the plan is implemented and the distribution of copies are taken by SSP Review and Approval; the review at a defined frequency and the update on system, environment, or assessment-finding change are taken by SSP Periodic Review and Revision; and the protection of the plan from unauthorized disclosure and modification is met by holding it under the marking, version control, and access restriction the program applies to its other authorization artifacts. PL-2 carries no active enhancement in SP 800-53 Rev 5, its three former enhancements having been withdrawn and their content incorporated elsewhere, so the base citation is the maximum available specificity and there is no enhancement left to a sibling of the kind that made CP-2's base claim a statement about division rather than about completeness. Two of the control's elements are populated rather than determined here, and both are named so an assessor is not left guessing: the information types come from the sibling Information Categorization and Selection Checklist (ITCSC), and the categorization with its supporting rationale from the sibling Security Categorization, which holds the RA-2 element requiring that result to be documented in this plan. The sibling Security Controls Traceability Matrix (SCTM) opens no PL-2 claim of its own, because the element requiring the controls in place or planned to be described with a rationale for tailoring decisions is held here, and an SCTM is that same statement rendered as a matrix; citing the control against both would count one obligation twice.
  - **PL-1 (partial):** claimed partial for the planning-family procedures dimension, closing a gap the sibling capability's Security Policy Framework opened by name: that outcome holds PL-1's policy tier and records this outcome as the still-missing procedures counterpart, the same disjoint-by-layer arrangement it records for SC-1 with the Key Management Plan (KMP), IR-1 with the Incident Response Plan (IRP), and SR-1 with the SCRM. PL-1 has no enhancements in Rev 5.
  - **PL-7 (partial):** claimed partial for the concept of operations content the Description's operational-context clause already carries, how the system is used to accomplish the mission, its operational environment, and the individuals holding its key roles, held as a section within this plan rather than as a standalone CONOPS document; the claim is partial because PL-7 also covers the system's relationships with other organizations, which can extend beyond what this outcome documents on its own.
  - **Declined:** PL-4 is not touched, the sibling capability's Rules of Behavior and Acceptable Use Policy holding it full.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the SSP covers the whole authorization boundary, and the content it carries for no other reason is the isolated enclave's and the control-system estate's own implementation statements, which no enterprise-scoped plan would contain.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the plan defines the system's components and writes an implementation statement for every control in the tailored set, which reaches whatever the boundary contains rather than a chosen subset of it.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, PL-2 and PL-1 both being drawn into every categorization tier's baseline, and this is the single document an assessor reads to learn what the program claims to have done.

##### GV-5.3.1 SSP Development and Authoring

- **Description:** Author the SSP, defining the system's components, boundary, and operational context, naming its security role holders, carrying in the information types and categorization the sibling outcomes determined, identifying the baseline and overlays in force, and writing an implementation statement for every control in the tailored set.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Extensive
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the development and protection clauses of the outcome's PL-2 (full) mapping, which is why marking and storage restrictions belong to it: a document listing every control, its implementation, and by implication its weaknesses is a targeting aid for anyone who obtains it, the same concern the SCRM records for its supplier content.

  Effort is Extensive rather than High because the volume is set by the tailored control count rather than by the document, and an implementation statement is written per control by whoever actually built it, which makes this the most widely distributed authoring effort in the capability.

  Statements are written from what the Security Implementation Plan delivered rather than from what the SADD designed, and a statement describing an intended product rather than the deployed one is the defect an assessor finds first.

  Where the program authors in OSCAL, this activity produces the machine-readable source and the human-readable document is rendered from it rather than maintained beside it.

##### GV-5.3.2 SSP Review and Approval

- **Description:** Route the drafted SSP through ISSM and stakeholder review, then have the authorizing official or their designated representative approve it before the plan is implemented, and distribute copies to the personnel and roles the program designates.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the plan-approval and distribution clauses of the outcome's PL-2 (full) mapping, and the approval it obtains is a separate act from the authorization decision the sibling Authorization to Operate (ATO) Process produces: this one accepts the plan as the description the system will be assessed against, that one accepts the risk of operating the system so described.

  Programs that collapse the two discover the cost when an assessment begins against a plan the AO never agreed was the right one.

  Distribution is bounded by the plan's own sensitivity, and the workable arrangement is the one the SCRM records, a scoped extract to the operating elements with the full document held to the approving authority and the security organization.

##### GV-5.3.3 SSP Periodic Review and Revision

- **Description:** Review the SSP on the cadence its approval fixed, and update it to address changes to the system or its environment of operation and problems identified during plan implementation or control assessments.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review and update clauses of the outcome's PL-2 (full) mapping and supersedes the One-Time issuance the authoring activity produces.

  The annual cadence is a floor, and the changes that actually drive revision arrive event by event: the security impact analysis performed under the Device and Infrastructure domain's Asset Lifecycle Change Control, which holds CM-4 full, is the most reliable single source of them, and a program that connects the two has an SSP staying current without anyone auditing it for currency.

  Assessment findings enter by the same route, through the Risk domain's Security Assessment Report (SAR) and Plan of Action and Milestones (POA&M), so a finding closable only by correcting an implementation statement closes here rather than staying open against an outcome that cannot close it.

##### GV-5.3.4 SSP Machine-Readable Authoring/Maintenance

- **Description:** Author and maintain the SSP as OSCAL source held under version control, generate the human-readable document from that source, and validate every change against the OSCAL schema in the same pipeline the program uses for code.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The bracket tag this activity carried is dropped now that Cross-Cutting Discipline records the designation as a structured field.

  It claims no share of the outcome's mapping, PL-2 being indifferent to the format its plan is kept in, and what it buys is downstream rather than local: an OSCAL-native SSP is consumed without transcription by the sibling Security Controls Traceability Matrix (SCTM)'s automation, by the Application domain's Evidence Export Pipeline, and by an assessor's own tooling, which is the argument that pipeline records for choosing the format.

  It is Level 3 because an authorization is granted against a document rather than a format, and no program has been denied one for authoring in a word processor.

  The failure mode to design out is a program that generates OSCAL from a document it continues to edit by hand, which produces two sources of truth and a rendering that drifts silently from the record, so the direction of authorship has to be settled before the first generation runs.

#### GV-5.4 Information Categorization and Selection Checklist (ITCSC)

- **Description:** Nothing downstream of a categorization is any better than the information-type list it was computed from. Enumerate every information type the system processes, stores, and transmits, working from the NIST SP 800-60 catalog and the values CNSSI 1253 establishes for national security systems, and record for each type a provisional confidentiality, integrity, and availability impact value with the rationale behind it. Refresh the checklist when the system takes on a new data source, mission, or user population, since a type that entered without being recorded is a type the system-level determination above it never saw.
- **NIST Control Mapping:**
  - **RA-2 (partial):** claimed partial for the information half of the control's first element, categorizing the information the system processes, stores, and transmits, together with the provisional impact values that categorization produces per type. It is disjoint by lifecycle stage from the sibling Security Categorization, which holds the system half of that element and the whole of the documentation and authorizing-official approval elements; both claims are partial and tracked together, the values recorded here being inputs rather than the system's categorization, and a program that stops at this checklist has a list of types and no baseline. This is the framework's first citation of RA-2, and four outcomes declined it by name and reserved it for this capability: the Application domain's Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire, the Artificial Intelligence domain's Self-Reported AI Risk and Data Profile Questionnaire, the Data domain's Data Discovery, Labeling, and Classification, and the sibling capability's AI/ML Use Case Inventory each recorded that an expectation, a declaration, or a governance tier is not a categorization issued against the program's information-type definitions, and this outcome is where those definitions are issued.
  - **Declined:** RA-2(1) is not claimed: its subject is an impact-level prioritization conducted across organizational systems to obtain additional granularity between them, which is a portfolio act performed above any single system's checklist, and forcing it here would put a comparison in the mapping this outcome does not make. CM-12 is not opened either, and the relationship to the Data domain's claim on it is disjoint and worth stating in the direction that keeps the two from merging: that outcome discovers where sensitive information physically resides and on which components, while this one enumerates the types the system is authorized to hold at all, so a discovery result with no corresponding checklist entry is a finding rather than a new row.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because information types attach to the system rather than to a hosting choice, and the entries most often missed are the control-system estate's process and telemetry data, which no connected-estate survey reaches.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the checklist enumerates what the system processes, stores, and transmits wherever inside the boundary that happens, and the entries most often missed are the model estate's training corpora and the control-system estate's process and telemetry data, neither of which resembles a document.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, RA-2 being drawn into every categorization tier's baseline, and every control selection the program makes is computed from what this checklist contains.

##### GV-5.4.1 Information Type Identification and Inventory

- **Description:** Enumerate every information type the system processes, stores, and transmits, mapping each to the NIST SP 800-60 catalog and to the national security system information types CNSSI 1253 defines, and record its source, its owner, and where inside the boundary it is held.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the identification half of the outcome's RA-2 (partial) mapping.

  Completeness is the whole difficulty, and the types that go missing are predictable: the security telemetry and audit records the system generates about itself, backup and archive copies held under a different retention rule than the live data, and information the system merely transits for another party without ever storing.

  The Data domain's Data Discovery, Labeling, and Classification is the check on this list rather than its source, and running it against a completed inventory is what turns an assertion of completeness into a tested one.

  Where mission data does not map cleanly to a catalog type, record the closest match and the deviation rather than inventing a type, because a locally invented type cannot be compared against any other program's categorization.

##### GV-5.4.2 Provisional Impact Value Assignment per Information Type

- **Description:** Assign each information type a provisional confidentiality, integrity, and availability impact value using the FIPS 199 levels as qualified by CNSSI 1253 for national security systems, and write down the rationale for every value departing from the catalog's recommended provisional value.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the provisional-value half of the outcome's RA-2 (partial) mapping.

  Recording the rationale is what makes an adjustment reviewable, and adjustment is normal rather than exceptional in a special access program, where the aggregation of otherwise unremarkable types and the consequence of their disclosure both routinely push a value above the catalog's default.

  Integrity and availability are the values most often assigned carelessly, since a program reasoning only about disclosure will set both low and then find at contingency planning time that the recovery objectives it needs are not supportable under the baseline it selected.

  The values are provisional by name because the system-level determination is made in the sibling Security Categorization and may depart from the highest value here on a documented basis.

##### GV-5.4.3 ITCSC Periodic Update

- **Description:** Re-run the checklist whenever the system takes on a new data source, mission, interconnection, or user population, and when a type is retired, so that the inventory and its provisional values describe the system as it now operates.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The trigger is change rather than a calendar, because an information type arrives with a system change and never with the passage of time, and the changes that introduce one are usually not recognized as categorization events by the people making them: a connection agreed under the sibling System Interconnection Agreements (ISA/MOU/MOA), a new feed into a training corpus, or a mission taking on a new customer each admit a type without any component changing.

  Connect the trigger to the security impact analysis the Device and Infrastructure domain's Asset Lifecycle Change Control already performs rather than relying on someone remembering to run it.

  An update that moves a provisional value is handed to the sibling Security Categorization for reassessment rather than being applied to the system categorization here.

#### GV-5.5 Security Categorization

- **Description:** The impact levels fixed here are inherited, unexamined, by every control selection the program makes afterward. Determine the system-level confidentiality, integrity, and availability impact levels from the provisional values the ITCSC assigned, applying the aggregation rule the program is bound by and documenting any departure from a straight high-water mark. Record the result and its supporting rationale in the System Security Plan (SSP), obtain the authorizing official's review and concurrence, and reassess when a change to the system's information, mission, or exposure would move a level.
- **NIST Control Mapping:**
  - **RA-2 (partial):** claimed partial for the system half of the control's first element, the categorization of the system itself, together with the whole of its second and third elements, documenting the categorization result and its supporting rationale in the security plan and verifying that the authorizing official or their designated representative reviews and approves the decision. The information half of the first element belongs to the sibling Information Categorization and Selection Checklist (ITCSC), the two are disjoint by lifecycle stage and tracked together, and the four outcomes that reserved RA-2 by name are recorded in that sibling's guidance rather than repeated here.
  - **PL-10 (partial):** claimed partial and the framework's first citation of the control, on the strength of the framework's own Control Mapping Methodology, whose first step states that the categorization this outcome issues determines the applicable control baseline. The claim is partial because the selection is recorded in the SSP rather than in an artifact this outcome maintains, and because for a national security system the baseline is drawn from CNSSI 1253 against the categorization rather than assembled here.
  - **Declined:** RA-2(1) is declined at the sibling ITCSC on reasoning that applies equally here. PL-11 is deliberately not claimed and is not recorded as an unsatisfied residual: tailoring the selected baseline is an RMF Step 2 act performed by the AO and SCA under JSIG, which the introduction's Section 2.1 places upstream of the FSSDF entirely, and the Control Mapping Methodology's gap identification step treats a control addressed outside the framework's scope as resolved rather than open, the disposition PE-1 and PS-1 already receive as the PSO's. The split is exactly the methodology's own boundary between its baseline-selection and tailoring steps, so the two controls land on opposite sides of it rather than being divided by judgment. The tailoring actions the AO takes are still recorded, in the SSP and per control in the sibling Security Controls Traceability Matrix (SCTM), so the program holds the record without claiming the act.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a categorization is issued against the system as a whole; where a program operates enclaves at different impact levels each is separately categorized, and the boundary between them is the sibling System Interconnection Agreements (ISA/MOU/MOA)'s concern rather than a reason to narrow this field.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, an impact level attaching to the system rather than to any one class inside it, and the baseline it selects reaching all of them at once.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, RA-2 and PL-10 both being drawn into every categorization tier's baseline, and a categorization set wrong is a defect propagating into every control the program does and does not implement.

##### GV-5.5.1 System-Level CIA Impact Determination

- **Description:** Compute the system's confidentiality, integrity, and availability impact levels from the ITCSC's provisional per-type values under the aggregation rule the program is bound by, and write down the reasoning for any level set above or below the highest provisional value.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the system half of the outcome's RA-2 (partial) mapping and the whole of its PL-10 (partial) claim, the baseline following directly from the levels determined here.

  A high-water mark across types is the default rather than the rule, and both directions of departure need writing down: aggregation can raise a level above every individual type when the combined holding is more sensitive than its parts, and a compensating architectural separation can justify a lower one, but only where that separation is real and named.

  Availability is the level a program is most tempted to understate and the one the Recovery domain will hold it to, since the recovery time and recovery point objectives the Contingency Plan (CP) commits to have to be supportable under the baseline this determination selects.

##### GV-5.5.2 Categorization Documentation and AO Concurrence

- **Description:** Record the determination and its supporting rationale in the System Security Plan (SSP), and route it to the authorizing official or their designated representative for review and concurrence before it is used to select the control baseline.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the documentation and approval elements of the outcome's RA-2 (partial) mapping, which are two obligations rather than one: the control requires the result to be documented in the security plan and separately requires verification that the authorizing official reviewed and approved it, so a categorization recorded in the SSP that no AO ever concurred in satisfies half the control.

  Concurrence taken here is what makes the baseline defensible later, because the expensive moment to learn that an AO disagrees with a categorization is after a year spent building to the baseline it selected.

  The record goes into the SSP rather than into a standalone memorandum, which is where the control requires it and where the sibling SSP outcome expects to find it.

##### GV-5.5.3 Categorization Periodic Reassessment

- **Description:** Reassess the categorization when the ITCSC changes, a new interconnection or mission alters what the system holds or supports, or a threat or consequence assumption behind a level stops holding, and re-route any changed determination for AO concurrence.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A categorization that rises is the case programs handle badly, because the new baseline brings controls that were never designed, and the honest response is to treat the increase as a SADD revision feeding a Security Implementation Plan revision rather than as a documentation change.

  The annual review is a floor and the real triggers arrive from the sibling ITCSC's change-driven update and from the sibling System Interconnection Agreements (ISA/MOU/MOA), a new connection to a higher-impact system being the classic uncaptured cause.

  Where a reassessment moves a level, whether the change is significant enough to require reauthorization is decided by the sibling Ongoing Authorization rather than judged here.

#### GV-5.6 System Validation Letter

- **Description:** Between a system being built and a system being authorized sits an attestation that what was built is what was designed. Draft the letter in which the program's security authority states, against named evidence, that the system has been implemented in accordance with its approved design and documented control implementations and that its Body of Evidence is complete and accurate. Submit it to the authorizing official or designated authorizing official on the program's established path, track it to a recorded response, and reissue it when a system change invalidates what it attested. Both the letter's necessity and its addressee are set by the program's AO and DAO arrangement rather than by the catalog, and where the AO requires no such letter the outcome is tailored out rather than met by a substitute artifact.
- **NIST Control Mapping:** None
  - **Declined:** the validation letter is a JSIG-side instrument rather than a control the catalog names, and the three nearest neighbors are each held elsewhere. CA-2 covers selecting an assessor, developing an assessment plan, assessing the controls, producing the assessment report, and providing the results, and it is reserved by name for the Manage pillar, split between the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and the Compliance domain's Control Assessment Scheduling and Annual Security Review, a reservation the sibling capability's Zero Trust Maturity Assessment and Roadmap and AI/ML Regulatory Mapping have both already honored; an attestation is not an assessment, and nothing is independently tested here. The assessment's own product and its delivery to the AO are the Risk domain's Security Assessment Report (SAR), a different document with a different author: an assessor reports what they found, and this letter records what the program asserts. CA-6 is the sibling Authorization to Operate (ATO) Process's and is not double-claimed here, this letter being an input the AO weighs rather than the authorization act itself, and the plan-approval element of PL-2 is the sibling System Security Plan (SSP)'s. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap and Policy Exception Management both recorded.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the letter attests to the whole authorization boundary, and one that silently attests only to the connected estate is the failure it exists to prevent.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, the attestation covering what was built across the whole boundary rather than the classes whose evidence happened to be easiest to compile.
- **Security Impact:** Moderate, because the letter closes no exposure of its own and every fact it asserts is evidenced by an artifact carrying its own rating, but it is the point at which a named individual becomes accountable for the accuracy of the package, and a program without it distributes that accountability to nobody.

##### GV-5.6.1 Validation Letter Drafting and Evidence Compilation

- **Description:** Draft the letter's assertions and tie each one to the specific artifact in the Body of Evidence that supports it, so that no statement in the letter rests on anything but a named, dated, and locatable document.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** An assertion with no artifact behind it is the defect this activity exists to catch, and catching it while drafting costs a paragraph where catching it during adjudication costs a cycle.

  Draft against the sibling Body of Evidence (BOE) Compilation's inventory rather than from memory, because the letter and the package have to agree about what the package contains.

  Where a control is implemented but its evidence is not yet produced, say so in the letter with the date it will be, since an attestation later found inaccurate costs the program more than an acknowledged gap ever does.

##### GV-5.6.2 Validation Letter AO/DAO Submission and Tracking

- **Description:** Submit the signed letter with its package on the program's established path to the authorizing official or designated authorizing official, and track it to a recorded response, logging every request for clarification and the answer returned.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Submission and adjudication tracking run alongside the sibling Authorization to Operate (ATO) Process's own tracking rather than in a second register, and the two are best kept as one thread against one package, since an AO who asked a question does not care which outcome owns the answer.

  Record who signed as well as what was signed: the letter's value is that a named authority put their signature to it, and one submitted under an unclear signature authority will be returned.

  Where the program's arrangement routes through a designated authorizing official, record the delegation instrument alongside the submission so the chain is legible without a separate inquiry.

##### GV-5.6.3 Validation Letter Renewal on System Change

- **Description:** Reissue the letter when a system change, a categorization change, or a new interconnection invalidates an assertion it made, rather than letting a signed attestation stand against a system it no longer describes.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The trigger set is the one the sibling Ongoing Authorization defines for reauthorization, and running both from a single determination keeps a program from reissuing a letter for a change that did not warrant it or, far more commonly, from not reissuing one for a change that did.

  A stale attestation is worse than an absent one, since the AO is entitled to rely on it and will.

  Where the change is significant enough to require reauthorization, the reissued letter accompanies the new package rather than standing on its own.

#### GV-5.7 System Interconnection Agreements (ISA/MOU/MOA)

- **Description:** A system's risk stops being entirely its own the moment it exchanges information with another. Identify every external system the program exchanges information with, document each connection's interface characteristics, the security and privacy requirements and controls on either side, the responsibilities each party holds, and the impact level of what crosses. Put every exchange under a signed instrument, whether an interconnection security agreement, a memorandum of understanding, or a memorandum of agreement, and review and renew them on a fixed cadence so that no exchange keeps running under terms neither party has looked at since it was stood up.
- **NIST Control Mapping:**
  - **CA-3 (full):** claimed full and the framework's first citation of the control, which appears nowhere else in the corpus. Its three elements map onto the three activities without residue: approving and managing the exchange of information through agreements of the selected type is ISA/MOU/MOA Development and Signatory Approval; documenting the interface characteristics, security and privacy requirements, controls, responsibilities, and the impact level of the information communicated is what Interconnecting System Identification and Boundary Documentation produces and the agreement then carries; and reviewing and updating the agreements at a defined frequency is Interconnection Agreement Periodic Review and Renewal. CA-3's first five enhancements were withdrawn in SP 800-53 Rev 5, leaving two.
  - **CA-3(7) (partial):** claimed partial for its identification element, the transitive downstream exchanges reachable through the systems this outcome documents, which the identification activity records; its second element, ensuring those exchanges cease when the downstream controls cannot be verified or validated, is a boundary enforcement act held in substance by the Network and Environment domain rather than by an agreement, which is what keeps the claim partial.
  - **Declined:** CA-3(6) is declined on the same reasoning applied at the base level: verifying that an individual or system transferring data holds the requisite authorization before that data is accepted is a runtime check performed at the boundary, closest to that domain's Cross Domain Solution (CDS) Transfer Procedures, and an agreement outcome claiming it would be claiming an enforcement it does not perform. CA-9 is not touched, the Network and Environment domain's Platform Service Network Integration holding it partial for internal system connections; the two controls divide cleanly on whether the connected system sits inside the authorization boundary or outside it, and an outcome claiming both would erase that line.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** an exchange with an external system is documented and put under a signed instrument wherever the program's connected estate runs.
  - **Cyber-Physical System (OT/ICS):** listed because the IT/OT boundary is an exchange between differently governed estates whether or not the two are separately authorized.
  - **Air-Gapped/Isolated:** the environment worth defending on this list, because a disconnected enclave still exchanges information, by accredited cross domain transfer and by physical media, and an exchange conducted by courier needs an agreement for the reasons a network one does.
- **Affected Components:**
  - **Remote Access/VPN Gateway:** the vendor support tunnel and third-party entry point the identification activity hunts for.
  - **Private Connectivity/Dedicated Circuit:** the private inbound path a routine system-to-system exchange runs over.
  - **Cross-Domain/Boundary Transfer:** the accredited mechanism an isolated enclave's exchanges depend on.
  - **Object/File Storage:** the file drop that same identification activity names as the connection a program is most likely to have forgotten.
  - **Removable Media:** narrower than its siblings, resting on the courier and physical-media exchange an isolated enclave conducts rather than on every agreement the program signs.
  - **External/Federated Trust:** the cross-organizational identity relationship an agreement establishes.
  - **API/Interface Contract:** the declared interface an agreement's terms are written against.
  - **Industrial Controller/SCADA:** the IT/OT boundary the outcome's Deployment Type already defends. Everything on this list is cited at the sub-value level rather than at its parent, since an agreement attaches to a specific path, interface, store, and trust relationship rather than to the estate behind any of them, which is also why Compute is dropped outright rather than narrowed: an agreement documents the interface and the responsibilities on either side of it, and no activity under this outcome reaches the workloads behind either. Endpoint/Workstation and AI/ML System are excluded on the same principle, an interconnection terminating on a system's interfaces and the stores behind them rather than on a user's device, and a model shared with an external party travels as data across one of the listed interfaces rather than constituting an interconnection of its own.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, CA-3 being drawn into every categorization tier's baseline, and an undocumented exchange is an uncontrolled path into and out of the boundary that no internal control compensates for.

##### GV-5.7.1 Interconnecting System Identification and Boundary Documentation

- **Description:** Identify every external system the program exchanges information with, document each connection's interface characteristics, the information types and impact level crossing it, the controls each side relies on and the responsibilities each party holds, and record the downstream systems that information can reach through those connections.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the documentation element of the outcome's CA-3 (full) mapping and the identification element of its CA-3(7) (partial) claim.

  Discovery matters more than documentation here, because the connections a program knows about are already documented and the ones that will surprise it are the file drop stood up for a one-time data pull and never torn down, the vendor support tunnel, and the interface inherited with a system the program absorbed.

  Reconcile the list against what the network actually carries, using the Network and Environment domain's boundary and flow records rather than a survey of system owners.

  Transitive exchange is where documentation most often stops early: knowing which system the program hands data to is not the same as knowing where that system forwards it, and the second question is the one the enhancement asks.

##### GV-5.7.2 ISA/MOU/MOA Development and Signatory Approval

- **Description:** Develop the agreement instrument appropriate to each exchange, carry the documented interface, requirements, controls, responsibilities, and impact level into its terms, and obtain signature from the authority on each side empowered to bind their organization.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the approval and management element of the outcome's CA-3 (full) mapping.

  Time Estimation is Medium-term rather than Short-term because the schedule belongs to the other party's approval chain rather than to the program's, and an agreement with an organization that categorizes its systems differently will spend most of its calendar on that difference.

  Name the terms that will be needed under pressure rather than only the ones needed to sign: what each side owes the other on notification of a compromise, which is the path the Response domain's Incident Response Plan (IRP) has to be able to follow outward, and what happens to the exchange when one side's authorization lapses.

  Signature authority is the clause most often got wrong, since a technical lead on either side can agree to an interface but cannot bind the organization whose risk it changes.

##### GV-5.7.3 Interconnection Agreement Periodic Review and Renewal

- **Description:** Revalidate every agreement on the program's review cycle and on any change to either system's categorization, controls, or authorization status, and renew, revise, or terminate the exchange rather than letting an expired agreement carry live traffic.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review-and-update element of the outcome's CA-3 (full) mapping.

  The condition to design for is the expired agreement whose traffic never stopped, which is the normal result of a review that produces a finding but no enforcement point; pairing each expiry date with the boundary rule permitting the flow is what makes termination a real option rather than a recommendation.

  Renewal is also the natural moment to re-run the transitive question, since a partner's own downstream connections change without any notification obligation to this program.

  A partner whose authorization has lapsed is a decision for the sibling Ongoing Authorization and, where the residual is carried rather than resolved, for the Risk domain's Risk Acceptance Process, not one to be taken inside the review.

#### GV-5.8 Authorization to Operate (ATO) Process

- **Description:** This is the outcome the rest of the framework is ultimately read against. Assemble the authorization package from the artifacts this capability and the Risk and Compliance domains produce, submit it on the program's established path, and drive it through the authorizing official's risk determination to a recorded decision. Track every condition the AO attaches and every plan of action item the decision rests on through to verified closure, so that what the program is permitted to do and on what terms stays legible without being reconstructed from correspondence.
- **NIST Control Mapping:**
  - **CA-6 (partial):** claimed partial for its first four elements: assigning a senior official as the authorizing official for the system and for the common controls available for inheritance, the AO's acceptance of inherited common controls and authorization of the system to operate before it commences operations, and the common control authorizing official's authorization of those controls for inheritance. The remaining element, updating the authorizations at an organization-defined frequency, belongs to the sibling Ongoing Authorization; the two claims are partial, disjoint by lifecycle stage, and tracked together. This is the claim three outcomes reserved here by name: the Application and Artificial Intelligence domains' Deployment Risk Threshold Evaluation outcomes each declined CA-6 on the grounds that a per-release or per-model promotion operates inside an authorization the AO has already granted, and the sibling capability's AI/ML Governance Review Board declined it on the grounds that permission to begin engineering work is not an authorization to operate.
  - **PM-10 (partial):** claimed partial for managing the security and privacy state of the system through an authorization process and integrating that process into the organization-wide risk management program, which the assembly and adjudication activities perform and which the Risk domain's registers and acceptance tiers receive. Its remaining element, designating individuals to fulfill roles and responsibilities in the risk management process, is the sibling capability's Security Roles and Responsibilities and ISSO/ISSM Appointment Letters, and PM-10 has no enhancements in SP 800-53 Rev 5.
  - **Declined:** CA-6(1) and CA-6(2) are not claimed: both describe a joint authorization taken by multiple authorizing officials within or across organizations, an arrangement the framework does not assume any program holds, which is the basis on which the SCRM left IR-8(1)'s breach population to a tailoring decision. CA-5 and PM-4 are not claimed by the condition and closure activity, both being the plan of action and milestones and reserved by name for the Risk domain's Plan of Action and Milestones (POA&M), the reservation four sibling remediation trackers in the Third-Party and AI/ML Governance capabilities have already honored and which the Application domain's STIG Risk Tracking records from the other side while holding CA-5 partial for the application-layer register; what this outcome tracks is whether the items the authorization was conditioned on have closed, read from that POA&M rather than from a second one. CA-2 is the Compliance domain's.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because an authorization is granted over the whole boundary at once rather than environment by environment.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, the decision covering whatever the boundary contains rather than the classes the package happened to describe well.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, CA-6 being drawn into every categorization tier's baseline, and this is the outcome without which no other outcome in the framework is permitted to operate.

##### GV-5.8.1 ATO Package Assembly and Submission

- **Description:** Assemble the authorization package from the SSP, the categorization, the Body of Evidence, the assessment and risk reports, the plan of action and milestones, and the interconnection agreements, confirm it is complete against the AO's stated package requirements, and submit it on the program's established path.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the state-management element of the outcome's PM-10 (partial) mapping.

  Assemble against the AO's own stated package requirements rather than a generic list, since the fastest way to lose a cycle is to submit a package complete by the program's definition and short by the reviewer's.

  The mechanical work of collecting and packaging belongs to the sibling Body of Evidence (BOE) Compilation and is not repeated here; what this activity adds is the confirmation that the package as submitted is the one the AO asked for and that its artifacts agree with one another, a categorization stated one way in the SSP and another in the letter being the inconsistency reviewers find first.

##### GV-5.8.2 AO Risk Determination and Adjudication Tracking

- **Description:** Track the package through the authorizing official's review to a recorded determination, logging every request for information, every clarification returned, and the terms of the decision including its type, its duration, and any inherited common controls accepted.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the whole of the outcome's CA-6 (partial) mapping, and the acceptance of inherited common controls is the element programs most often leave unrecorded and the one deciding what the program is and is not responsible for assessing.

  Time Estimation reflects the AO's calendar rather than the program's exertion, which is why a Moderate Level of Effort sits against a Medium-term estimate.

  Record the decision's terms and not only its outcome: an authorization carrying a duration, a scope limitation, or a set of conditions is a different grant from an unqualified one, and a program that files only the letter cannot answer what it is permitted to change without reauthorizing.

  Where the determination rests on a residual the AO elects to carry, the acceptance is recorded through the Risk domain's Risk Acceptance Process under its authority tiers rather than as a note in this log.

##### GV-5.8.3 ATO Condition/POA&M Closure Tracking

- **Description:** Track each condition the authorization imposed and each plan of action item it rests on to verified closure against the Risk domain's Plan of Action and Milestones (POA&M), escalating any item whose slip would reach the authorization's terms.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity claims neither CA-5 nor PM-4, on the reservation the outcome records and on the terms the framework's other remediation trackers already set; it consumes the POA&M rather than constituting one, and a program building a second register here will maintain two answers to the question of whether an item closed.

  What it adds over the POA&M is the authorization view: most items on a program's plan of action affect posture, and a small subset are the ones the AO's decision was conditioned on, so that distinction has to be carried as an attribute rather than inferred at the moment it matters.

  A condition approaching its date without closure is escalated before it lapses and not after, because a lapsed condition is a change in authorization status the sibling Ongoing Authorization has to act on.

#### GV-5.9 Body of Evidence (BOE) Compilation

- **Description:** An AO adjudicates a package rather than a program, and an artifact that existed but was not included did not exist that day. Inventory the artifacts the authorization package must contain, collect each from the outcome that owns it, and check the set for completeness, currency, and internal consistency before it is packaged. Version the result as a single reviewable submission so that what was sent, when, and against which revision of each artifact stays recoverable afterward. The relationship to the Compliance domain's Compliance Evidence Collection and Retention is one of draw rather than duplication: that outcome operates the program's continuing evidence repository and its retention rules, and this one draws a dated, versioned subset from it for a specific submission, so a program that stands up a second repository here has built a copy that will eventually disagree with the original.
- **NIST Control Mapping:** None
  - **Declined:** this outcome collects and packages rather than assesses or authors, and no SP 800-53 Rev 5 control takes that verb as its subject. Every artifact in the package carries its own citation from the outcome that produced it: PL-2 from the sibling System Security Plan (SSP), RA-2 from the sibling Information Categorization and Selection Checklist (ITCSC) and Security Categorization, CA-3 from the sibling System Interconnection Agreements (ISA/MOU/MOA), PL-8 from the sibling Security Architecture and Design Document (SADD), and the assessment, risk, and remediation citations from the Risk domain's Security Assessment Report (SAR), Risk Assessment Report (RAR), and Plan of Action and Milestones (POA&M). Claiming a control here would be claiming those contents a second time. CA-2 is reserved for the Compliance domain's Control Assessment Scheduling and Annual Security Review and is unreachable by a compilation activity in any case, since nothing is assessed here. SA-5's subject is administrator and user documentation obtained from a developer rather than an authorization package. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap recorded.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the package covers the whole boundary, and an artifact belonging to one environment left out of it is an artifact the AO adjudicates without.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, the inventory reaching whatever artifact each contributing outcome produces regardless of which part of the estate it describes.
- **Security Impact:** Moderate, because no exposure is closed here and every fact in the package is evidenced elsewhere, but an incomplete or internally inconsistent package is the most common reason an authorization decision is delayed, and the compensating position is only ever as good as the artifact owners' own discipline.

##### GV-5.9.1 BOE Artifact Inventory and Collection

- **Description:** Maintain the list of artifacts the package must contain, naming the outcome and the position accountable for each, and collect the current approved revision of every one ahead of a submission.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Naming the owning outcome rather than only the artifact is what makes a missing item actionable, since a package short one document needs a person to chase and not a gap to note.

  The list is derived from the AO's package requirements rather than invented, and it is worth holding open the distinction between an artifact the AO requires and one the program produces for its own use, because a package padded with the second obscures the first.

  Collection pulls from the Compliance domain's Compliance Evidence Collection and Retention wherever the artifact already lives there rather than asking its author for it a second time.

##### GV-5.9.2 BOE Completeness/Quality Review

- **Description:** Review the assembled set for missing artifacts, superseded revisions, unsigned approvals, and statements that contradict each other across documents, returning each defect to the outcome that owns the artifact rather than correcting it inside the package.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Correcting a defect inside the package is what this activity has to be designed against, because a package edited downstream and a source artifact edited upstream will disagree, and the disagreement will be found during an assessment, which is the one-way rule the Application domain's Evidence Export Pipeline records for its own exports.

  Cross-document consistency is where the real findings are and where a checklist review will not reach them: a categorization, a boundary description, and an interconnection list each appear in several artifacts written by different people at different times, and the version reaching the AO has to agree with itself.

  Run the review far enough ahead of submission that a returned defect can actually be fixed, since a review whose findings land in the submission week produces a decision to submit anyway.

##### GV-5.9.3 BOE Version Control and Submission Packaging

- **Description:** Package the reviewed set as a single versioned submission recording the revision of every artifact it contains and the date it was assembled, and retain it so that any past submission can be reproduced exactly as the AO received it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Reproducibility is the requirement that justifies the activity: an AO's question six months after a decision is about what the package said at the time, and a program holding only current artifacts cannot answer it.

  The retained submission is a snapshot rather than a second copy of the live documents, and it is the record of record for nothing in it, each artifact staying with its owning outcome.

  Package sensitivity is the aggregate of its contents rather than the maximum of them, which usually places the assembled submission above every individual artifact inside it, and that is a marking decision worth taking deliberately rather than inheriting.

#### GV-5.10 Security Controls Traceability Matrix (SCTM)

- **Description:** A control set the program can only discuss in prose cannot be checked control by control by anybody. Build the matrix carrying every control in the tailored set to the implementation that satisfies it, the component or outcome providing it, its inheritance status, and the evidence behind it, so that a reviewer can traverse the set row by row. Validate it against the System Security Plan (SSP) so the two never disagree, and update it whenever the tailored set or an implementation changes. It is not the separately maintained JSIG traceability artifact the introduction's Section 1.2 keeps outside the FSSDF: this is the program's own matrix, and the implementation narratives, assessment results, and control status constituting the evidentiary record stay in that artifact.
- **NIST Control Mapping:** None
  - **Declined:** PL-2 is deliberately not claimed here, and the reasoning is stated rather than assumed because the temptation is real. The control's element requiring the plan to describe the controls in place or planned for meeting the security and privacy requirements, with a rationale for any tailoring decisions, is the SCTM's substance, and it is held inside the sibling System Security Plan (SSP)'s full claim. An SCTM and an SSP's control-implementation section are one obligation rendered twice, as narrative and as a matrix, and citing PL-2 against both would count a single control against two artifacts and leave an AO unable to tell which of them satisfies it. What this outcome contributes beyond that rendering is the reconciliation the introduction's Section 5.4 names, checking the framework's own design-level mapping against the SSP's implementation record so the two stay in agreement, and no Rev 5 control takes that reconciliation as its subject. CA-2 belongs to the Compliance domain's Control Assessment Scheduling and Annual Security Review and is not reachable here, a traceability matrix recording what is implemented rather than testing whether it works. PL-11 is not claimed either: the matrix records the AO's tailoring actions and their rationale without performing them, that act sitting upstream of the framework for the reason the sibling Security Categorization sets out. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap recorded.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the matrix spans the tailored set entire, and a control implemented only inside one environment still needs the row that says so.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, each row naming the outcome or component providing the implementation, which can be any of them.
- **Security Impact:** Moderate, because it makes the program's control coverage checkable without implementing or verifying anything itself, and the compensating position is the SSP, which carries the same information in a form that is complete but far slower to traverse.

##### GV-5.10.1 SCTM Development

- **Description:** Build a row for every control and enhancement in the tailored set, recording the implementation that satisfies it, the outcome or component providing it, whether it is system-specific, inherited, or hybrid, and the evidence artifact supporting it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Inheritance status is the field that repays the most attention and the one most often left blank: a control the program believes it inherits from a hosting provider or a common control provider, and that the provider does not believe it offers, is a gap nobody is working, and the row is where that disagreement becomes visible.

  Seed the matrix from the framework's own outcome-level NIST Control Mapping rather than from a blank template, since that mapping is the design intent the implementations were built to, but treat a row ending there as unfinished: a design-intent citation names what an outcome was meant to satisfy, and this matrix has to record what was actually built.

  A control in the tailored set with no row is the gap the Control Mapping Methodology's gap identification step describes, surfacing here at per-control granularity rather than at the outcome granularity the SADD works in.

##### GV-5.10.2 SCTM Review and Validation against SSP

- **Description:** Compare every row against the corresponding implementation statement in the SSP, and reconcile any control where the matrix and the plan describe the implementation, its provider, or its inheritance status differently.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the activity the outcome's whole contribution rests on, and the direction of authority has to be fixed before the first reconciliation rather than argued at each one: the SSP is the authoritative statement of how a control is implemented, and where the two disagree the matrix is corrected unless the review finds the SSP itself wrong, in which case the correction goes to the sibling SSP Periodic Review and Revision.

  That is the rule the sibling capability's Control-to-Requirement Traceability Maintenance records from its own side.

  Semi-annual is a floor rather than the working cadence, most reconciliation happening on change through the sibling update activity, and the scheduled pass exists to catch the changes that reached one document and not the other.

##### GV-5.10.3 SCTM Periodic Update

- **Description:** Update the matrix when the AO retailors the control set, an overlay is applied, the categorization moves the baseline, or an implementation is replaced, and carry the same change into the SSP so the two move together.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The trigger is a change to the control set or to an implementation rather than a calendar, and the two sources differ in how they announce themselves: a retailoring arrives as a decision from the AO and is easy to notice, while a replaced implementation arrives as a Security Implementation Plan revision or a change ticket and is not, which is why the second path needs a connection to the Device and Infrastructure domain's Asset Lifecycle Change Control rather than a reminder.

  A control removed by retailoring keeps its row with its disposition recorded rather than being deleted, because an assessor comparing this year's matrix against last year's will ask what became of it.

##### GV-5.10.4 SCTM Automation via Machine-Readable Format (OSCAL) for Tool-Based Control Traceability

- **Description:** Maintain the matrix as OSCAL rather than as a spreadsheet, generating it from the same machine-readable source the SSP is authored in so that a control's implementation is stated once and rendered into both artifacts.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The bracket tag this activity carried is dropped now that Cross-Cutting Discipline records the designation as a structured field.

  Generating both artifacts from one source makes the sibling validation activity's reconciliation unnecessary for the fields it covers, which is a stronger result than automating the comparison would be: two documents that cannot disagree need no reconciling.

  It pairs with the sibling SSP Machine-Readable Authoring/Maintenance and is not worth attempting alone, since a machine-readable matrix generated from a hand-edited plan reintroduces the divergence it was built to remove.

  It is Level 3 for the reason that activity records, an authorization being granted against content rather than format, and the return is largest for a program carrying a large tailored set or several systems sharing common controls, where the manual alternative is a spreadsheet nobody can diff.

#### GV-5.11 Ongoing Authorization

- **Description:** An authorization granted on a Tuesday describes a system that changes on Wednesday. Feed the program's continuous monitoring output into a maintained view of authorization posture, agree in advance which changes and findings are significant enough to require the authorizing official to act rather than merely be informed, and report status to the AO on a committed cadence. Update the authorization on that basis, so the decision reflects the system as it now runs rather than the package submitted once.
- **NIST Control Mapping:**
  - **CA-6 (partial):** claimed partial for the element requiring authorizations to be updated at an organization-defined frequency, which is the whole of what ongoing authorization is in the control's terms. The other four elements are the sibling Authorization to Operate (ATO) Process's; the two claims are partial, disjoint by lifecycle stage, and tracked together.
  - **Declined:** CA-6(1) and CA-6(2) are declined at the sibling ATO Process on grounds that apply equally here. CA-7 was examined at length and is deliberately not claimed, and this is the hardest judgment in the capability, so the three considerations that decide it are recorded in full. First, the control's strategy, metrics, and monitoring-frequency elements are reserved by name for the Compliance domain's Continuous Monitoring Plan (ConMon), a reservation the sibling capability's Security Governance and Steering Committee and the Recovery domain's Backup Health and Operations Monitoring have each already recorded. Second, its ongoing-assessment and ongoing-monitoring elements are already held as disjoint subject-matter slices tracked jointly: AMP Compliance Verification for the identity and account-management surface, Unified Vulnerability Dashboard for the application portfolio's vulnerability posture, Model Drift Detection and Alerting for the fielded model estate, and Backup Health and Operations Monitoring for the backup and recovery measures, with STIG Risk Tracking, Architecture Risk Tracking, and Compliance Evidence Collection Automation holding CA-7(3), CA-7(4), and CA-7(6). Third, this outcome performs no monitoring of its own and consumes what those produce, which is why its first activity's heading names that consumption rather than asserting it. What it does with the result, deciding whether the authorization still holds and updating it when it does not, is CA-6's subject and not CA-7's, and opening a sixth CA-7 slice at the authorization altitude would put an assessment in the mapping this outcome does not run while adding nothing the CA-6 claim does not already carry. A program whose ConMon is not yet built should read that as a dependency rather than as licence to claim the control here. PM-31 is likewise the Compliance domain's ConMon, whose reporting clause is discharged against that plan's own cadence, and CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the authorization covers the whole boundary, and a posture view narrower than the authorization cannot answer whether the authorization still holds.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, a change or finding on any of them being capable of reaching a control the decision rested on.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, CA-6 being drawn into every categorization tier's baseline, and the uncompensated condition this outcome exists to prevent is a system operating for years under a decision taken against a package that stopped describing it.

##### GV-5.11.1 Continuous Monitoring Data Feed into Authorization Posture

- **Description:** Take the control status, assessment results, drift findings, and remediation state the Compliance domain's continuous monitoring program produces, and maintain them as a current view of whether each authorization condition and each control the decision rested on still holds.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity consumes continuous monitoring rather than performing it, which is the basis on which the outcome declines CA-7, and its dependency runs to the Compliance domain's Continuous Monitoring Plan (ConMon), Control Assessment Scheduling, and Automated Technical Control Compliance Monitoring rather than to any collection this capability stands up.

  The translation is the work: a failed benchmark check is a compliance finding, and what has to be produced here is the judgment of whether it touches a control the authorization decision rested on, which most findings do not.

  Build the view from the sources the program already has rather than waiting for all of them, since a posture view covering four control families honestly is worth more than one covering every family by assumption.

##### GV-5.11.2 Risk-Based Reauthorization Trigger Criteria

- **Description:** Agree with the authorizing official in advance which system changes, categorization changes, findings, and elapsed intervals require reauthorization, which require notification only, and which require nothing, and publish the criteria where the people making changes will encounter them.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Criteria agreed with the AO in advance are what make ongoing authorization a process rather than a run of individual negotiations, and the ones that pay are written against changes an engineer would recognize: a new interconnection, a categorization increase, a change of hosting environment, a control implementation replaced by a materially different one, or an authorization condition that lapsed.

  Publish them where the change arrives, in the Device and Infrastructure domain's Asset Lifecycle Change Control path and its Configuration Management Plan (CMP), because criteria held only inside the security organization get applied only when the security organization happens to hear about a change.

  The same criteria drive the sibling System Validation Letter's renewal and the sibling Security Categorization's reassessment, so they are written once and referenced rather than restated in three places.

##### GV-5.11.3 Periodic Authorization Status Reporting

- **Description:** Report authorization posture to the authorizing official on the committed cadence, covering the standing of each condition, the changes assessed against the trigger criteria since the last report, and any control whose status has moved in a way that bears on the decision.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the practical half of the outcome's CA-6 (partial) claim, since an authorization is updated at a frequency only where something reaches the AO on that frequency to update it against.

  Report against the trigger criteria rather than as a general posture summary, which keeps the report short and makes an absence of escalations meaningful: an AO who receives a dashboard learns the program's state, and an AO who receives an exception report learns whether their own decision still holds.

  It draws its content from the sibling posture view and from the Compliance domain's reporting rather than computing figures of its own, on the reasoning the sibling capability's Security Program Metrics/Posture Dashboard for Leadership Reporting records for aggregation, and Cross-Cutting Discipline is None rather than Visualize because what is delivered is a reported determination rather than a view.

## RK Risk

Risk analyzes threats and vulnerabilities, processes findings from across the program, and converts them into prioritized, resourced remediation work. It gives the program a defensible basis for deciding which exposures to accept, which to mitigate, and in what order. The domain is organized into three areas. Risk assessment and treatment establishes the methodology, appetite and tolerance, risk register, and the assessment and reporting artifacts, including the security assessment plan, security assessment report, risk assessment report, and plan of action and milestones. Threat intelligence adds a strategic, program-level view of the threat landscape that complements the operational intelligence work in the Operate pillar's detect function. Enterprise risk prioritization then ranks remediation across teams and grounds business impact analysis so that limited effort is directed at the highest-consequence exposures first. The capabilities move from measuring risk, to understanding the threats that drive it, to sequencing the work that reduces it.

### RK-1 Risk Assessment and Treatment

This capability is where the program's risk work becomes analytical and evidentiary rather than declarative. It runs from settling how risk is measured and how much of it the program will carry, through the register that holds every open exposure and the authority-tiered route by which one is formally accepted, to the assessment and reporting artifacts an authorizing official adjudicates against. Horizon scanning for the risk a technology brings before it is fielded closes the set, so that the first assessment of a new capability is not the one performed after it is already in production.

#### RK-1.1 Risk Assessment Methodology

- **Description:** Two engineers scoring the same finding differently is not a disagreement about risk, it is the absence of a method. Define the scoring model the program will use, whether qualitative, quantitative, or a hybrid, fixing the likelihood and impact scales, how the two combine into a rating, and what evidence a scorer must hold before assigning one. Publish it with worked application guidance, instruct the roles that will apply it, and recalibrate it on a set cadence so the scale keeps discriminating between the risks the program is actually seeing.
- **NIST Control Mapping:**
  - **PM-9 (partial):** claimed here by prior reservation: the sibling capability's Security Governance and Steering Committee and Policy Exception Management, and the AI/ML Governance capability's Responsible AI Policy and Principles, each declined the control and named this outcome together with the sibling Risk Appetite and Tolerance Definition as its home. The slice taken here is the risk management strategy's method: the control's discussion enumerates acceptable risk assessment methodologies and a process for evaluating risk across the organization among the strategy's contents, and that is what the scoring model, its application guidance, and its recalibration produce, discharging the develop, implement-consistently, and review-and-update elements for that component. The tolerance component of the same strategy is the sibling Risk Appetite and Tolerance Definition's, which is why both claims stay partial and are tracked together: a program that builds one without the other has either a scale with no threshold or a threshold with no scale. The strategy's remaining component, risk mitigation approaches, is not formally claimed by any outcome in this framework, but is substantively discharged by the sibling Risk Acceptance Process, the sibling Plan of Action and Milestones (POA&M), and the Enterprise Remediation Ranking Model, which between them define the program's mitigate, accept, and prioritization posture even though none cites PM-9 for it. PM-9 has no enhancements in SP 800-53 Rev 5.
  - **Declined:** RA-3 is deliberately not claimed even though it is the catalog's risk assessment control, because its conduct-an-assessment element is already held as three disjoint slices by the AI/ML Governance capability's AI/ML Use Case Inventory and by the Application and Artificial Intelligence domains' two Deployment Risk Threshold Evaluation outcomes, its integrate-across-tiers element by the sibling Risk Register and Tracking, and its documentation, review, dissemination, and update elements by the sibling Risk Assessment Report (RAR); defining the method by which an assessment is scored is not conducting one, and this outcome is the shared foundation those claimants rest on rather than a fourth claimant beside them. RA-1 is not reopened either: the family-level policy is issued by Security Governance Structure's Security Policy Framework, and the risk-assessment procedure slice covering prioritization and the risk-acceptance path is held by the Device and Infrastructure domain's Vulnerability and Patch Management Plan (VPMP), which recorded the subject split from its own side. PM-28 is the sibling Risk Appetite and Tolerance Definition's.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a single scale is the point: a control-system finding, a model finding, and an enclave finding that cannot be compared against each other cannot compete for the same remediation budget, and the framework already depends on that comparability in the Third-Party and Supply Chain Governance capability's Supply Chain Risk Assessment and Dependency Mapping, which states that its results are scored on this outcome's scale rather than a supply-chain-specific one.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same comparability reasoning, a finding raised against any of them being scored on this one scale rather than on a class-specific one.
- **Security Impact:** High on the foundational clause of the rating scale rather than the baseline-compliance clause, PM controls not being baseline-allocated in Rev 5: every scored decision the framework takes, every threshold, every prioritization, and every acceptance is expressed in units this outcome defines, and a program without it makes each of those decisions on a scale invented in the moment.

##### RK-1.1.1 Risk Assessment Methodology Definition

- **Description:** Select the scoring model the program will use, fix the likelihood and impact scales and the matrix or formula that combines them, and document the resulting methodology together with the evidence a scorer must hold before assigning a rating.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the develop element of the outcome's PM-9 (partial) mapping. Choose between qualitative and quantitative honestly rather than aspirationally: a quantitative model the program cannot feed with loss data produces false precision that is harder to argue with than a coarse qualitative band, and a hybrid that scores qualitatively and reports numerically is the worst of both. Define the scales so that the top band is reachable, since a scale on which nothing the program has ever seen would score critical is a scale that will be quietly ignored.

  The units settled here are consumed by name elsewhere in the framework, by the Third-Party and Supply Chain Governance capability's Supply Chain Risk Assessment and Dependency Mapping and by the domain's Enterprise Remediation Ranking Model, so a change to them is a change to those outcomes rather than a local edit.

##### RK-1.1.2 Methodology Application Guidance and Training

- **Description:** Write worked examples applying the methodology to real findings from the program's own estate, and deliver instruction on it to the roles that score risk through the Security Awareness and Training Program's role-based curriculum rather than as a parallel training program.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the implement-consistently element of the outcome's PM-9 (partial) mapping, which is the element a written methodology alone never satisfies. Worked examples do the work that definitions cannot: the disagreements that actually arise are about whether a specific compensating control lowers likelihood or impact, and no scale settles that in the abstract. Draw the examples from findings the program has already scored, including at least one that was scored wrongly the first time.

  AT-2 and AT-3 are not claimed here, the Security Awareness and Training Program holding both full, the same arrangement the AI/ML Governance capability's Responsible AI Policy and Principles recorded for its own awareness activity.

  It is Level 2 rather than Level 1 because an assessor will not withhold an authorization for want of worked examples, while a register scored inconsistently across three teams is a real and common defect.

##### RK-1.1.3 Methodology Periodic Review and Update

- **Description:** Recalibrate the methodology on the cadence its approval fixed, adjusting the scales when the register shows ratings clustering at one end, when a scored decision is overturned on appeal, or when the program's mission, categorization, or threat picture changes.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the review-and-update element of the outcome's PM-9 (partial) mapping. The signal to read is the distribution rather than any individual score: a register on which nearly everything is moderate is a register whose scale has stopped discriminating, and that is a methodology defect rather than a property of the program's risk. Rescoring the existing population after a scale change is the step programs skip, and skipping it leaves a register holding two vintages of rating that cannot be ranked against each other.

  Where the scales move, the sibling Risk Appetite and Tolerance Definition's bands are re-expressed in the new units in the same cycle, since a threshold stated in retired units silently changes meaning.

#### RK-1.2 Risk Appetite and Tolerance Definition

- **Description:** A program that has not said how much risk it will carry will discover its answer one acceptance at a time. State the appetite and tolerance the program operates under, expressed against mission criticality and data sensitivity rather than as a single organization-wide number, so that a threshold means something different for a mission-critical enclave than for a development sandbox. Bind each tolerance band to the authority entitled to accept a risk that reaches it, distribute the result to the people who will apply it, and revise both when the mission, categorization, or acceptance record says the bands no longer describe reality. NIST SP 800-39 treats the two as distinct, appetite being a broad, qualitative, organization-wide statement of risk-taking willingness and tolerance the tier- or category-specific quantified threshold derived from it, and this outcome deliberately operationalizes both together as one banded artifact rather than as two separately tracked documents: the qualitative appetite statement, risk-averse for mission-critical or classified holdings and more risk-tolerant for lower-consequence environments such as development sandboxes, is what motivates and is expressed through the tier-specific tolerance bands rather than standing apart from them.
- **NIST Control Mapping:**
  - **PM-28 (partial):** the more precise of the two citations, its elements naming organizational risk tolerance and the priorities and trade-offs considered for managing risk directly, alongside the distribution of risk framing results to designated personnel and their review and update at a defined frequency; those four are this outcome's three activities without residue. The claim stays partial because the control's other two identification elements, the assumptions and the constraints affecting risk assessments, risk responses, and risk monitoring, are recorded by the sibling Risk Assessment Methodology as part of the scoring model rather than claimed separately there, on the treatment Security Governance and Steering Committee applied to PM-29's appointment clause; the two outcomes are tracked together. PM-28 has no enhancements in SP 800-53 Rev 5.
  - **PM-9 (partial):** claimed by the same prior reservation the sibling Risk Assessment Methodology records, for the tolerance component of the risk management strategy, disjoint by component from that outcome's claim on the strategy's method.
  - **Declined:** RA-7 is deliberately not claimed here despite being the control whose language this outcome exists to make meaningful: the control requires findings to be responded to in accordance with organizational risk tolerance, and it is held as eight disjoint slices by the outcomes that actually respond, including the sibling Risk Acceptance Process. Setting the tolerance is not responding to a finding, and claiming RA-7 here would put a response in the mapping this outcome never performs.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because tolerance is set per mission and data criticality rather than per environment, and the bands that matter most are the ones covering the estate a general statement would omit: a control-system enclave whose availability tolerance is far narrower than the enterprise IT estate's, and an isolated enclave where a routine remediation timeline is not achievable.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, a band derived from mission and data criticality applying to whatever component carries the holding rather than to a subset of the estate.
- **Security Impact:** High. RA-7 is drawn into the Low, Moderate, and High baselines and is claimed in eight places across this framework, every one of which is discharged against thresholds this outcome sets, so a program without them has eight control claims resting on a number nobody wrote down.

##### RK-1.2.1 Risk Appetite/Tolerance Statement Development

- **Description:** Write the appetite and tolerance statement, setting for each mission-criticality and data-sensitivity tier the residual risk the program will carry without further action, the band that requires treatment, and the band that is never carried, and state the priorities and trade-offs behind each.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the tolerance and trade-off elements of the outcome's PM-28 (partial) mapping and the whole of its PM-9 (partial) slice. Express the bands in the sibling Risk Assessment Methodology's units so that a rating maps to a band without translation, since a tolerance stated in words against a scale stated in numbers is a tolerance somebody will have to interpret at exactly the moment interpretation is contested.

  A single organization-wide band is the failure mode worth naming: it is either too permissive for the mission-critical tier or too restrictive for everything else, and in practice it becomes the second while being waived into the first.

  The distribution the control requires is not incidental, and thresholds held inside the security organization are applied only when the security organization happens to be in the room, so publish the statement where the risk owners and the approval workflows will encounter it.

##### RK-1.2.2 Tolerance-to-Acceptance-Authority Tier Alignment

- **Description:** Map each tolerance band to the authority entitled to accept a risk that lands in it, from the ISSO and ISSM through the PMO ISSE to the authorizing official, and record the mapping in the place the program's acceptance and exception workflows will read it from.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This ladder is read by name from four places in the framework and is written once here rather than restated in any of them: the sibling Risk Acceptance Process's approval workflow, the sibling capability's Policy Exception Management, which states that its approval tiers align here rather than establishing a competing ladder, the AI/ML Governance Review Board's escalation path, and the AI/ML Vendor/Model Risk Assessment's routing of residual vendor risk.

  A ladder whose top rung is not the authorizing official is a ladder that will eventually accept, at a level below the AO, a risk the AO would not have accepted, which is the specific failure the tiering exists to prevent. Bind each tier to a role rather than a person so that the ladder survives a reassignment, and state what happens when the entitled authority is unavailable, because the alternative is that urgency decides the tier.

##### RK-1.2.3 Periodic Review and Revision

- **Description:** Revisit the appetite and tolerance statement on the cadence its approval fixed and whenever the mission, categorization, threat picture, or the program's own acceptance record indicates the bands no longer describe what is actually being carried.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the review-and-update element of the outcome's PM-28 (partial) mapping. The acceptance record is the honest input and the one most likely to be ignored: a band that is routinely exceeded and accepted anyway is a tolerance the program has already revised without saying so, and writing that down is more useful than defending the original number.

  Where the thresholds move, the outcomes that consume them re-run against the new values rather than waiting for their own cycles, an arrangement the AI/ML Governance capability's own periodic review already records from its side. A revision that tightens a band needs a transition position for the acceptances granted under the old one, since silently reclassifying them turns a compliant population into a backlog overnight.

  The threat picture named as a revision trigger has a specific source for the AI/ML population rather than standing as a general appeal to judgment: the AI/ML Governance capability's Program-Level AI Threat Assessment delivers its ranked findings here on the same event-driven basis, and an AI/ML tier's threshold is expressed in these bands rather than in a competing AI-specific tolerance document, on the same reasoning that keeps the control-system and isolated-enclave tiers in this one artifact instead of documents of their own.

#### RK-1.3 Risk Register and Tracking

- **Description:** Risk the program has identified but is not holding in one place is risk it tracks several times and reconciles never. Stand up a single register that receives identified risks from every source the program has, carries each with an owner, a score on the program's methodology, a treatment decision, and a status, and is reviewed and reported on a fixed cadence. Integrate it with the POA&M and the SCTM so that a risk, the remediation plan answering it, and the control it bears on are linked records rather than three copies, and give leadership a view of the whole population.
- **NIST Control Mapping:**
  - **RA-3 (partial):** claimed for the element requiring risk assessment results and risk management decisions from the organization and mission or business process perspectives to be integrated with system-level risk assessments, which is what a single register receiving findings from every tier and every source performs and what no other outcome in the framework does. The claim is disjoint by element from the three the framework already holds for the control's conduct-an-assessment element, the AI/ML Governance capability's AI/ML Use Case Inventory and the Application and Artificial Intelligence domains' two Deployment Risk Threshold Evaluation outcomes, and from the sibling Risk Assessment Report (RAR)'s claim on its documentation, review, dissemination, and update elements; this is the element and population arrangement this file already uses for PM-11 across AI/ML Use Case Inventory and AI/ML Governance Review Board. The base is cited because RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than integration, the reason both Deployment Risk Threshold Evaluation outcomes recorded, and RA-3(1) is held by Supply Chain Risk Assessment and Dependency Mapping and by the Artificial Intelligence domain's Model Selection and Justification.
  - **PM-6 (partial):** claimed for the dashboard activity, by prior reservation: Security Governance and Steering Committee claimed PM-6 partial for the leadership-facing program view and named this outcome's Enterprise Risk Posture Dashboard and the Compliance domain's Compliance Posture Dashboard as the feeder views whose own slices settle when those capabilities are populated. The slice taken here is the register population's own measures of performance, disjoint from the leadership aggregation above it and tracked with it, and PM-6 has no enhancements in Rev 5.
  - **Declined:** CA-5 and PM-4 are the sibling Plan of Action and Milestones (POA&M)'s and are not opened here: the register holds the risk, the POA&M holds the remediation commitment answering it, and the integration activity below exists precisely so that the two are one record rather than a second plan of action, which is what every remediation tracker in this pillar has been told not to build. CA-7(4) is not reopened, the Application domain's Architecture Risk Tracking holding it for risk monitoring within the continuous monitoring strategy, and CA-7's strategy and frequency elements remain the Compliance domain's Continuous Monitoring Plan (ConMon)'s.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the register's value is that it holds everything, and a register scoped to the connected enterprise estate leaves the control-system and isolated enclaves tracked in a spreadsheet somebody else owns.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, a class left off the register being a class whose exposures are tracked somewhere the program does not reconcile.
- **Security Impact:** Moderate rather than High, because every risk in the register is identified, treated, and enforced by outcomes carrying their own ratings, and what is added here is that they are visible and rankable in one place, which materially increases risk when missing but does not itself open an uncompensated path.

##### RK-1.3.1 Risk Register Structure and Intake Process

- **Description:** Define the register's schema, the fields every entry carries and the states an entry can occupy, and open a named intake route from each finding source the program has so that a risk identified anywhere reaches the register without depending on who happened to notice it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) integration claim, since integration across tiers is a schema and intake property before it is a review property. The schema decides what can be asked later: without fields naming the source finding and the control the risk bears on, the register cannot answer whether a given assessment finding was ever dispositioned, which is the first question an assessor asks of it.

  The treatment decision field is populated from the standard SP 800-30/SP 800-39 risk-response taxonomy: mitigate and accept are the two dispositions this framework already implements, through the sibling Plan of Action and Milestones (POA&M) and the sibling Risk Acceptance Process respectively; avoid is a live option, for example decommissioning an asset rather than remediating it; and transfer/share, while uncommon in a JSIG or government context, is named as available in principle even where it is rarely exercised.

  Name the routes rather than inviting submissions, since a general mailbox collects what people remember to send; the sources this framework already produces are the Application domain's STIG Risk Tracking and Architecture Risk Tracking, the Artificial Intelligence domain's certification gates and Risk Acceptance and Approval Log, the sibling capability's Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking, the Compliance domain's Annual Security Review and audit findings, and the sibling Emerging Technology Risk Assessment.

  Deduplicate on intake rather than at review, because the same weakness arriving from a scan and from an assessment will otherwise be treated twice and closed once.

##### RK-1.3.2 Risk Owner Assignment and Status Tracking

- **Description:** Assign every register entry a named individual accountable for its treatment and hold each entry's status current through that owner, rather than through a periodic sweep performed by the security organization on everyone's behalf.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** An owner is a person rather than a team, and a register whose entries are owned by organizations is one where no individual is answerable for any of them.

  Assignment is also the moment a risk the program cannot own becomes visible: a supplier weakness, a shared-service dependency, or an inherited common control has no owner inside the program, and the honest result is an escalation rather than an assignment to whoever sits nearest the problem.

  Status maintained by the security organization on the owner's behalf is the pattern to avoid, since it produces a register that is accurate on review day and stale on every other, and it quietly relocates accountability to the people keeping the record.

##### RK-1.3.3 Risk Register Periodic Review and Reporting

- **Description:** Work the register on a fixed cadence with the owners present, re-scoring entries whose circumstances changed, closing those whose treatment completed, and report the population's shape to the steering committee and the ISSM.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** Report the population's shape rather than its contents, since a list of every open entry is unreadable and an aging profile broken out by score band and owner is not. Aging carries more information than count: a register whose total holds steady while its oldest quartile keeps aging is a program closing easy items and accumulating hard ones, and no open-item total shows that.

  Decisions the review cannot settle escalate through the sibling capability's Governance Decision/Action Item Tracking rather than being carried as recurring agenda items, and an entry the review finds nobody intends to treat goes to the sibling Risk Acceptance Process for an authority-tiered decision rather than being left open as a form of deferral.

##### RK-1.3.4 Risk Register Automation/Integration with POA&M and SCTM

- **Description:** Integrate the register with the POA&M and the SCTM so that a risk, the remediation plan answering it, and the control it bears on are linked records maintained once, and generate the views each of the three needs from that single store rather than from three synchronized copies.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The bracket tag this activity carried is dropped now that Cross-Cutting Discipline records the designation as a structured field. This is where the automation and currency content CA-5(1) contributed to PM-4 when it was withdrawn is discharged in practice, but the claim itself stays with the sibling Plan of Action and Milestones (POA&M) so that nothing here reads as a second plan of action, which is the position every remediation tracker in this pillar has been held to.

  Linked records beat synchronized ones for the same reason the Authorization Management capability's SCTM Automation via Machine-Readable Format (OSCAL) for Tool-Based Control Traceability gives: two stores that cannot disagree need no reconciling, and a reconciliation job is an admission that they can. Pair the work with that activity rather than doing it alone, since the SCTM is one of the three endpoints.

  It is Level 2 because a program can maintain the three by hand and many do, and the return scales with the size of the finding population rather than with the tailored control count.

##### RK-1.3.5 Enterprise Risk Posture Dashboard

- **Description:** Build the view showing register status by score band and owner, POA&M item aging against milestone dates, and every entry currently sitting above the program's tolerance thresholds, refreshed from the integrated store rather than assembled by hand before each meeting.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-6 (partial) mapping and is the activity that reservation was written for, the bracket tag it carried being dropped now that Cross-Cutting Discipline records the designation. The threshold-breach panel is the one that changes behavior, because it is the only view in the program that answers a question with a defined right answer: an entry above tolerance is either being treated, accepted by the entitled authority, or neither, and only the third case needs anyone's attention.

  Build it on the sibling integration activity rather than beside it, since a dashboard assembled from exports is stale by construction and will be trusted anyway. It feeds rather than duplicates the sibling capability's Security Program Metrics/Posture Dashboard for Leadership Reporting, which aggregates this view with the Compliance domain's, on the aggregation reasoning that outcome records.

#### RK-1.4 Risk Acceptance Process

- **Description:** Some residual risk will be carried rather than removed, and the only question is whether the program decides that deliberately or by attrition. Provide the route by which a residual risk is proposed for acceptance, assessed against the program's tolerance bands, and granted by the authority those bands entitle, and record every granted acceptance with its scope, its compensating measures, its accepting authority, and the date it expires. Re-decide acceptances on their own cadence, since one that nobody revisits is indistinguishable from a control the program quietly stopped intending to build.
- **NIST Control Mapping:**
  - **RA-7 (partial):** claimed as an eighth slice, disjoint by population from the seven the framework already holds: the remediation prioritization the Device and Infrastructure domain's Vulnerability and Patch Management holds, the compensating-control disposition Unpatchable/Legacy Asset Compensating Controls holds, the design-level disposition the Application domain's Architecture Risk Tracking holds, the release-gate and model-gate responses the two Deployment Risk Threshold Evaluation outcomes hold, the per-model-version acceptance record the Artificial Intelligence domain's Risk Acceptance and Approval Log holds, and the AI/ML supplier residual the AI/ML Vendor/Model Risk Assessment holds. The population left for this outcome is the one none of those covers: general risk register entries, and any finding the program elects to accept that is not already dispositioned at one of those gates, including the residuals routed here by name from the AI/ML Governance Review Board, Vendor Assessment Findings Remediation Tracking, Supply Chain Risk Finding Remediation Tracking, the Authorization Management capability's ATO Condition/POA&M Closure Tracking and Interconnection Agreement Periodic Review and Renewal, and Policy Exception Management's escalation path. The reasoning is the one the Artificial Intelligence domain's log recorded when it distinguished a durable acceptance record from the gate responses beside it, applied a level up: those seven decide within a scope, and this one is the program's general instrument for a decision no gate owns. The boundary against the sibling capability's Policy Exception Management is stated there from the other side and matters in practice: an exception is the approved, time-bound deviation from a written requirement, an acceptance is the decision to carry the residual risk that deviation leaves, and a request whose residual exceeds the program's tolerance is escalated here for an authority-tiered decision rather than granted there. RA-7 has no enhancements in SP 800-53 Rev 5.
  - **Declined:** CA-6 is deliberately not claimed, extending the reasoning the Artificial Intelligence domain's log set out at length: no authorizing official is assigned here, no system is authorized, and no authorization is updated on a frequency, and the decisions taken here are taken under a delegation inside an authorization the AO has already granted, so treating a per-finding acceptance as the authorization act would misstate who authorized what; CA-6 is the Authorization Management capability's. CA-5 and PM-4 are the sibling Plan of Action and Milestones (POA&M)'s: an acceptance is the commitment not to remediate and a POA&M item is the commitment to, and a finding treated as both, accepted now and scheduled for later, carries an entry in each rather than one entry in the wrong register.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a residual can arise against any finding anywhere, and the acceptances hardest to avoid are the ones from the control-system and isolated enclaves, where a required control frequently has no implementable form.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, the residual being carried against whichever component the underlying finding arose on.
- **Security Impact:** Moderate, because the acceptances themselves are proposed and enforced at outcomes carrying their own ratings, and what this adds is that they are decided by the entitled authority, bounded in time, and visible in one place instead of being taken informally by whoever was blocked.

##### RK-1.4.1 Risk Acceptance Request and Approval Workflow

- **Description:** Open the route by which a risk owner proposes an acceptance, requiring the residual score, the compensating measures relied on, and a proposed duration, and route each request to the authority the sibling Risk Appetite and Tolerance Definition's tier alignment entitles to grant it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping, the control's operative requirement being that the response accord with organizational risk tolerance, which is what routing by band enforces. The routing rule is the substance rather than the form, on the terms the Artificial Intelligence domain's Risk Acceptance Decision Capture and Approval Routing set: an acceptance granted by whoever was available is a decision the program cannot defend afterwards, and the entitled authority is never the team whose delivery the finding is blocking.

  Requiring the compensating measures in the request is what separates an acceptance from a surrender, since a residual stated with nothing beside it is usually an unstated assumption that some other control covers it.

  A request that cannot state a duration is a request to change a requirement, and it belongs to Policy Exception Management or to a retailoring conversation with the AO rather than here.

##### RK-1.4.2 Risk Acceptance Documentation and Expiration Tracking

- **Description:** Record each granted acceptance in the risk register as an entry carrying the accepted risk, the granting authority, the compensating measures, and a mandatory expiration date, and track those dates so an expiry surfaces before it passes rather than after.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** An entry with no expiration is not an entry, the position the Artificial Intelligence domain's log took for its own population and the one this outcome depends on entirely, since an acceptance that never comes up again is a control the program decided not to implement without recording that decision.

  Hold acceptances in the sibling risk register rather than in a separate log, which is what lets the sibling dashboard show accepted risk beside open risk and stops the program from answering the question of its posture twice.

  Reference the source finding rather than restating it, on the pattern the Application domain's Architecture Risk Register Maintenance established, so that a re-tested finding updates one record instead of leaving two accounts to drift apart.

##### RK-1.4.3 Risk Acceptance Periodic Re-Review

- **Description:** Re-decide each acceptance at its expiration and on the program's review cadence against the current tolerance bands, and treat one that has been extended repeatedly as a finding about the program rather than about the risk.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** Re-decide rather than renew, and re-decide against the tolerance bands as they now stand rather than as they stood when the acceptance was granted, since a tightened band is exactly the condition that should reopen a carried risk.

  The extension count is the figure worth reporting and the one a live register will never show: a risk accepted for thirty days and extended eleven times reads identically to one accepted for a year, and only the extension history distinguishes a program that keeps re-deciding from one that decided once and meant it.

  Where the underlying condition has become remediable, close the acceptance and open an item on the sibling Plan of Action and Milestones (POA&M) rather than extending on the basis that remediation is now planned.

#### RK-1.5 Security Assessment Plan

- **Description:** An assessment nobody scoped in advance produces findings nobody agreed were in scope. Author the plan naming the controls and enhancements to be assessed, the assessment procedures that will determine whether each is effective, and the environment, team, and role assignments the assessment will run under, then secure the authorizing official's approval of that plan before any assessment activity begins. Revise it as the tailored control set, the system, or the assessment scope changes, so that every cycle runs against a plan the AO has actually seen.
- **NIST Control Mapping:**
  - **CA-2 (partial):** claimed for two of its elements: developing a control assessment plan describing the controls and enhancements under assessment, the assessment procedures to be used to determine effectiveness, and the assessment environment, team, and roles and responsibilities, and ensuring that plan is reviewed and approved by the authorizing official or designated representative before the assessment is conducted. Those two elements are this outcome's authoring and approval activities without residue, and the sibling Security Assessment Report (SAR) holds the control's report-production and results-provision elements on the same element-disjoint basis; the two claims are partial, disjoint, and tracked together. The control's remaining elements, selecting the assessor or assessment team and assessing the controls themselves, are left to the Compliance domain's Control Assessment Scheduling and Annual Security Review, whose own activities name assessor assignment and coordination and annual review execution directly. This division needs stating plainly, because four existing passages reserve CA-2 by name for the Compliance domain and whoever populates that domain will read them: Zero Trust Maturity Assessment and Roadmap, the AI/ML Governance capability's AI/ML Regulatory Mapping, and the Authorization Management capability's System Validation Letter and Body of Evidence (BOE) Compilation each declined CA-2 and pointed at Control Assessment Scheduling and Annual Security Review. Each declination is honored in the sense that mattered to it: none of those four assesses anything, and none of them is a control assessment plan or an assessment report, so none was deciding where the plan and report elements land, the Risk domain's own outcomes not yet being populated when they were written. Two of them in fact point in this direction from the other side. System Validation Letter states that the assessment's own product and its delivery to the AO are the Risk domain's Security Assessment Report (SAR), a different document with a different author, and Body of Evidence (BOE) Compilation states that the package's assessment and risk citations come from the Risk domain's Security Assessment Report (SAR) and Risk Assessment Report (RAR). The Operate pillar's Adversary Emulation and Detection Validation names the position outright when it declines CA-2, recording that the assessment apparatus belongs to the Manage pillar's Security Assessment Plan, Security Assessment Report (SAR), and Control Assessment Scheduling outcomes, the first two of which are this capability's. The split adopted here is therefore by element rather than by domain, and what remains for the Compliance domain is the recurring cycle's cadence, its assessor selection, and its execution, which is what those two outcomes' headings and activities describe. A program should read the two claims as one obligation met in two places and should not treat CA-2 as satisfied until both are built.
  - **Declined:** CA-2(1), CA-2(2), and CA-2(3) are left with the Compliance domain's Control Assessment Scheduling and Annual Security Review, all three attaching to who assesses and how rather than to the plan or the report; the base control is therefore cited rather than an enhancement, on the framework's general rule, none of CA-2's three enhancements describing plan authoring or AO approval more precisely than the element itself already does. PL-2 is the Authorization Management capability's System Security Plan (SSP)'s and is not touched here, an assessment plan describing how the controls will be tested rather than how they were implemented.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the plan scopes the assessment of the whole authorization boundary, and one that silently omits the control-system or isolated enclave produces an assessment report the AO will read as covering them.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, the plan placing controls in scope wherever in the boundary they are implemented.
- **Security Impact:** High on the baseline-compliance clause: CA-2 is drawn into the Low, Moderate, and High baselines, and an assessment conducted without an AO-approved plan is one whose scope and adequacy the AO has no basis to accept.

##### RK-1.5.1 Security Assessment Plan Development and Authoring

- **Description:** Author the security assessment plan, listing each control and enhancement in the tailored set that the cycle will assess, the examine, interview, and test procedures that will determine effectiveness for each, and the assessment environment, team composition, and role assignments the assessment will run under.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the plan-development element of the outcome's CA-2 (partial) mapping. Draw the control list from the Authorization Management capability's Security Controls Traceability Matrix (SCTM) rather than restating the tailored set here, since a plan built from a second copy will eventually assess a control the AO retailored out and miss one the AO added.

  Procedures come from the assessment procedure catalog the framework's references name rather than being written fresh, and the ones that need local work are the tailored and overlay-added controls the catalog does not cover. Where the assessment is performed by an independent security control assessor, the plan is authored with them rather than handed to them, because a procedure the assessor will not accept is a scoping argument deferred to the worst possible moment.

  Effort is High because the interpretive work, deciding what evidence would actually determine effectiveness for a control that three outcomes partly implement, is the product rather than the transcription.

##### RK-1.5.2 Security Assessment Plan Review and Approval

- **Description:** Circulate the plan to the ISSM and the assessment team for review, and obtain the authorizing official's or designated representative's approval of it before any assessment activity begins.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review-and-approval element of the outcome's CA-2 (partial) mapping, and it is the one element the control places explicitly before the assessment rather than around it: an approval obtained after the fieldwork is not the control's requirement, however complete the resulting package looks. What approval buys the program is the end of the scope argument, since a finding produced under an approved plan cannot later be dismissed as out of scope, and a control omitted under an approved plan is the AO's omission rather than the program's.

  Approval also fixes the cadence the sibling revision activity runs on rather than leaving that cadence to be chosen there, the arrangement every plan-type deliverable in this framework uses.

##### RK-1.5.3 Security Assessment Plan Periodic Review and Revision

- **Description:** Revise the assessment plan whenever the AO retailors the control set, the system changes materially, or a previous cycle showed a procedure that could not produce a determination, and re-approve it on the cadence its approval fixed.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The most useful revision input is the previous cycle's report: a control determined other than satisfied for want of evidence rather than for want of implementation is a procedure defect, and repeating the same procedure the next year produces the same unusable determination.

  Which controls a given cycle covers is set by the Compliance domain's Control Assessment Scheduling, and this activity revises the plan those cycles run against rather than setting the cadence itself, which is the practical shape of the element split the outcome records. A retailoring by the AO reaches this plan through the SCTM, so a program whose SCTM is current has this revision as a diff rather than a rewrite.

#### RK-1.6 Security Assessment Report (SAR)

- **Description:** What the assessor found is the program's only independent account of whether its controls work. Produce the SAR documenting, for each control and enhancement assessed, the determination reached, the evidence examined to reach it, and the specific weakness behind any determination other than satisfied. Validate it for coverage and accuracy against the plan it was run under, then deliver it to the authorizing official and to the stakeholders whose decisions depend on what it says.
- **NIST Control Mapping:**
  - **CA-2 (partial):** claimed for the elements requiring a control assessment report documenting the results of the assessment to be produced and the results to be provided to organization-defined individuals or roles. The claim is disjoint by element from the sibling Security Assessment Plan's claim on the plan-development and plan-approval elements, and both are disjoint from the assessor-selection and control-assessment elements left to the Compliance domain's Control Assessment Scheduling and Annual Security Review; the full reasoning for that three-way split, including how it reconciles against the four existing passages that reserve CA-2 for the Compliance domain by name, is recorded once under the sibling Security Assessment Plan and is not repeated here. One arrangement is flagged for whoever populates the Compliance domain: the recurring cycle's findings, including those the Annual Security Review's execution activity produces, are reported through this outcome rather than through a second report format, and that capability should record the position from its side. The authorship distinction the Authorization Management capability's System Validation Letter drew is the one to preserve in implementation: an assessor reports what they found and the validation letter records what the program asserts, and a SAR edited into agreement with the program's own position has become the second document while still being labeled the first.
  - **Declined:** CA-2(1), CA-2(2), and CA-2(3) go with the assessor-selection element rather than with the report. RA-3 is not claimed here, the risk-focused synthesis of these findings being the sibling Risk Assessment Report (RAR)'s and a control determination not being a statement of program risk. CA-5 and PM-4 are the sibling Plan of Action and Milestones (POA&M)'s: a weakness recorded here becomes an item there rather than carrying a remediation plan inside the report, which is what keeps the assessor's product free of the program's commitments.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the report covers whatever the approved plan scoped, which is the whole boundary.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, a determination being recorded for each scoped control wherever in the estate it is implemented.
- **Security Impact:** High on the baseline-compliance clause, CA-2 being drawn into every baseline, and because the SAR is the single artifact in the package that is not the program's own account of itself.

##### RK-1.6.1 SAR Development and Authoring

- **Description:** Document, for every control and enhancement the approved plan placed in scope, the assessor's determination, the evidence examined to reach it, and the specific weakness or deficiency behind any determination other than satisfied.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the report-production element of the outcome's CA-2 (partial) mapping. A determination with no evidence cited is an opinion, and it is the form a report takes when the assessment ran short of time, so the evidence citation is the field to protect when the schedule compresses.

  Record a determination for every control the plan scoped, including the ones that passed, because a report listing only failures cannot demonstrate coverage and leaves the AO unable to tell an assessed control from an unassessed one.

  Write each weakness so that a POA&M item can be opened directly from it, naming the affected component and the condition rather than the control number alone, since a finding stated only as a control identifier is re-diagnosed by whoever has to fix it.

##### RK-1.6.2 SAR Review and Validation

- **Description:** Check the report against the approved assessment plan for coverage, confirm that every determination is supported by the evidence cited, and resolve factual disputes with the system owner before delivery rather than after.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Validation is factual rather than editorial, and holding that line is what preserves the report's independence: the program may dispute whether the assessor read a configuration correctly and may not dispute the determination that follows once the reading is agreed.

  The coverage check against the plan catches the failure that otherwise surfaces at the worst time, a control the plan scoped that no procedure was actually run against, which reads in the report as an absence rather than as an error.

  Where a dispute cannot be resolved, record both positions rather than dropping the finding, since an unresolved disagreement is information the AO needs and a silently removed finding is not something anyone can later reconstruct.

##### RK-1.6.3 SAR Delivery to AO/Stakeholders

- **Description:** Deliver the validated SAR to the authorizing official and to the ISSM, system owner, and program stakeholders the program's distribution list names, and record each delivery together with the handling caveats the report carries.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the results-provision element of the outcome's CA-2 (partial) mapping, the control naming the recipients as an organization-defined assignment, which means the list is settled in advance rather than assembled at delivery.

  Delivering to the AO alone is the common shortfall and leaves the people who must remediate reading about their own findings in a decision letter; the risk owners named in the sibling Risk Register and Tracking are recipients for the same reason.

  The report inherits the system's own marking and handling caveats, and in a program operating under a Program Security Officer's direction the distribution runs through the established path rather than a channel invented for this artifact.

  Onward routing is fixed: the SAR enters the authorization package through the Authorization Management capability's Body of Evidence (BOE) Compilation, its weaknesses enter the sibling Plan of Action and Milestones (POA&M), and its determinations are synthesized by the sibling Risk Assessment Report (RAR).

#### RK-1.7 Risk Assessment Report (RAR)

- **Description:** Control determinations are not risk, and they become risk only once someone reasons about what the deficiencies mean together, against this mission, in this threat environment. Synthesize the SAR's findings, the register's open entries, and the program's threat picture into the RAR, stating for each material risk the threat and vulnerability behind it, its likelihood and impact under the program's methodology, and the residual left after the controls actually in place. Review it against its sources, deliver it to the authorizing official as the risk basis the authorization decision rests on, and update it when a significant change invalidates what it described.
- **NIST Control Mapping:**
  - **RA-3 (partial):** claimed for four of its elements: documenting risk assessment results, which the control's selection permits in the security and privacy plans, the risk assessment report, or an organization-defined document, and this outcome is the second of those; reviewing the results at an organization-defined frequency; disseminating them to organization-defined personnel; and updating them at a defined frequency or when significant changes occur. The claim is disjoint by element rather than by population from the three the framework holds for the control's conduct-an-assessment element, the AI/ML Governance capability's AI/ML Use Case Inventory and the Application and Artificial Intelligence domains' two Deployment Risk Threshold Evaluation outcomes, each of which assesses at a use-case or release gate and none of which produces the program-level report, and it is disjoint from the sibling Risk Register and Tracking's claim on the integrate-across-tiers element. This is the element and population arrangement already used in this file for PM-11. The base is cited because RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than the report, the reason both Deployment Risk Threshold Evaluation outcomes recorded, and RA-3(1) is held by Supply Chain Risk Assessment and Dependency Mapping and by the Artificial Intelligence domain's Model Selection and Justification. The control's documentation element also permits recording results in the security plan instead, and a program that chooses that route still owes the review, dissemination, and update elements somewhere; the framework keeps the RAR separate because the SSP records what was implemented and the RAR records what remains risky, and a document merging the two is one an AO cannot read for either purpose.
  - **Declined:** CA-2 is not claimed, the assessment plan and the assessor's report being the sibling Security Assessment Plan and Security Assessment Report (SAR)'s and a risk synthesis not being a control determination. CA-5 and PM-4 remain the sibling Plan of Action and Milestones (POA&M)'s, since stating a risk is not committing to remediate it.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the report states the risk to the authorization boundary as a whole, and a risk picture omitting the control-system or model estate misstates the residual the AO is being asked to accept.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, a synthesis that silently drops one class understating the residual the AO adjudicates.
- **Security Impact:** High on the baseline-compliance clause: RA-3 is drawn into every baseline, and the RAR is the artifact on which the authorization's central question, whether the residual risk is acceptable, is actually argued.

##### RK-1.7.1 RAR Development and Authoring

- **Description:** Convert the SAR's deficiency determinations, the register's open entries, and the current threat picture into stated risks, scoring each on the program's methodology and recording the threat source, the vulnerability, the mission function affected, and the residual remaining after in-place controls.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the documentation element of the outcome's RA-3 (partial) mapping, and the synthesis is the work rather than the transcription: five low-severity deficiencies that together defeat one control objective are one material risk, and a report listing them as five is a spreadsheet with prose around it.

  Aggregation runs in both directions, since a single high-severity finding confined to a decommissioning subsystem is often less risk than its determination suggests, and saying so is more useful than inheriting the severity.

  Threat context comes from the domain's Threat Intelligence capability rather than from generic threat language, because a likelihood argued without reference to who would actually do this is a number the AO cannot check.

  Scores use the sibling Risk Assessment Methodology's units so that the report's risks are rankable against everything else on the register.

##### RK-1.7.2 RAR Review and Validation

- **Description:** Review the report with the ISSM and the risk owners, confirming that each stated risk traces to a SAR finding or register entry, that scores were applied consistently with the methodology, and that no material finding was lost in the synthesis.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review element of the outcome's RA-3 (partial) mapping. The traceability check is the one worth insisting on in both directions: a risk in the report with no finding behind it is either an unrecorded finding or an opinion, and a finding that appears in no risk statement was either judged immaterial, which should be recorded, or dropped, which should not have happened.

  Consistency of scoring across authors is the second check and the one that gets skipped when the report is written under deadline by several people, which is also when it is most needed.

  Where the review reveals that a risk is material only because a compensating control is assumed rather than implemented, the assumption becomes a register entry rather than a footnote.

##### RK-1.7.3 RAR Delivery to AO/Stakeholders

- **Description:** Issue the reviewed RAR to the authorizing official and the stakeholders the program names, then update and reissue it when a significant change to the system, its environment of operation, or its threat picture invalidates the risk it described.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the dissemination and update elements of the outcome's RA-3 (partial) mapping, and the update element is what keeps the RAR from becoming an annual artifact that is accurate on the day it is signed.

  What counts as a significant change is not decided here: the criteria are the Authorization Management capability's Risk-Based Reauthorization Trigger Criteria, written once and read from three places, so a change that triggers a reauthorization question also triggers a risk restatement rather than the two being judged separately.

  The report enters the authorization package through Body of Evidence (BOE) Compilation, and where the program operates under ongoing authorization it is the RAR rather than the ATO letter that the AO's periodic status reporting is argued against.

#### RK-1.8 Plan of Action and Milestones (POA&M)

- **Description:** A finding without a dated plan and a named owner is a finding the program has noticed rather than answered. Open a POA&M item for every weakness the program intends to remediate, carrying the corrective action, the resources required, the milestones and dates it will close against, and the owner accountable for reaching them, and monitor those milestones as they come due rather than at the end. Verify closure against evidence rather than against an owner's assertion, and report the plan's state on the cadence the program's reporting requirements set.
- **NIST Control Mapping:**
  - **CA-5 (partial):** claimed here by prior reservation, seven passages across the Third-Party and Supply Chain Governance, AI/ML Governance, and Authorization Management capabilities having declined CA-5 and PM-4 by name for this outcome, and the Application domain's STIG Risk Tracking having recorded the same arrangement from the other side while holding CA-5 (partial) for the application-layer STIG finding register and its linkage into the plan of action. That existing slice is why the claim here is partial rather than full: this outcome holds the program-level POA&M process, its milestone monitoring, and its closure verification, that outcome holds the application-layer register feeding it, and the two are tracked jointly on the terms it set. CA-5 is cited at the base because it carries no active enhancement in SP 800-53 Rev 5, CA-5(1) having been withdrawn with its content incorporated into PM-4.
  - **PM-4 (partial):** claimed under that same reservation for implementing the process ensuring plans of action are developed and maintained, document the remedial actions needed to respond to risk, and are reported in accordance with established reporting requirements, and for reviewing them for consistency with the organizational risk management strategy and organization-wide priorities for risk response; the strategy and the priorities themselves are the sibling Risk Assessment Methodology, the sibling Risk Appetite and Tolerance Definition, and the domain's Enterprise Risk Prioritization capability, and this outcome reviews against them rather than setting them, which is the second reason the claim stays partial. The automation and currency content CA-5(1) contributed to PM-4 is discharged by the sibling Risk Register and Tracking's integration activity, which is deliberately given no claim of its own so that nothing in the framework reads as a second plan of action. PM-4 has no enhancements in Rev 5.
  - **Declined:** RA-7 is the sibling Risk Acceptance Process's: an item here is the commitment to remediate and an acceptance there is the decision not to, and a finding treated as both carries an entry in each. CA-7 remains the Compliance domain's Continuous Monitoring Plan (ConMon)'s, and the authorization-condition view the Authorization Management capability's ATO Condition/POA&M Closure Tracking maintains is read from this plan rather than kept as a second register, which that outcome records from its side.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a weakness can arise anywhere in the boundary, and the items that age longest are usually the control-system and isolated-enclave ones, where the remediation path is slowest.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, an item being opened against whichever component the weakness was found on.
- **Security Impact:** High on the baseline-compliance clause: CA-5 is drawn into every baseline, the plan of action is the artifact an AO conditions an authorization on, and a program without a working one is one whose assessment findings have no recorded answer.

##### RK-1.8.1 POA&M Item Creation and Tracking

- **Description:** Open an item for each finding the program will remediate, linking it to the source finding and the control it bears on and recording the planned corrective action, the resources required, the milestones, the scheduled completion date, and the accountable owner.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the development and maintenance elements of the outcome's CA-5 (partial) and PM-4 (partial) mappings. The mapping matters in both directions: a SAR weakness with neither an item nor an acceptance is an unanswered control obligation, and an item with no source finding is work the program cannot justify when the plan is reviewed.

  Items arrive from every finding source the framework produces, and the named ones are the Application domain's STIG Risk Tracking register, the sibling capability's Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking, the Compliance domain's Annual Security Review and audit findings, and the Device and Infrastructure domain's Vulnerability and Patch Management, each of which has already recorded that its findings land here rather than in a register of its own.

  Resource estimation is the field programs leave blank and the one CA-5 names explicitly, and an item with no resources named is a schedule commitment nobody has agreed to fund.

##### RK-1.8.2 POA&M Milestone Monitoring and Status Reporting

- **Description:** Track each item against its milestone dates as they come due, escalating a slip before the scheduled completion date rather than reporting it afterwards, and report the plan's status on the cadence the program's reporting requirements set.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the reporting element of the outcome's PM-4 (partial) mapping. Milestones exist so that a slip is visible before the completion date, and a plan monitored only at completion has milestones as decoration: the first useful signal is an interim milestone missed with the end date unchanged, which is almost always an end date that has already moved.

  Report slip rate and aging rather than open counts, on the same reasoning the sibling Risk Register Periodic Review and Reporting records, and surface the figures through the sibling Enterprise Risk Posture Dashboard rather than compiling them separately.

  Items the authorization was conditioned on are read from here by the Authorization Management capability's ATO Condition/POA&M Closure Tracking, so a slip on one of those is escalated on the authorization's terms rather than as an ordinary schedule matter.

##### RK-1.8.3 POA&M Closure Verification and Evidence Collection

- **Description:** Close an item only against evidence that the weakness is actually corrected, retesting or rescanning where the finding originated in a test or a scan, and file that evidence through the program's evidence repository rather than inside the plan itself.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A closure taken on an owner's assertion is the most common route by which a plan of action becomes fiction, and it is undetectable afterwards, which is why verification is a separate activity rather than a step inside the tracking one.

  Retest by the method that produced the finding, since a scan finding closed on the strength of a configuration change that was never rescanned is a finding that will reappear in the next cycle as a new item.

  Where the correction changed an implementation, correct the implementation statement too, through the route the Authorization Management capability's SSP Periodic Review and Revision records, or the plan closes an item while leaving the SSP describing the condition that produced it.

  Closure evidence is filed through the Compliance domain's Compliance Evidence Collection and Retention so that it is retained under the program's rules rather than for as long as the plan happens to be kept.

#### RK-1.9 Emerging Technology Risk Assessment

- **Description:** A technology reaches a program as a decision already made unless somebody was looking at it a year earlier. Watch the technologies plausibly heading for this program's estate, assess what risk each would introduce and which of them the tailored control set could not cover, and do it before an adoption decision forces the question. Enter what the assessment finds into the risk register as owned entries, so that a technology's exposures are visible alongside everything else the program is carrying rather than argued about at the point of purchase.
- **NIST Control Mapping:**
  - **None:** no SP 800-53 Rev 5 control takes the assessment of a technology the program has not adopted as its subject, and rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap, Policy Exception Management, and AI/ML Regulatory Mapping each recorded. Its contribution to the control mapping is indirect and demonstrable: an exposure identified here becomes a register entry treated under outcomes that do carry citations, and the two clearest cases in this framework, the Data domain's Post-Quantum Cryptography Readiness and the Artificial Intelligence domain's entire model estate, are both technologies that arrived this way and are now controlled work.
  - **Declined:** RA-3's subject is the system and the information it processes, stores, or transmits, and its elements are already fully allocated within this framework: the conduct element to three gate-level claimants, the integrate element to the sibling Risk Register and Tracking, and the documentation, review, dissemination, and update elements to the sibling Risk Assessment Report (RAR). A candidate technology sitting outside the authorization boundary is not a system in RA-3's sense, and claiming the control here would put an assessment in the mapping that this outcome performs on nothing the authorization covers. PM-15's subject is contact with groups and associations in the security and privacy communities for education, currency, and information sharing, which is the domain's Threat Intelligence capability's Indicator Sharing and Enrichment and Threat Landscape Monitoring rather than technology scanning, and PM-16's threat awareness program is reserved by name for that same capability, a reservation the Operate pillar's Correlated Threat Detection and Analytics recorded. SA-2 and SA-3 are held by the Application domain's Capability Gap Identification and Planning, whose subject is resourcing and lifecycle placement for a capability the program has already decided to build. SI-5's subject is security alerts, advisories, and directives concerning vulnerabilities, held by the Device and Infrastructure domain's Vulnerability and Patch Management and by the Operate pillar, and a technology trend is not an advisory in that sense, the same distinction AI/ML Regulatory Mapping drew when it declined SI-5 for framework revisions.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a candidate technology is assessed for wherever it would be fielded, and the control-system and isolated cases are the ones where an adoption assumption fails most expensively.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed on the same reasoning, a candidate technology being assessed for whichever part of the estate it would land in.
- **Security Impact:** Low, on the divergence AI/ML Regulatory Mapping recorded for its own rating: what this outcome adds is lead time rather than a change in posture, and every exposure it identifies is treated by an outcome carrying its own rating.

##### RK-1.9.1 Emerging Technology Horizon Scanning

- **Description:** Maintain a watch list of technologies plausibly reaching the program's estate within its planning horizon, drawn from standards bodies, vendor roadmaps, research publications, and the program's own engineering intentions, and refresh it on a set cadence.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Scope the list to what could plausibly reach this program rather than to the technology landscape generally, since a watch list nobody can finish reading is one nobody reads.

  The most reliable input is the program's own engineering roadmap, because most emerging technology arrives because someone inside the program wanted it rather than because it appeared on an industry trend list, and an engineer's prototype is an earlier signal than any external source.

  It is Level 3 because no assessor will withhold an authorization for the absence of a watch list, while a program that has one is the only kind that gets to make a design decision about a technology instead of a procurement decision.

##### RK-1.9.2 Technology Adoption Risk Assessment Process

- **Description:** Assess each watch-list technology that reaches a serious adoption discussion for the exposures it would introduce, the controls the program would need in place before fielding it, and the exposures the existing tailored control set could not cover, scoring the result on the program's risk methodology.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The output that matters is the control gap rather than the score: a technology whose risks are all coverable by controls the program already operates is a procurement decision, and one that is not needs a design answer before a purchase order exists.

  Where the candidate is an AI or ML capability, the assessment is handed to the AI/ML Governance capability's AI/ML Use Case Inventory and AI/ML Vendor/Model Risk Assessment rather than duplicated here, this outcome's role ending at identifying that the question belongs there.

  Assess against the environments the technology would actually be fielded in, and record an environment where it cannot be fielded as a scoped exclusion rather than leaving it as an unexamined case, since a cloud-delivered capability assumed into an isolated enclave is the adoption failure this activity exists to catch early.

##### RK-1.9.3 Emerging Tech Risk Findings Integration into Risk Register

- **Description:** Enter each assessed technology's material exposures into the risk register as owned entries carrying a treatment decision, so that an exposure identified before adoption stays visible after it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This integration is what keeps the outcome from being a reading group, since an assessment whose conclusions live only in the assessment is one the program will repeat from scratch when the technology arrives.

  Entries come in through the sibling Risk Register Structure and Intake Process's named routes rather than through a parallel channel, and they are scored on the same methodology as everything else so that a pre-adoption exposure can be ranked against a live one.

  An entry for a technology the program then declines to adopt is closed with its reasoning rather than deleted, because the reasoning is the most useful part of the record on the day the question returns, which for most technologies it does.

### RK-2 Threat Intelligence

Every risk figure the program produces rests on some picture of who would attack it and how, and a program that has never written that picture down is carrying one anyway, assembled from whatever its engineers last happened to read. This capability makes that picture deliberate: the chartered function that produces it, the standing watch on the actors, campaigns, and tradecraft relevant to this mission and sector, and the two-way exchange with the sharing communities the program belongs to. What is built here is strategic and directive rather than operational, and the Operate pillar's Correlated Threat Detection and Analytics is where its output becomes alert context and indicator feeds rather than judgment.

#### RK-2.1 Threat Intelligence Program

- **Description:** A subscription is not a program, and a program that starts by buying feeds ends with more indicators than analysts and no statement of what any of it was for. Charter the threat intelligence function, stating the intelligence requirements the program actually has, the sources and feeds selected to answer each of them, and the analyst role accountable for turning what arrives into something the program can act on. Assess the function against a stated maturity model on a cadence, so that what began as a source list is periodically re-argued against the requirements it was meant to serve.
- **NIST Control Mapping:**
  - **PM-16 (partial):** claimed here by prior reservation, the Operate pillar's Correlated Threat Detection and Analytics having declined the control and named this capability as the strategic threat awareness program complementing its own operational enrichment and indicator activities. The control is a single sentence carrying two components, implementing a threat awareness program and the cross-organization information-sharing capability that program is required to include, and the split follows that sentence: the program itself, its intelligence requirements, its selected sources, its analyst function, and its maturity review are held here, and the sharing capability is the sibling Indicator Sharing and Enrichment's. Both claims are partial and tracked together, since a program with no sharing capability fails the control's own definition while a sharing arrangement with no program behind it is a subscription.
  - **Declined:** PM-16(1) is the sibling Indicator Sharing and Enrichment's, its subject being the automated mechanisms the sharing runs on. PM-15 is deliberately not claimed here even though the charter names which communities the program will join: the control's operative action is establishing and institutionalizing the contact itself, which is performed by the sibling Indicator Sharing and Enrichment and the sibling Threat Landscape Monitoring, and the sibling capability's Emerging Technology Risk Assessment named those two rather than this outcome when it declined the control. SI-5 is not reopened, its two slices being the Operate pillar's Correlated Threat Detection and Analytics for threat-actor, campaign, and indicator intelligence and the Device and Infrastructure domain's Vulnerability and Patch Management for vulnerability advisories and security directives; what is chartered here decides which sources those receipts come from rather than performing a receipt. RA-10 is likewise untouched, hunting being the Operate pillar's Enterprise Threat Hunting Program and the endpoint-scoped claim beside it, and this outcome supplying the intelligence a hypothesis is written from rather than executing one.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because intelligence requirements are written against the whole estate, and the requirements hardest to answer commercially are the control-system and isolated-enclave ones, where the relevant actor set is narrow and the open reporting covering it is thin.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the requirements the charter states are written against the whole estate rather than against whichever part of it the selected feeds happen to cover well.
- **Security Impact:** Moderate. The PM family is not baseline-allocated in SP 800-53 Rev 5, and what this outcome produces is direction for work performed elsewhere rather than a mechanism that prevents, detects, or contains anything itself.

##### RK-2.1.1 Threat Intelligence Program Charter and Source/Feed Strategy

- **Description:** Charter the threat intelligence function, stating the intelligence requirements the program needs answered, the commercial, government, open-source, and community feeds selected to answer each one, and the review point at which a source answering none of them is dropped.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the program-implementation half of the outcome's PM-16 (partial) mapping. Write the requirements before the source list, because the reverse order produces a feed inventory the program then invents questions for, and the requirements worth writing are the ones whose answer would change a decision: which actors would target this mission, what they have been observed doing to systems built like this one, and which of the program's controls that tradecraft is known to defeat.

  Cost carries a recurring component because commercial intelligence is a subscription, and renewal is the cheapest moment to remove a feed nothing has ever been decided from.

  The sources settled here are what the sibling Threat Landscape Monitoring's RA-3(3) claim means by organization-defined means, so a change to the list changes how that determination is made rather than being a procurement detail.

##### RK-2.1.2 Threat Intelligence Analyst Function/Roles Definition

- **Description:** Define the analyst function by position rather than by name, stating who is accountable for producing the program's threat assessments, the skills and access the role requires, and whether the function is staffed internally, drawn from a parent organization, or bought as a service.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The honest shape of this function in a program of this size is usually a fraction of one position rather than a dedicated team, and stating that plainly is more useful than chartering a staff that will not exist.

  What cannot be diffuse is the accountability, since intelligence that is everybody's secondary interest gets produced when nothing else is urgent, which is never.

  Where the function is bought as a service or drawn from a parent organization, the program still owns the requirements and the tasking, because a provider answering generic questions returns generic answers.

  Instruction for the role runs through the Security Awareness and Training Program's role-based curriculum rather than as a parallel training effort, the arrangement the sibling capability's Methodology Application Guidance and Training records for its own scoring roles.

##### RK-2.1.3 Program Maturity Assessment and Periodic Review

- **Description:** Assess the threat intelligence function against a stated maturity model on the program's cadence, scoring requirements coverage, source utility, analyst throughput, and whether anything the function produced changed a decision, and record the shortfalls as improvement items.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the review dimension of the outcome's PM-16 (partial) mapping, the control naming a program rather than a one-time establishment. The last measure is the one that separates a working function from a subscription: a year of intelligence production that changed no detection, no remediation order, and no risk score is a year of reading, and it should be recorded as such rather than reported as volume.

  Shortfalls representing exposure the program is actually carrying go to the sibling capability's Risk Register and Tracking through its named intake routes, and the rest stay as local improvement items.

  It is Level 3 because no assessor withholds an authorization for the absence of a maturity score, while the alternative is that the function's value is argued from feed count.

#### RK-2.2 Threat Landscape Monitoring

- **Description:** The threat picture a program wrote at fielding describes an adversary that has since changed its tooling twice. Keep a standing watch on the actors and campaigns that plausibly target this mission and this sector, on the tactics, techniques, and procedures those actors are currently observed using, and on what each means for the controls this program has actually built rather than for the industry at large. Report the result to leadership and the risk function in terms of what should change, so that the output is a decision input rather than a summary of the news.
- **NIST Control Mapping:**
  - **RA-3(3) (full):** the framework's first citation of the enhancement, whose requirement is to determine the current cyber threat environment on an ongoing basis using organization-defined means: the three activities below are that determination, and the means are the sources the sibling Threat Intelligence Program's charter selects, so no part of the enhancement is left sitting with another outcome. It was left available deliberately rather than by oversight, the sibling Risk Register and Tracking and Risk Assessment Report (RAR) having each recorded that RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than the integration and reporting work they claim; dynamic threat awareness is this outcome.
  - **PM-15 (partial):** claimed for the purpose the control's second element names, maintaining currency with recommended security practices, techniques, and technologies through institutionalized contact with groups and associations, which is what the emerging tradecraft watch performs; it is disjoint by element from the sibling Indicator Sharing and Enrichment's claim on the information-sharing purpose, and the two are tracked together. The control's education purpose is served by the Security Awareness and Training Program, which holds AT-2 and AT-3 and opens no PM-15 claim of its own, so a program should read the two partial claims as the control's operative action met in two places. PM-15 has no enhancements in Rev 5.
  - **Declined:** the RA-3 base is not reopened: its conduct element is held by the AI/ML Governance capability's AI/ML Use Case Inventory (risk tiering) and the Application and Artificial Intelligence domains' two Deployment Risk Threshold Evaluation outcomes, its integrate element by Risk Register and Tracking, and its documentation, review, dissemination, and update elements by Risk Assessment Report (RAR), and determining the threat environment is an input those assessments consume rather than an assessment of a system. RA-3(2) is left unclaimed rather than stretched over this outcome, its subject being the use of all-source intelligence in the analysis of risk, which is performed in the Risk Assessment Report (RAR); a program with genuine all-source access should open the claim there rather than here. RA-3(4) is likewise unclaimed, no predictive analytics capability being defined anywhere in this framework, and per the Control Mapping Methodology's gap identification step it is resolved here as a deliberate out-of-FSSDF-scope decision rather than an open gap: predictive threat analytics, using historical or aggregated threat data to forecast likely future adversary behavior or emerging risk trends, is a maturity level beyond what a typical JSIG program's PMO ISSE builds and operates as part of an architecture design, requiring a mature, resourced threat-intelligence analytic capability, often with dedicated data science or analytics staff, that goes beyond what this capability is scoped to define. SI-5 is not reopened, the framework holding it as two slices, the Operate pillar's Correlated Threat Detection and Analytics for threat-actor, campaign, and indicator intelligence disseminated into detection content and the Device and Infrastructure domain's Vulnerability and Patch Management for externally issued vulnerability advisories and directives; what this outcome issues is a periodic strategic assessment rather than an alert carrying a compliance clock. SI-5(1) stays unclaimed on the grounds both of those outcomes recorded, one that its intake is analyst-performed and the other that what it broadcasts is machine-readable detection content, and a leadership report is neither.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because tradecraft is watched against the whole estate, and the environments most often dropped from a threat picture are the control-system estate, whose relevant actor set is the narrowest and the most consequential, and the isolated enclave, where the assumption that isolation removes the actor is exactly the assumption worth testing.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because a technique is mapped against whatever the program actually built, and a watch scoped to a subset of the estate reports coverage it has not tested.
- **Security Impact:** Moderate. RA-3(3) is not drawn into the Low, Moderate, or High baselines and PM-15 sits in a family that is not baseline-allocated, and what this outcome produces is the input other outcomes score, detect, and remediate against.

##### RK-2.2.1 Strategic Threat Actor/Campaign Tracking

- **Description:** Maintain the tracked set of threat actors and campaigns credibly relevant to this mission, sector, and technology estate, recording for each what it targets, how it gains and keeps access, and what the program would expect to observe if it were present.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's RA-3(3) (full) mapping. Relevance is the whole discipline: a tracked set containing every named actor in the public reporting is a reading list, and the useful version is short enough that an analyst can state what each entry would mean for this program specifically.

  The last field is what makes an entry actionable, since an actor profile that does not end in observable expectations produces nothing the Operate pillar's Enterprise Threat Hunting Program can write a hypothesis from.

  Attribution is not the product and is not worth arguing here, because the tradecraft and the targeting are usable whether or not the name attached to them turns out to be right.

##### RK-2.2.2 Emerging TTP (tactics, techniques, procedures) Monitoring

- **Description:** Watch for tradecraft newly observed in the wild, map each technique against the controls and detections the program has actually built, and record the ones that would currently succeed as findings rather than as reading.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's RA-3(3) (full) mapping together with its PM-15 (partial) claim, the currency the control's second element requires being maintained through the community contact the sibling Indicator Sharing and Enrichment establishes.

  Mapping to a common technique taxonomy is what makes the watch cumulative rather than episodic, since it lets this month's technique be compared against coverage the program has already claimed instead of being assessed on its own.

  A technique that would currently succeed is a finding and enters the sibling capability's Risk Register and Tracking through that outcome's named intake routes, rather than being carried in an intelligence report where no owner will ever see it.

  Novelty is the trap worth naming: most successful intrusions use tradecraft documented for years, so a watch tuned only to what is new will miss what is working.

##### RK-2.2.3 Threat Landscape Reporting to Leadership/Risk Function

- **Description:** Issue a periodic threat landscape assessment to the steering committee, the ISSM, and the risk function, stating what changed since the last one, which of the program's controls the change bears on, and what it recommends be done differently.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** Write the report against decisions rather than against events, since a chronology of other organizations' incidents is read once, while a statement that the program's likeliest intrusion path is now a technique it has no detection for is acted on.

  The recipients are the ones whose work consumes it: the threat context the sibling capability's Risk Assessment Report (RAR) requires comes from here rather than from generic threat language, and the Enterprise Remediation Ranking Model reads it when a technique's prevalence changes what should be fixed first.

  Where reporting to the steering committee produces a decision, it is tracked through the Governance domain's Governance Decision/Action Item Tracking rather than restated in the next report.

#### RK-2.3 Indicator Sharing and Enrichment

- **Description:** An indicator the program holds and never shares buys one detection, and an indicator the program accepts without vetting buys a false positive at scale. Join the sharing organizations and information sharing and analysis centers the mission's sector and the program's sponsor support, contribute back what the program's own detections and incidents produce under agreed handling rules, and vet what arrives for provenance, confidence, and relevance before any of it becomes detection content. Hand the surviving set to the Operate pillar in machine-readable form so that curation ends in a feed rather than in a report.
- **NIST Control Mapping:**
  - **PM-16 (partial):** claimed for the clause the control writes into its own definition of a threat awareness program, the cross-organization information-sharing capability, and it is the second half of a two-way split with the sibling Threat Intelligence Program, which holds the program itself; both are partial and tracked together on the reservation the Operate pillar's Correlated Threat Detection and Analytics recorded by name for this capability.
  - **PM-16(1) (full):** the framework's first citation of the enhancement, whose requirement is to employ automated mechanisms to maximize the effectiveness of sharing threat intelligence information: the structured-format exchange with the sharing community and the machine-readable hand-off below are those mechanisms, and no other outcome in the framework shares intelligence outside the program.
  - **PM-15 (partial):** claimed for the purpose the control's third element names, sharing current security information including threats, vulnerabilities, and incidents through institutionalized contact with selected groups and associations, which the participation activity establishes; it is disjoint by element from the sibling Threat Landscape Monitoring's claim on the currency purpose, the two are tracked together, and the education purpose is served by the Security Awareness and Training Program, which holds AT-2 and AT-3 and opens no PM-15 claim. The sibling capability's Emerging Technology Risk Assessment declined PM-15 and named this outcome and Threat Landscape Monitoring together as its home, and that is the split honored here. PM-15 has no enhancements in Rev 5, and PM-16's only enhancement is claimed above.
  - **Declined:** the boundary against the Operate pillar is the one that pillar already drew from its side: internal distribution of indicators to the program's detection platforms belongs to Indicator of Compromise (IOC) Feed Management under SI-4(24) and SI-5, and the alert-time attachment of context belongs to Threat Intelligence Enrichment under SI-5, neither of which is reopened here, what this outcome delivers being the vetted supply those mechanisms distribute.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed, with the isolated case carrying a real difference rather than an exclusion: in an air-gapped enclave both directions of exchange run through the approved transfer path under the Program Security Officer's release process, so the sharing is periodic and reviewed rather than continuous, and the hand-off activity's automation ends at the boundary.
- **Affected Components:**
  - **Self-Hosted Third-Party Application (COTS):** the structured-format exchange the participation activity stands up and the vetted set is curated on. The field is narrowed to the platforms the exchange itself runs on rather than to the surfaces an indicator can describe: the model-serving path and the control-system segment remain underrepresented in general-purpose feeds and are therefore the classes the program is most likely to have to contribute rather than consume, but an indicator describing a surface is not a control acting on one, and those classes are cited by the outcomes that detect and respond on them rather than here, the position the Operate pillar's Automated Incident Creation and Enrichment took for its own incident record.
  - **Security Information and Event Management (SIEM) Platform:** the detection platform the hand-off activity delivers the vetted set into.
  - **Cross-Domain/Boundary Transfer:** the approved transfer path both directions run through in an air-gapped enclave, a sub-value resting on the isolated case alone.
- **Security Impact:** Moderate. The sharing improves the quality and reach of detections that are built, tuned, and enforced by outcomes carrying their own ratings, and a program without it detects on its own observations alone rather than failing to detect at all.

##### RK-2.3.1 Inter-Org/ISAC Indicator Sharing Participation

- **Description:** Join the sharing organizations, information sharing and analysis centers, and government sharing programs relevant to the mission and sector, execute the membership and handling agreements each requires, and stand up the structured-format exchange over which the program will both receive and contribute indicators.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-15 (partial) mapping and part of its PM-16 (partial) and PM-16(1) (full) mappings. Contribution is the half programs skip, and a member that only consumes is one whose requests the sharing community eventually stops prioritizing; it is also the only route by which the program's own incidents produce value beyond the incident.

  Handling rules bind before content does: traffic-light and equivalent markings, sponsor-imposed release conditions, and in a classified or special-access context a release determination made with the Program Security Officer, all settled before an indicator is queued rather than at the moment of sharing.

  The structured-format exchange stood up here is typically STIX for the indicator and observable data model and TAXII for its transport (or equivalent), the de facto open standard for inter-organization indicator exchange.

  It is not tagged Automate despite the exchange being machine to machine, the substance of the activity being the membership, the agreements, and the release discipline rather than the transport.

##### RK-2.3.2 Strategic Indicator Curation and Quality Vetting

- **Description:** Vet each candidate indicator for provenance, confidence, age, and relevance to the program's own estate before admitting it, and reject or down-confidence the ones whose only claim is that they appeared on a list.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's PM-16 (partial) mapping and is the reason the heading annotates this capability as strategic curation rather than feed operation. Vet on provenance and relevance rather than on volume: an indicator that has passed through four aggregators has no traceable source and cannot be down-weighted intelligently once it starts producing false positives, and an indicator describing infrastructure the program does not run is noise however well sourced it is.

  Confidence and expiry are assigned here and enforced downstream, the aging and deduplication mechanics belonging to the Operate pillar's Indicator of Compromise (IOC) Feed Management under the policy recorded in the CMP.

  It is not tagged Automate: what happens here is analyst judgment about which sources deserve the program's trust, the category the framework excludes alongside penetration testing and red teaming.

##### RK-2.3.3 Indicator Hand-Off to Operate Pillar's IOC Feed Management

- **Description:** Deliver the vetted indicator set to the Operate pillar's Indicator of Compromise (IOC) Feed Management in the structured, machine-readable form its ingestion path consumes, carrying each indicator's source, confidence, and expiry rather than the value alone.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's PM-16(1) (full) mapping and is the activity the Operate pillar's Correlated Threat Detection and Analytics named by heading when it declined PM-16 and pointed at this capability. It is tagged Automate as the tool-driven delivery that replaces a manual per-indicator load, on the same reading the receiving activity applies to its own ingestion and distribution pipeline.

  Ship the metadata with the indicator rather than the value alone, since an indicator arriving without a source, a confidence, or an expiry cannot be aged or retired by the receiving mechanism and will therefore be carried forever.

  The structured, machine-readable form is typically STIX bundles delivered over TAXII (or equivalent), consistent with the sibling Inter-Org/ISAC Indicator Sharing Participation's exchange format so that no translation step sits between vetting and ingestion.

  In an air-gapped enclave the delivery runs on the enclave's approved transfer rotation rather than continuously, which is the exception the outcome's Deployment Type records and the reason its Affected Components cites Cross-Domain/Boundary Transfer, a sub-value no other environment's delivery path reaches.

### RK-3 Enterprise Risk Prioritization

Prioritization is where the program's risk work either becomes a schedule or stays an argument. This capability supplies the two determinations that decide the order work is actually done in: the ranking model that sequences remediation across teams competing for the same engineers and the same maintenance windows, and the business impact analysis that establishes what the mission loses when a given process stops. Both are read from elsewhere by name, the ranking by the plan of action and milestones and the impact figures by the Operate pillar's recovery objectives and incident prioritization, so what is settled here is consulted far more often than it is revised.

#### RK-3.1 Risk-Based Remediation Prioritization

- **Description:** Every team in the program can produce a list of what it should fix first, and the lists will not agree, because each was ranked against its author's idea of what matters. Build the model that orders remediation work across the whole program from the score the risk methodology assigns, the tolerance band the finding falls in, the mission criticality the business impact analysis established, and the effort the fix requires, and run the cross-team workflow that applies it when two teams' work competes for one window. Recalibrate the model when the order it produces stops matching what the program actually does, since a ranking routinely overridden has already been replaced by an unwritten one.
- **NIST Control Mapping:**
  - **PM-4 (partial):** claimed by prior reservation, and the reservation was written unusually precisely: the sibling capability's Plan of Action and Milestones (POA&M) holds PM-4 for the process, maintenance, and reporting elements and for reviewing plans of action for consistency with the organizational risk management strategy and organization-wide priorities for risk response, and records that the strategy and the priorities themselves belong to the sibling Risk Assessment Methodology, the sibling Risk Appetite and Tolerance Definition, and this capability, which that outcome reviews against rather than sets. The slice taken here is those organization-wide priorities for risk response: the ranking model, the workflow that applies it across teams, and its recalibration are what make the consistency review answerable against something written down rather than against an assumption. Both claims are partial and tracked together, and PM-4 has no enhancements in SP 800-53 Rev 5.
  - **Declined:** RA-7 is left alone on the distinction the sibling Risk Appetite and Tolerance Definition drew when it declined the same control, that RA-7 requires a finding to be responded to in accordance with organizational risk tolerance and is already held as eight disjoint slices by the outcomes that dispose of specific findings, among them the Device and Infrastructure domain's Vulnerability and Patch Management, whose slice is prioritization within the vulnerability population, and the sibling Risk Acceptance Process; deciding the order in which work is done is not the disposition of any finding, and claiming RA-7 here would put a response in the mapping this outcome never performs. PM-28 is not reopened either, its priorities and trade-offs element being held by Risk Appetite and Tolerance Definition as part of the program's risk framing, and the boundary is worth stating: framing decides which kinds of risk the program will carry and at what threshold, while this outcome decides the sequence in which the work reducing them is actually scheduled. PM-9's two components are the sibling Risk Assessment Methodology's and Risk Appetite and Tolerance Definition's and are likewise untouched. RA-5 is not extended here, the Device and Infrastructure domain's Vulnerability and Patch Management holding the slice for ranking discovered vulnerabilities in accordance with an organizational assessment of risk, which this model consumes as one population among several rather than replaces. CA-5 remains the sibling Plan of Action and Milestones (POA&M)'s, a re-ranking changing the order of items in that plan rather than constituting a second one.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** remediation competes for the same engineers and the same maintenance windows across the whole estate, so a ranking scoped to one hosting model orders only part of the queue the program actually works.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the environments a ranking most often mistreats, where a routine fix costs an outage window the enterprise estate never has to buy and the model has to price that cost rather than ignore it.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the findings raised against each compete for one pool of engineers and one set of maintenance windows, and a class left out of the model is a class sequenced by whoever raised its findings.
- **Security Impact:** Moderate, because PM-4 is not baseline-allocated in Rev 5 and the outcome changes the order in which exposures are closed rather than whether they are closed, though a program without it closes the cheap ones first by default.

##### RK-3.1.1 Enterprise Remediation Ranking Model

- **Description:** Define the ranking function that orders remediation work across the program, combining the finding's score on the risk methodology, the tolerance band it falls in, the mission criticality the business impact analysis assigned the affected process, and the effort the fix requires, and state how ties are broken.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-4 (partial) mapping, the organization-wide priorities for risk response being exactly what a ranking function makes writable. Its inputs are named rather than invented: scores arrive in the units the sibling capability's Risk Assessment Methodology defines, bands from its Risk Appetite and Tolerance Definition, and mission criticality from the sibling Business Impact Analysis (BIA), which is why that outcome is a dependency rather than a convenience.

  Including effort is what keeps the model honest and is what most programs omit, since a ranking that ignores cost produces an order whose top item is never started and a queue that is quietly worked from the bottom.

  State the tie-break, because ties are the common case once scores are banded, and an unbroken tie is resolved by whoever is asked.

##### RK-3.1.2 Cross-Team Remediation Prioritization Workflow

- **Description:** Run the recurring forum in which the ranked backlog is worked across teams, allocating the program's remediation capacity against the model's order and recording every deviation from it with the reason and the authority that approved it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The recorded deviation is the whole mechanism, since a model applied without exception is one nobody consulted and a model overridden without record is one that has already been replaced.

  Work the order against real capacity rather than an ideal one, because a plan assuming every team can start its top item simultaneously produces a schedule the program misses at the first competing maintenance window.

  Items resequenced here are the same records the sibling capability's Plan of Action and Milestones (POA&M) carries, so a change moves milestone dates there rather than creating a second schedule beside it, which is the position every remediation tracker in this pillar has been held to.

  A finding that cannot be sequenced at all goes to the sibling Risk Acceptance Process for an authority-tiered decision rather than sitting permanently below the line.

##### RK-3.1.3 Prioritization Periodic Recalibration

- **Description:** Recalibrate the ranking model on a set cadence against what the program actually worked, adjusting the weights when the deviation record shows the model and the practice disagreeing consistently in the same direction.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** The deviation log is the input, and a consistent one-directional override is a weight that is wrong rather than a workflow that is undisciplined, which is the distinction worth drawing before anyone is asked to comply harder.

  Recalibrate whenever the model's inputs move, since a change to the sibling capability's Risk Assessment Methodology scales or its Risk Appetite and Tolerance Definition bands changes what the model's numbers mean without changing the model.

  Re-rank the existing backlog after a change rather than applying new weights only to new findings, or the queue holds two vintages of priority that cannot be compared against each other, which is the defect Methodology Periodic Review and Update records for its own scales.

#### RK-3.2 Business Impact Analysis (BIA)

- **Description:** Availability arguments made during an outage are won by whoever is loudest, and the figures they produce are the ones the program is held to afterwards. Conduct the enterprise business impact analysis: define the methodology and the criticality tiers, then work each system and mission-critical process through it to establish what the mission loses per unit of downtime and per unit of redone work, and which dependencies that loss propagates through. Re-run it when the mission or the systems supporting it change, since impact figures the recovery objectives and the response priorities were derived from otherwise describe a program that no longer exists.
- **NIST Control Mapping:**
  - **PM-11 (partial):** claimed for the control's first element, defining the organizational mission and business processes with consideration for information security and privacy protection needs, which is what a business impact analysis performs when it enumerates the mission-essential processes, the systems and dependencies supporting each, and the consequence of their loss. The claim is disjoint by element from the two the framework already holds and is the last of the control's elements to be allocated: the AI/ML Governance capability's AI/ML Use Case Inventory (risk tiering) holds the second element, the determination of the information protection needs arising from a defined process, and the AI/ML Governance Review Board holds the third, the review and revision of a process until an achievable set of protection needs is obtained. All three are partial and tracked together, and PM-11 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum specificity available.
  - **Declined:** RA-9 is not claimed despite criticality analysis being nominally its subject, because the control's subject is system components and functions rather than mission processes and because its remaining room has already been taken: the Response domain's Asset Criticality and Business Impact Assessment holds the general criticality analysis across the program's systems, services, and data and states that one shared asset register should serve both the response and the availability determinations, and the Artificial Intelligence domain's Robustness Requirements Definition and Robustness Threshold Validation Against Acceptance Criteria hold the writing and verifying halves of the model-scoped slice, so what this outcome adds is the mission-consequence determination those ratings are anchored to rather than a further rating of the same assets. CP-2(8) is not claimed either: the Recovery domain's Contingency Plan (CP) holds it full and states in terms that the identification it records is read from that shared register and from this outcome, not a fourth rating of the same assets on a fourth scale, closing what it calls the framework's longest-running deferral, and reopening it here would undo that. CP-2(3) belongs to the Recovery domain's Recovery Objective Definition (RTO/RPO), which derives the recovery time objective from what is determined here, and setting an objective is not measuring the impact it answers. RA-2 is the Authorization Management capability's Security Categorization, whose impact-level determination against the program's information types bounds this analysis rather than being produced by it.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** a mission process runs across whatever supports it, so the analysis follows the process through every hosting model beneath it rather than stopping at an environment boundary.
  - **Cyber-Physical System (OT/ICS):** one of the two populations whose impact is most often left unstated, control-system processes having a tolerable downtime that is a safety question rather than a service-level one.
  - **Air-Gapped/Isolated:** the other, the isolated enclave continuing its mission without most of the enterprise dependencies the analysis normally traces, which is precisely why its figures cannot be inherited from the enterprise estate.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because a mission process runs across whatever supports it, and the dependency chain this analysis traces is the reason a component class omitted here surfaces later as the unrated thing an essential function could not run without.
- **Security Impact:** Moderate, because PM-11 is not baseline-allocated in Rev 5 and this outcome supplies the mission-consequence input that the recovery objectives, the incident prioritization, and the sibling ranking model each act on under their own ratings rather than enforcing anything itself.

##### RK-3.2.1 BIA Methodology Definition and Criticality Tiering

- **Description:** Define how business impact will be measured, fixing the consequence categories the analysis scores against, the time horizons over which loss is assessed, and the criticality tiers a scored process lands in, and record the tiers against the same asset register the recovery and response determinations already read.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's PM-11 (partial) mapping. Score against mission consequence rather than cost alone, because a scale denominated in dollars will rate a mission-essential process that generates no revenue below a business system that does.

  Time horizons are what turn a criticality label into a recovery objective, so ask what is lost after an hour, a day, and a week rather than what is lost in general, since the Recovery domain's RTO/RPO Determination per System/Data Criticality Tier reads those horizons directly.

  Keep the tiers aligned to the ones the Response domain's Business Impact Classifications already assigns, the framework's stated position across three outcomes being that one shared register serves both determinations rather than two scales that disagree.

##### RK-3.2.2 BIA Execution per System/Mission-Critical Process

- **Description:** Work each system and mission-critical process through the methodology with its mission owner, recording the essential functions it supports, the impact of its loss over each defined horizon, the upstream dependencies it cannot run without, and the criticality tier that results.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the substance of the outcome's PM-11 (partial) mapping, the control's first element being met by the definition of the mission and business processes themselves together with the protection considerations recorded against each.

  Dependencies are where the analysis earns its cost: a process rated tolerable for a day is rated wrongly if the identity platform, the network, or the data pipeline it silently depends on is rated for three, and the derivative dependencies are the ones every owner omits. Interview the mission owner rather than the system owner, since the question is what the mission cannot do and not what the system does.

  Effort is High because the work is elicitation across the whole program rather than analysis of a document, and it is the activity most often reduced to a survey, which returns the answers the owners already believed.

##### RK-3.2.3 BIA Periodic Review and Update

- **Description:** Re-run the analysis for an affected process whenever the mission it supports, the systems supporting it, or its dependencies change materially, and review the whole population on the program's cadence so that no criticality tier is older than the estate it describes.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the update dimension of the outcome's PM-11 (partial) mapping. The change most likely to invalidate an impact figure produces nothing a configuration process would notice, a mission taking on a new function or retiring an old one, so the trigger is written against the mission rather than against the system.

  Where a tier moves, the outcomes derived from it are re-run instead of waiting for their own cycles: the Recovery domain's Recovery Objective Definition (RTO/RPO) and Contingency Plan (CP) both read this determination, and the Response domain's Asset Criticality and Business Impact Assessment coordinates its annual review against it.

  A process the review finds nobody claims as mission-essential is worth recording as such, since the assets supporting it then become candidates for a lower tier rather than permanent residents of the one they were first assigned.

## CO Compliance

Compliance continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to demonstrate that requirements are met on an ongoing basis. It produces the evidentiary record that shows the design decisions made across Protect, Operate, and the rest of Manage are implemented and operating as intended. The domain covers four areas of scope. Regulatory and framework compliance maps external obligations such as CNSSI 1253, DFARS, and CMMC to controls and runs automated technical control monitoring alongside evidence collection and retention. The continuous monitoring program maintains the ConMon plan, the formal control assessment cadence, and the annual security review that feed authorization posture. Audit management coordinates internal and external audits and tracks their findings to closure, and privacy compliance adds program-level privacy management and privacy impact assessments that complement the artificial intelligence domain's technical privacy controls. These capabilities keep the program's compliance state current between formal assessments rather than reconstructing it only when an audit arrives.

### CO-1 Regulatory and Framework Compliance

Regulatory and Framework Compliance answers the questions an external party asks, which are almost never phrased in the vocabulary of the tailored control baseline. It establishes which statutes, acquisition rules, and frameworks actually bind the program and what each one demands, keeps a running technical picture of whether the baselines underneath those demands are still holding across the estate, and retains the artifacts that let any of it be shown rather than asserted. The capability builds no protection of its own: what it adds is the ability to answer for protections built elsewhere, on someone else's schedule and in someone else's terms.

#### CO-1.1 Regulatory Compliance Mapping

- **Description:** An assessor asks whether a control works and a contracting officer asks whether a clause is met, and the two questions are answered out of different documents. Determine which statutes, acquisition regulations, and frameworks bind the program and on what authority each one does, break each into discrete requirements, and map every requirement to the outcomes that satisfy it, recording what nothing satisfies as an owned gap. Keep the register current as instruments are revised, since the obligations most likely to change reach the program through a contract modification rather than through anything it goes looking for.
- **NIST Control Mapping:** None
  - **Declined:** No SP 800-53 Rev 5 control takes conformance to an obligation outside the catalog as its subject, which is the reasoning the AI/ML Governance capability's AI/ML Regulatory Mapping recorded when it declined every control it examined, and that reasoning is about the catalog's own scope rather than about AI, so it applies with equal force to this outcome's general obligation set. The catalog reaches external obligation only through the clause each policy-and-procedures control carries requiring policy to be consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines, and that clause is held at the policy tier by the Governance domain's Security Policy Framework across the families it enumerates; a crosswalk from CNSSI 1253, a DFARS clause, or a CMMC practice to the outcomes that answer it is a different artifact from the policy that clause governs. PM-1 is not reopened, its clauses already split three ways across Security Policy Framework, Security Roles and Responsibilities, and Policy and Awareness's Policy Lifecycle Management. CA-1 is not claimed either: Security Policy Framework holds that family's policy tier and records its assessment-procedure residual as awaiting the sibling Continuous Monitoring Program capability's Continuous Monitoring Plan (ConMon) and Control Assessment Scheduling, and this outcome writes no assessment procedure. CA-2 and its three enhancements are not claimed anywhere in this capability and are reserved for Control Assessment Scheduling and Annual Security Review by the element split the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) record between them; a requirement crosswalk is not an assessment result, which is the distinction Zero Trust Maturity Assessment and Roadmap drew when it declined the same control for a maturity rating and the one AI/ML Regulatory Mapping drew after it. SI-5 is not stretched to cover the monitoring activity below, its subject being security alerts, advisories, and directives concerning vulnerabilities, held by the Device and Infrastructure domain's Vulnerability and Patch Management and the Operate pillar's Correlated Threat Detection and Analytics, and a revised acquisition rule is not a security advisory in that sense. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, and the framework's own gap identification step, described in the Control Mapping Methodology, is the method it applies in the opposite direction, starting from an external requirement and asking which outcome covers it.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** an obligation attaches to the program rather than to a surface, and the control-system enclave and the isolated enclave are both inside the boundary a CNSSI 1253 or CMMC question is asked about.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, AI/ML System, OT/ICS Device:** every class is listed for the reason the deployment types are, an instrument binding the program as a whole rather than any one surface, so a register scoped to part of the estate answers the question only for that part.
- **Security Impact:** Moderate, above the Low that AI/ML Regulatory Mapping rated itself: the substantive protections these requirements call for are implemented by outcomes elsewhere that carry their own ratings, which is that outcome's reasoning and holds here too, but an unmet obligation in this population carries a consequence its AI-specific sibling does not yet carry, a contract clause the program cannot demonstrate compliance with being enforceable against the program directly.

##### CO-1.1.1 Regulatory/Framework Requirement Inventory

- **Description:** Identify every statutory, contractual, and framework obligation the program is bound by, recording for each one the instrument, the authority or contract clause that binds the program to it, and the part of the program it reaches.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The basis matters as much as the instrument, since a framework the program has voluntarily aligned with and a clause flowed down through its prime contract call for different responses to the same unmet requirement, which is the distinction AI/ML Regulatory Mapping's Regulatory/Framework Requirement Mapping and Gap Analysis records for its own population.

  The instruments most often missed arrive by flow-down rather than by statute, so the contract file and the subcontract terms the Third-Party and Supply Chain Governance capability's Contract Security Requirements maintains are read alongside the published sources. Sector-specific obligations attach to what a program holds rather than to what it is: controlled unclassified information, export-controlled technical data, and personal information each pick up a distinct set, and recording which holding triggers which instrument is what lets the inventory be re-derived when the holdings change rather than rebuilt.

##### CO-1.1.2 Requirement-to-Control Mapping and Gap Analysis

- **Description:** Decompose each inventoried instrument into discrete testable requirements, map every requirement to the outcomes and control implementations that satisfy it, and record each requirement nothing satisfies as a gap with a named owner and a route to closure.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Decompose to the requirement rather than to a framework's top-level domain or practice family, since a crosswalk drawn at that altitude is unfalsifiable and will be read as coverage by everyone who did not draw it. Map to the outcome and to the control identifier the Authorization Management capability's Security Controls Traceability Matrix (SCTM) already carries rather than restating implementations here, which keeps one account of what is built and makes this register a view over it instead of a second description of it.

  The combined register absorbs the AI-specific rows AI/ML Regulatory Mapping's Control-to-Requirement Traceability Maintenance feeds into it, an arrangement that outcome states from its side; carry the source instrument on every row so the two populations stay separable inside one register.

  A gap routes to the outcome that would close it rather than being carried as a compliance item nobody can build, and a gap with no owning outcome at all belongs on the Risk domain's Plan of Action and Milestones (POA&M) alongside the rest of the program's committed work.

##### CO-1.1.3 Regulatory Landscape Monitoring and Update Process

- **Description:** Assign a named position responsibility for watching the statutory, acquisition, and framework landscape the program is bound by, and re-run the inventory and gap analysis whenever an instrument is revised, a new clause is flowed down, or the program takes on a holding or mission that brings it into scope of requirements that did not previously apply.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** An identically named activity sits under the AI/ML Governance capability's AI/ML Regulatory Mapping for the AI-specific instruments and states this relationship from its own side: run the two as one watch with two subject lists rather than as independent functions, since the person who notices a new acquisition rule is usually the person who notices a new AI directive.

  The trigger that produces the most missed obligations is contractual rather than published, a modification adding a clause the program was not previously subject to, so the watch covers the contract file and not only the register and the standards bodies. Where a revision changes what an existing requirement demands rather than adding a new one, the re-run is a diff against the current register rather than a fresh decomposition, which is what keeps a quarterly cadence affordable.

#### CO-1.2 Automated Technical Control Compliance Monitoring

- **Description:** Every technical baseline in the program is already evaluated by something, and no one place says whether the estate as a whole is holding. Schedule the STIG and benchmark evaluations across the endpoint, compute, storage, platform-service, application, and control-system surfaces, pull their machine-readable results into a single compliance status view, and alert when a surface moves away from the posture it last reported. Carry each non-compliant finding through to a recorded disposition without opening a second plan of action beside the program's own.
- **NIST Control Mapping:**
  - **CA-7(6) (partial):** claimed for ensuring the accuracy, currency, and availability of the program's technical control monitoring results through automated mechanisms, which is the whole of what this outcome contributes: it performs no evaluation of its own and adds the scheduling, consolidation, and staleness signal no individual scanner produces. The claim is a second slice, disjoint by population from the Application domain's Compliance Evidence Collection Automation, which holds the enhancement for the evidence artifacts that domain's own capabilities emit, and the two are tracked jointly.
  - **Declined:** CM-6, CM-6(1), and CM-6(2) are deliberately not reopened. The catalog's configuration-settings obligations are already held at more than a dozen disjoint scopes across the Protect pillar, among them the Device and Infrastructure domain's Endpoint Compliance for the UEM-managed device fleet, its Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring for the server, storage, and platform-service classes, its OT Baseline Configuration Drift Detection for the non-agentable class, and the Application domain's Application Security Development (ASD) STIG Compliance for the application build; each of those establishes the settings and runs the check, and this outcome consumes the machine-readable result rather than running a second checklist against the same target. CA-7 at the base is likewise not claimed. Its ongoing-assessment and ongoing-monitoring elements are already held as disjoint subject-matter slices by the Identity domain's AMP Compliance Verification, the Application domain's Unified Vulnerability Dashboard, the Artificial Intelligence domain's Model Drift Detection and Alerting, and the Recovery domain's Backup Health and Operations Monitoring, and its strategy, metrics, and monitoring-frequency elements are reserved by name for the sibling Continuous Monitoring Program capability's Continuous Monitoring Plan (ConMon). The Authorization Management capability's Ongoing Authorization declined the base for exactly the reason that applies here, that an outcome consuming what others produce should not carry an assessment in its mapping, and that reservation is why the scheduling activity below orders evaluations against the cadence the ConMon fixes rather than fixing a cadence of its own. Three further enhancements were examined and declined. CA-7(1) attaches to who performs the monitoring and goes with the assessor-selection element reserved for Control Assessment Scheduling and Annual Security Review, alongside CA-2 and its three enhancements. CA-7(3) is the Application domain's STIG Risk Tracking's for the application-layer finding population and the ConMon's for the continuous monitoring process as a whole, and what is produced here is a change in state rather than a trend analysis over successive results. CA-7(5) was the closest call: its subject is validating that policies are established and implemented controls are operating consistently, which is a determination reached about results rather than the collection and currency of them, and reaching determinations is the sibling capability's function, so a program that later builds a consistency analysis on top of this view should record the enhancement there rather than here. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, with the application-layer slice at STIG Risk Tracking, which is why the remediation tracking activity below binds findings to existing POA&M items instead of holding milestones of its own.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a STIG or benchmark evaluation runs against whatever the program operates, and an isolated enclave's results are carried into the same status view by transfer rather than exempted from it.
  - **Cyber-Physical System (OT/ICS):** included on the union rule, since OT Baseline Configuration Drift Detection produces a result this view aggregates, with the exception that no automated correction follows from it: an OT non-compliance leaves this view as an operator notification and a tracked finding, which the drift and remediation activities record from their own side.
- **Affected Components:**
  - **Compute, Database Service, Object/File Storage:** the server, storage, and platform-service classes whose Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring evaluations this view schedules and consolidates.
  - **Network Infrastructure:** cited at the bare category because a device baseline reaches the routing, firewall, wireless, DNS, and remote-access estate broadly enough that naming a subset would exclude surfaces the same evaluation covers.
  - **Directory/Platform Core Infrastructure:** the identity surface is cited here rather than at the bare category, since a benchmark evaluates the directory and identity provider infrastructure itself while the lifecycle, authentication, and privileged-access functions built on it are examined by process rather than by checklist.
  - **Managed Endpoint (Laptop/Desktop), Mobile Device:** the UEM-managed device fleet Endpoint Compliance evaluates, whose results are pulled into the same status view as every other surface.
  - **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the application build the Application domain's Application Security Development (ASD) STIG Compliance checks, together with the self-hosted COTS products evaluated against their own product benchmarks.
  - **Industrial Controller/SCADA, Legacy IT (Unpatchable, Non-Industrial):** the two classes OT Baseline Configuration Drift Detection produces a result for.
  - **AI/ML System:** omitted, a model artifact having no STIG or benchmark to be evaluated against, the infrastructure serving it being covered as Compute and the model estate's own posture monitoring being Model Drift Detection and Alerting's.
- **Security Impact:** Moderate rather than High: the technical checks themselves are implemented and rated at their source outcomes and each alerts locally, so what is uncompensated without this outcome is the program's ability to see that a surface has stopped reporting at all, which is the one failure a per-scanner view is structurally unable to show.

##### CO-1.2.1 Technical Control Compliance Status Aggregation and Scheduling

- **Description:** Set the running order and frequency of the program's STIG and benchmark evaluations against the cadence the ConMon fixes, and ingest each evaluation's machine-readable output into a single compliance status store keyed to the asset and the baseline it was checked against.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the currency and availability dimensions of the outcome's CA-7(6) (partial) mapping, and it is tagged Automate because it ingests results in the format each scanner already emits, replacing a periodic manual collection that otherwise arrives as checklists of differing vintage.

  Ingest the machine-readable output rather than a report rendered from it, since the report is a view someone chose the columns of and the raw result carries the rule identifiers a later comparison depends on. The record worth holding is the asset that has not reported inside its expected window rather than only the assets that reported non-compliant, because a scanner that silently stopped covering a subnet produces a clean view instead of an empty one.

##### CO-1.2.2 Compliance Drift Detection and Alerting

- **Description:** Compare each incoming evaluation against the asset's last accepted state and alert the accountable owner when a rule that previously passed now fails, or when a newly covered rule fails on its first evaluation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the accuracy dimension of the outcome's CA-7(6) (partial) mapping and is tagged Automate as a pipeline-integrated comparison that replaces reading successive checklists side by side.

  Alert on the transition rather than on the standing state, since a surface carrying two hundred long-accepted deviations generates two hundred alerts a day under a state-based rule and nobody reads the two hundred and first, which is the one that changed. Route the alert to the owner of the asset rather than to the compliance function, because the drift is closed by whoever can change the configuration and a queue held centrally becomes a backlog rather than a fix.

  The Cyber-Physical System (OT/ICS) case ends at the alert, OT Baseline Configuration Drift Detection notifying an operator with no automated correction following, which is the exception the outcome records.

##### CO-1.2.3 Non-Compliant Finding Remediation Tracking

- **Description:** Track every non-compliant finding through to a disposition of fixed, deviated, or accepted, binding any finding that will not close inside the program's remediation window to the POA&M item that owns it rather than opening a milestone here.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Nothing built here is a second plan of action, the position every remediation tracker in this pillar has been given: the Risk domain's Plan of Action and Milestones (POA&M) holds the corrective action, the milestone, and the closure verification, and the Application domain's STIG Risk Tracking holds the application-layer register that binds into it, so what this activity adds is the equivalent binding for the surfaces that register does not cover.

  A finding closed by a configuration change and one closed by an approved deviation are both closed and are not the same thing, so the disposition records which, and a deviation is granted through Policy and Awareness's Policy Exception Management rather than by the person who owns the asset.

  An OT finding ordinarily disposes as a tracked deviation with a compensating control rather than as a fix, the change window for a control-system device being a plant outage, and recording it that way keeps the view honest instead of permanently red.

#### CO-1.3 Compliance Evidence Collection and Retention

- **Description:** Evidence that lives only in the tool that produced it is evidence the program will regenerate under time pressure and present as though it had been held all along. Stand up the program-level repository that receives the pillars' evidence feeds, hold each artifact for the period its record class actually owes, and check the collection for the gaps and stale artifacts an assessor would otherwise find first. Publish the resulting posture so control status, audit findings, and POA&M aging are read from one place rather than assembled per audience.
- **NIST Control Mapping:**
  - **SI-12 (partial):** claimed for managing and retaining the program's compliance and assessment evidence in accordance with its retention requirements, and the slice is taken by prior reservation from four passages that each declined the control and named this outcome or the Manage pillar for it. Policy and Awareness's Policy Lifecycle Management declines it for its own repository and states that retention of the program's records belongs to this outcome by name; the Application domain's Registry Hygiene Report and the Artificial Intelligence domain's Model Registry Hygiene Report take the build-artifact and model-artifact slices and leave program-wide records management to the Manage pillar; and the Data domain's Data Management Plan (DMP) takes the program's data holdings and records compliance-evidence retention as remaining the Manage pillar's. The population held here is distinct from all four: assessment reports and their determinations, scan and evaluation results, approval and attestation records, POA&M history, and audit artifacts, none of which is mission data, a build artifact, a model artifact, or a policy document. The base is cited rather than an enhancement because SI-12's three enhancements address limiting and minimizing personal information in testing, training, and research data and the techniques used for disposal, none of which describes this population; SI-12(1) and SI-12(2) are the DMP's, with the inference-path half of SI-12(1) at the Artificial Intelligence domain's Inference-Time PII Handling, and SI-12(3) is the Data domain's Media Sanitization and Destruction Procedures'.
  - **PM-6 (partial):** claimed for the dashboard activity, also by prior reservation: the Governance domain's Security Governance and Steering Committee and the Risk domain's Risk Register and Tracking each claimed their own slice and named this outcome's Compliance Posture Dashboard as the control-level feeder view whose slice settles here. The three claims are disjoint by population and tracked together, and PM-6 has no enhancements in Rev 5.
  - **Declined:** AU-11 and AU-11(1) are not available and are not claimed: the Detection domain's Log Retention Strategy holds both in full over the program's audit record estate and a full claim cannot be split, and an evidence repository holding assessment artifacts on an assessment-cycle clock is a different store from that estate, which is the distinction the Response domain's Evidence Preservation and Forensic Capabilities drew for its own forensic store on a legal-hold clock. CA-7(6) is not claimed here. The Application domain's Compliance Evidence Collection Automation asked for joint tracking with this capability, and that is discharged by the sibling Automated Technical Control Compliance Monitoring, which holds the Manage pillar's slice of the enhancement; what that outcome expressly left to this one is the retention half of the evidence lifecycle, which is the SI-12 claim above. CA-2 and its enhancements are not claimed anywhere in this capability, the assessment apparatus being reserved for the sibling Continuous Monitoring Program capability's Control Assessment Scheduling and Annual Security Review. AU-9 is not reopened for the repository's immutability, the Detection domain's Audit Log Integrity Protection holding it for the audit record estate.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the program answers for its controls wherever it runs them, so the repository receives and retains evidence from every environment inside the boundary, an isolated enclave's artifacts included.
  - **Cyber-Physical System (OT/ICS):** included because control-system evidence, operator drift notifications and vendor attestations among it, is retained here on the same terms as everything else even though it is entered by hand rather than received on a feed, an exception the collection activity records.
- **Affected Components:**
  - **Backup/Archive Repository:** the evidence store itself, named alongside the feeds and front end below rather than the surfaces the evidence describes, each of which is already represented by the outcome whose control that evidence answers for.
  - **CI/CD Pipeline:** the feeds delivering artifacts into the repository, carried on the union rule for the collection activity alone, with the exception that control-system evidence reaches the repository by hand and through no pipeline at all, which that activity records from its own side; the validation, retention, and dashboard activities touch the repository and its front end rather than any feed.
  - **First-Party/Custom Application Code:** the compliance posture dashboard and the repository front end built over the store.
  - **Virtual Machine/Server, Serverless/Platform Service:** the server or platform service hosting the repository and that front end.
- **Security Impact:** Moderate: the controls this evidence describes are implemented and rated elsewhere, and what is lost without this outcome is the ability to demonstrate that they operated across the period assessed, which turns a satisfied control into an undetermined one at exactly the moment the determination matters.

##### CO-1.3.1 Evidence Collection Automation (per control/assessment cycle)

- **Description:** Receive each pillar's evidence feed into the program repository as artifacts are produced, tagging every artifact with the control it supports, the assessment cycle it falls in, and the system state it describes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** An identically named activity sits under the Response domain's Evidence Preservation and Forensic Capabilities, and the two are unrelated: that one captures volatile and non-volatile artifacts off a compromised system before remediation, and this one receives compliance artifacts from the pipelines that already produce them, which is what the heading's qualifier distinguishes.

  Receive rather than re-collect wherever a pillar already has a feed, since the Application domain's Compliance Evidence Collection Automation emits a tagged, current set through its Evidence Export Pipeline and gathering the same artifacts a second time here produces two copies with two timestamps and no way to tell which was authoritative. Artifacts captured at production time are what demonstrate that a control operated across the period assessed, whereas a set regenerated the week before an assessment demonstrates only that the tool still runs, which is not the question that was asked.

  Control-system evidence has no feed to receive and is entered by hand, the exception the outcome records.

##### CO-1.3.2 Evidence Repository Management and Retention Policy Enforcement

- **Description:** Operate the evidence repository under access control, immutability, and versioning appropriate to the classifications it holds, and enforce a retention period per evidence class that meets the longest obligation the requirement register carries for it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-12 (partial) mapping. Retention is set from the longest applicable obligation rather than from the assessment cycle, since a contract clause or a records schedule routinely outlives the authorization the evidence was gathered for, and the sibling Regulatory Compliance Mapping's combined register is where that obligation is read from.

  Evidence that can be edited after the fact is worth what its weakest write permission allows, so the store is append-only for artifacts and versioned for the records that legitimately change, a POA&M item's status history among them. Disposition at end of period is a deliberate action with a record rather than an expiry the platform performs silently, because an artifact that quietly vanished and an artifact that was never collected are indistinguishable to the next assessor.

##### CO-1.3.3 Evidence Completeness/Quality Validation

- **Description:** Check the collected set against the controls the assessment cycle covers, flagging every control with no artifact, every artifact past the validity window its producing cadence implies, and every artifact that does not actually show what it is tagged as showing.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A control with no artifact and a control with a stale artifact are different findings and are reported separately, the first being a collection gap and the second a cadence problem, which is the distinction the Application domain's Evidence Freshness/Staleness Tracking draws for its own feed and this activity applies across all of them.

  The quality half is human, which is why Control Type is Process rather than Technical: an automated check can confirm that a screenshot exists and cannot confirm that it shows the setting the control requires, and a repository full of correctly tagged, substantively useless artifacts is the characteristic failure of a well-automated feed. Run the check ahead of the cycle the sibling Continuous Monitoring Program capability's Control Assessment Scheduling sets rather than during it, since a gap the assessor finds is a finding and the same gap found a quarter earlier is a task.

##### CO-1.3.4 Compliance Posture Dashboard

- **Description:** Build the view showing each control's current status alongside the age of the evidence supporting it, open audit findings by source and severity, and POA&M items aging against their milestone dates, refreshed from the repository and the registers rather than assembled ahead of each review.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-6 (partial) mapping and is the activity the reservations recorded by the Governance domain's Security Governance and Steering Committee and the Risk domain's Risk Register and Tracking were written for, the bracket tag the heading carried being dropped now that Cross-Cutting Discipline records the designation.

  It feeds rather than duplicates Security Program Metrics/Posture Dashboard for Leadership Reporting, which aggregates this control-level view with the Risk domain's Enterprise Risk Posture Dashboard on the aggregation reasoning that activity records; POA&M aging appears in both by design, here against the control it answers and there as a program total.

  The panel that changes behavior is control status read against evidence age rather than a count of open findings, because a control reported satisfied on evidence eleven months old is the row an assessor opens first. Audit findings are read from the Audit Management capability's Internal Audit Program and External Audit Coordination rather than re-tracked here.

### CO-2 Continuous Monitoring Program

Continuous Monitoring Program settles how long a control determination stays true and what the program does when it stops being true. It fixes what is watched, how often, and who is entitled to reach a determination about it, then runs the recurring assessment cycle and the annual review that keep the authorization's factual basis current between formal events. Where the sibling capability watches technical baselines continuously and by machine, this one governs the human assessment apparatus those results feed, and the plan it produces is the document every other monitoring outcome in the framework orders its cadence against rather than choosing one of its own.

#### CO-2.1 Continuous Monitoring Plan (ConMon)

- **Description:** A monitoring program with no written strategy is a set of tools each reporting on its own schedule to nobody in particular. Author the plan that names the metrics the program will monitor, fixes the frequency at which each is monitored and at which each control's effectiveness is assessed, states who receives the resulting security status and how often, and documents the procedures the assessment and monitoring functions run under. Secure the authorizing official's approval of it, then revise it against the empirical record of what the monitoring actually produced, tightening a cadence where findings cluster and relaxing one where successive clean results say it can be relaxed.
- **NIST Control Mapping:**
  - **CA-1 (partial):** claimed for the procedures dimension of the assessment, authorization, and monitoring family, the residual the Governance domain's Security Policy Framework recorded when it took that family's policy tier and named this outcome and the sibling Control Assessment Scheduling as awaiting it, a reservation the sibling Regulatory Compliance Mapping restated when it declined the control. The residual settles here alone rather than splitting across the two, on the plan-type consolidation pattern the framework already applies where a governing plan-type deliverable carries its family's procedures dimension: AC-1 with the Identity domain's Account Management Plan (AMP), CM-1 with the Configuration Management Plan (CMP), SC-1 with the Key Management Plan (KMP), IR-1 with the Incident Response Plan (IRP), and CP-1 with the Contingency Plan (CP). The assessment cadence Control Assessment Scheduling runs is a procedure documented in this plan rather than a second procedures document, which is why no separate CA-1 claim is opened there. What remains genuinely outstanding is the family's authorization-procedures dimension, which the Authorization Management capability's Authorization to Operate (ATO) Process and Ongoing Authorization perform without claiming the control, and it is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes rather than treated as satisfied here. CA-1's review-and-update clause is not reopened, Policy and Awareness's Policy Lifecycle Management discharging it in support of Security Policy Framework's claims, nor is its designate-an-official clause, which is Security Roles and Responsibilities'.
  - **CA-7 (partial):** claimed for the elements this outcome actually performs: developing the system-level continuous monitoring strategy, establishing the metrics to be monitored, and establishing the frequencies for monitoring and for assessment of control effectiveness. That slice is taken by prior reservation from three passages that each declined the control and named this outcome for it by name, the Authorization Management capability's Ongoing Authorization, the Governance domain's Security Governance and Steering Committee, and the Recovery domain's Backup Health and Operations Monitoring. The control's ongoing-assessment and ongoing-monitoring elements are held elsewhere as disjoint subject-matter slices and are not reopened: the Identity domain's AMP Compliance Verification for the identity and account-management surface, the Application domain's Unified Vulnerability Dashboard for the application portfolio's vulnerability posture, the Artificial Intelligence domain's Model Drift Detection and Alerting for the fielded model estate, and Backup Health and Operations Monitoring for the backup and recovery measures. All five claims are partial, disjoint by element or by subject matter, and tracked together, and a program should read this outcome as the one that tells the other four how often to run rather than as a sixth monitor.
  - **CA-7(3) (partial):** claimed for the trend analysis over the program's continuous monitoring results as a whole, which determines whether the monitoring frequencies, the metrics, and the types of monitoring activity themselves need to change on the evidence of what they have produced. The claim is disjoint by population from the Application domain's STIG Risk Tracking's, which holds the enhancement for the application-layer STIG finding population and carved this residual out explicitly in doing so, and the two are tracked jointly; the sibling Automated Technical Control Compliance Monitoring declined the enhancement on the ground that a change in state is not a trend analysis and pointed here for the process-level half.
  - **PM-31 (partial):** claimed as the organization-level twin of CA-7 for the same three elements plus the program-level security status reporting clause, again by prior reservation, Security Governance and Steering Committee and Ongoing Authorization having each declined it and recorded that its reporting clause is discharged against this plan's own cadence. PM-31's ongoing-monitoring, correlation-and-analysis, and response-action clauses are performed by the outcomes this plan directs rather than by the plan itself, and each of those carries its own control claim for the function it runs, which is why the claim stays partial rather than asserting execution this outcome does not perform. PM-31 has no enhancements in SP 800-53 Rev 5.
  - **Declined:** CA-7(4) is the Application domain's Architecture Risk Tracking's and CA-7(6) is split between that domain's Compliance Evidence Collection Automation and the sibling Automated Technical Control Compliance Monitoring, so neither is reopened. CA-7(1) attaches to who performs the monitoring and is the sibling Control Assessment Scheduling's, and CA-7(5) attaches to the determination reached about results and is the sibling Annual Security Review's; both are recorded there rather than here, since the plan establishes the frequency and the metric and neither employs an assessor nor reaches a finding. CA-2 is not claimed at this outcome: the assessment plan and the assessment report are the Risk domain's Security Assessment Plan and Security Assessment Report (SAR), and the assessor-selection and assess-the-controls elements are the two sibling outcomes below. CA-6 is not reopened, Ongoing Authorization and Authorization to Operate (ATO) Process holding it between them, with CA-6(1) and CA-6(2) declined there on grounds that apply here as well. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the plan fixes the monitoring cadence for the whole authorization boundary, and the enterprise IT estate is where the bulk of the metrics and assessment frequencies it names are realized.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed for the same boundary-wide reason, because a strategy that names only the enterprise IT estate leaves the control-system enclave and the isolated enclave monitored at whatever frequency each happens to choose.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** every component class is listed because the cadence this plan fixes governs monitoring across the whole boundary rather than a chosen subset of it.
  - **AI/ML System, OT/ICS Device:** named explicitly for the same reason, the model estate and the control-system estate otherwise being the two that a plan written around conventional IT leaves to set their own frequencies.
- **Security Impact:** High on the baseline-compliance clause of the rating scale, CA-7 being drawn into every categorization tier's baseline; a program without this plan has no defensible answer to how often it checks itself, which is the question every other monitoring outcome's cadence is derived from.

##### CO-2.1.1 ConMon Development and Authoring

- **Description:** Author the continuous monitoring plan, naming the metrics the program will monitor, the frequency at which each is monitored and at which each control family's effectiveness is assessed, the recipients and cadence of security status reporting, and the procedures the program's assessment and monitoring functions run under.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the strategy, metric, and frequency elements of the outcome's CA-7 (partial) and PM-31 (partial) mappings and the whole of its CA-1 (partial) claim.

  Choose a metric because a decision changes when it moves, since a plan naming forty metrics nobody acts on is indistinguishable at assessment time from one naming four that drive the cadence. Tier the assessment frequencies by how fast a control's implementation actually decays rather than spreading the tailored set evenly across a calendar, because an access control reviewed annually and a firewall ruleset reviewed annually are not carrying the same risk between reviews. Write the frequencies so a dependent outcome can order against them without interpretation, the sibling Automated Technical Control Compliance Monitoring's scheduling activity and the sibling Control Assessment Scheduling's calendar both being built from what is fixed here.

##### CO-2.1.2 ConMon Review and Approval

- **Description:** Circulate the plan to the ISSM and the system owner for review and obtain the authorizing official's approval of it, recording the approved monitoring and assessment frequencies as the cadence every dependent outcome schedules against.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Approval is what makes a frequency binding rather than aspirational, which is the same thing the Risk domain's Security Assessment Plan Review and Approval buys for the assessment plan's scope.

  The conversation worth having before approval is the one about a cadence the program cannot resource: an AO who agrees in advance to a quarterly check on a control family the program wanted monthly has made a decision, whereas a monthly cadence quietly performed twice a year is a finding waiting for someone to compare the plan against the record. Approval also fixes the cadence the sibling revision activity runs on rather than leaving that cadence to be chosen there, the arrangement every plan-type deliverable in this framework uses.

##### CO-2.1.3 ConMon Periodic Review and Revision

- **Description:** Revise the plan on the cadence its approval fixed and whenever the accumulated monitoring record shows a frequency, a metric, or a type of monitoring activity is producing findings nobody acts on or missing findings the program discovers by other means, and re-approve the revised cadence.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-7(3) (partial) mapping, the trend analysis being run over the program's continuous monitoring results as a whole rather than over the application-layer finding population the Application domain's STIG Risk Tracking holds the enhancement for.

  Revise downward as readily as upward: a control family with four consecutive clean cycles is evidence that the frequency can be relaxed, and a plan that only ever adds cadence becomes one the program stops keeping. The most useful input is the finding the program learned about from somewhere other than its own monitoring, an audit, an incident, or a vendor notification, since that is direct empirical evidence that a metric or an activity type is missing rather than that a frequency is wrong.

#### CO-2.2 Control Assessment Scheduling

- **Description:** Assessing every control every year is a schedule no program keeps, and assessing whichever controls are convenient is not a schedule at all. Lay out the calendar that places each control family into a frequency tier the ConMon's approved cadence allows, name the assessor or assessment team for each cycle and settle the independence that cycle requires, and track completion so a slipped cycle surfaces before an authorization decision depends on it. Where an external organization has already assessed a control to requirements the program accepts, leverage that result instead of scheduling a duplicate assessment.
- **NIST Control Mapping:**
  - **CA-2 (partial):** claimed for the element requiring selection of the assessor or assessment team, which the Risk domain's Security Assessment Plan reserved for this outcome by name and its sibling Security Assessment Report (SAR) restated. The control is split four ways and all four claims are partial, disjoint by element, and tracked together: Security Assessment Plan holds plan development and AO approval of the plan, Security Assessment Report (SAR) holds report production and results provision, this outcome holds assessor selection, and the sibling Annual Security Review holds the assessment of the controls themselves. A program should read them as one obligation met in four places and should not treat CA-2 as satisfied until all four are built. Six earlier passages declined CA-2 and pointed at this outcome and Annual Security Review, and each declination is honored rather than displaced, none of them assessing anything: the Governance domain's Zero Trust Maturity Assessment and Roadmap, the AI/ML Governance capability's AI/ML Regulatory Mapping, the Authorization Management capability's System Validation Letter and Body of Evidence (BOE) Compilation, the sibling Regulatory Compliance Mapping, and the Operate pillar's Adversary Emulation and Detection Validation.
  - **CA-2(1) (full):** employing independent assessors or assessment teams to conduct control assessments, claimed in full rather than partial because nothing else in the framework employs an assessor, and attaching to the assessor-selection element rather than to the plan or the report, which is the division Security Assessment Plan recorded.
  - **CA-2(3) (full):** leveraging the results of assessments performed by an external organization when those results meet the program's stated acceptance requirements, claimed in full on the same basis, nothing else in the framework deciding whether an external result substitutes for an assessment of the program's own.
  - **CA-7(1) (full):** employing independent assessors or assessment teams to monitor the controls on an ongoing basis, taken by prior reservation from the sibling Automated Technical Control Compliance Monitoring, which declined the enhancement and recorded that it attaches to who performs the monitoring and goes with the assessor-selection element reserved for this outcome; the assignment activity below names assessors for every cycle in the calendar, the annual review's included, which is why the enhancement is not split with Annual Security Review.
  - **Declined:** CA-2(2) is left to Annual Security Review, its subject being which forms of assessment are included as part of a control assessment, which is a methodology decision that outcome's scope activity makes; the Artificial Intelligence domain's Red Teaming and the Operate pillar's Adversary Emulation and Detection Validation each declined the enhancement for the Manage pillar's assessment apparatus, and both declinations resolve there rather than here. CA-7 at the base is not reopened: its strategy, metric, and frequency elements are the sibling Continuous Monitoring Plan (ConMon)'s, and this outcome realizes the frequencies that plan fixed as dated cycles rather than establishing a second cadence, on the same basis Automated Technical Control Compliance Monitoring's scheduling activity records for its own ordering. CA-1 is likewise not opened: the reservation Security Policy Framework wrote naming this outcome alongside the ConMon is discharged at the ConMon under the plan-type consolidation pattern that outcome records, the calendar being a procedure documented in that plan rather than a separate one. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the calendar covers the whole tailored control set, which is implemented across the program's enterprise estate wherever it operates.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed because a schedule that omits the control-system or isolated enclave produces a completion report the AO reads as covering them.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** every component class is listed because the tailored control set the calendar schedules spans the whole boundary rather than a subset of it.
  - **AI/ML System, OT/ICS Device:** named explicitly because controls implemented on the model estate and the control-system estate are the ones a conventionally scoped assessment calendar is most likely to leave unscheduled.
- **Security Impact:** High on the baseline-compliance clause, CA-2 being drawn into the Low, Moderate, and High baselines; a control the program never got around to assessing is indistinguishable in the authorization package from one assessed and found satisfied.

##### CO-2.2.1 Control Assessment Calendar/Cadence Definition

- **Description:** Place every control in the tailored set into a frequency tier and lay the tiers onto a dated calendar, giving each control family a cycle that the ConMon's approved assessment frequencies allow rather than one chosen here.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Draw the control list from the Authorization Management capability's Security Controls Traceability Matrix (SCTM) rather than restating the tailored set here, the reason the Risk domain's Security Assessment Plan Development and Authoring records for its own list: a calendar built from a second copy eventually schedules a control the AO retailored out and skips one the AO added.

  Tier by how quickly a control's implementation decays and by what its failure costs rather than distributing families evenly, since a tier structure that places everything on an annual cycle has restated the ConMon's frequency instead of producing a schedule.

  The plan each scheduled cycle runs against is Security Assessment Plan's, whose revision activity already records that this outcome sets which controls a given cycle covers, so what is produced here is the sequence and the dates rather than the procedures.

##### CO-2.2.2 Assessor Assignment and Coordination

- **Description:** Name the assessor or assessment team for each scheduled cycle, determine the degree of independence that cycle requires, and coordinate access, scheduling, and any external organization's assessment results the program will leverage in place of assessing a control itself.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-2 (partial), CA-2(1) (full), CA-2(3) (full), and CA-7(1) (full) mappings in full. Independence is a property of the reporting line rather than of the employer: an assessor who reports to the system owner whose controls they are assessing is not independent however the contract is written, and stating that test in the assignment record is what prevents the question from being reopened during the assessment.

  Settle the acceptance requirements for leveraged external results in advance, naming what a cloud provider's authorization package or a shared-service provider's assessment must contain and how recent it must be, because the decision to inherit a control assessment made under schedule pressure is the one that later has to be defended; the inherited and common controls the SCTM records are where the enhancement applies.

  Where an independent assessor is engaged, the assessment plan is authored with them rather than handed to them, which the Risk domain's Security Assessment Plan Development and Authoring records from its side.

##### CO-2.2.3 Assessment Completion Tracking and Reporting

- **Description:** Track each scheduled cycle from assignment through to a delivered determination, and report cycles completed, slipped, and not started against the calendar so a control that has gone unassessed past its tier's interval is visible as a finding rather than as a blank.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The row worth surfacing is the control whose last determination has aged past its tier's interval, because on any view that carries a determination without the date it was reached, that control reads exactly like one assessed last week and found satisfied.

  It surfaces through the sibling Compliance Evidence Collection and Retention's Compliance Posture Dashboard, whose control status against evidence age panel is built for this comparison, rather than through a tracker of its own. The determinations themselves are documented and delivered through the Risk domain's Security Assessment Report (SAR); what is reported here is whether the cycle ran, which is a different question and the one an AO asks first when a package arrives thin.

#### CO-2.3 Annual Security Review

- **Description:** Once a year the program owes an answer to whether its controls are implemented correctly, operating as intended, and producing the intended outcome, and it owes that answer about the whole boundary rather than about the parts that happened to get looked at. Define the scope and methodology the cycle will run under, execute it and document a determination and its supporting evidence for every control in scope, and validate that policies are established and that implemented controls are operating consistently across the estate rather than only where the review looked hardest. Route what it finds into the register and the plan of action the program already keeps. Keep the cycle distinct from the Audit Management capability's Internal Audit Program, which examines whether the program follows its own processes where this outcome determines whether the tailored controls are effective: a program that merges the two gets one exercise that answers neither question completely.
- **NIST Control Mapping:**
  - **CA-2 (partial):** claimed for the element requiring the controls in the system and its environment of operation to be assessed at an organization-defined frequency to determine the extent to which they are implemented correctly, operating as intended, and producing the desired outcome, which this outcome performs annually. The claim is disjoint by element from the three others the control is split across, the Risk domain's Security Assessment Plan for plan development and approval, its Security Assessment Report (SAR) for report production and results provision, and the sibling Control Assessment Scheduling for assessor selection; the full reasoning for the split, and how it reconciles against the passages that reserved CA-2 for this capability by name, is recorded once under Security Assessment Plan and again under Control Assessment Scheduling and is not repeated here. The Risk domain asked this capability to record one arrangement from its side: the findings this cycle produces are reported through Security Assessment Report (SAR) rather than through a second report format, which keeps one account of what the program's assessors determined.
  - **CA-2(2) (full):** including specialized forms of assessment as part of the control assessment at a defined frequency, the enhancement's selection list naming among other things vulnerability scanning, malicious user testing, insider threat assessment, and automated security test cases. Two prior passages declined it and pointed at the Manage pillar's assessment apparatus, the Artificial Intelligence domain's Red Teaming for malicious user testing and the Operate pillar's Adversary Emulation and Detection Validation for security instrumentation and automated security test cases, and both resolve here: the exercises those outcomes run are techniques the annual cycle draws on, and what the enhancement asks is which of them the program includes in a control assessment and how often, which is the scope and methodology activity's decision.
  - **CA-7(5) (full):** employing actions to validate that policies are established and that implemented controls are operating in a consistent manner, taken by prior reservation from the sibling Automated Technical Control Compliance Monitoring, which declined the enhancement on the ground that reaching a determination about results is this capability's function and recorded that a program building a consistency analysis should record the enhancement here. The claim is full rather than partial because the technical compliance view that outcome maintains is an input the determination is read from rather than a second slice of the enhancement, and because nothing else in the framework asks whether the same control is implemented consistently across enclaves.
  - **Declined:** CA-7 at the base and its other enhancements are not reopened: the strategy, metric, and frequency elements are the sibling Continuous Monitoring Plan (ConMon)'s, CA-7(1) is the sibling Control Assessment Scheduling's, CA-7(3) is split between the ConMon and the Application domain's STIG Risk Tracking, CA-7(4) is that domain's Architecture Risk Tracking's, and CA-7(6) is split between its Compliance Evidence Collection Automation and the sibling Automated Technical Control Compliance Monitoring. CA-6 is not reopened, the Authorization Management capability's Authorization to Operate (ATO) Process and Ongoing Authorization holding it between them with CA-6(1) and CA-6(2) declined there. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, which is why the integration activity below opens items there rather than carrying milestones of its own.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the review's determination is about the authorization boundary as a whole, and the enterprise estate is where most of the controls in scope are implemented.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed because a cycle that silently omits the control-system enclave or the isolated enclave produces a determination the AO will read as covering them.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** every component class is listed because the annual determination is reached about the whole boundary rather than about the parts that happened to get looked at.
  - **AI/ML System, OT/ICS Device:** named explicitly because the model estate and the control-system estate are the surfaces a whole-boundary cycle is most likely to omit silently, and the omission is invisible in the resulting determination.
- **Security Impact:** High on the baseline-compliance clause, CA-2 being drawn into every categorization tier's baseline; the annual determination is the evidence on which an authorization's continued validity is argued.

##### CO-2.3.1 Annual Review Scope and Methodology Definition

- **Description:** Fix which controls the annual cycle will cover, which examine, interview, and test methods will determine effectiveness for each, and which specialized forms of assessment the cycle includes, among them vulnerability scanning, malicious user testing, and insider threat assessment.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the selection half of the outcome's CA-2(2) (full) mapping and defines the actions its CA-7(5) (full) mapping employs.

  The standing procedures come from the Risk domain's Security Assessment Plan rather than being written fresh here, and what is settled at this activity is which of that plan's procedures the annual cycle runs and which specialized forms it adds, with any procedure defect the cycle exposes fed back through that plan's revision activity instead of held as a parallel methodology.

  Scope the cycle across the whole boundary and state the omissions explicitly where a surface genuinely cannot be assessed in the window, because an unstated omission reads in the resulting determination as coverage. Choose the specialized forms against what the program's threat picture actually says rather than including all of them, since a review that commits to insider threat assessment and malicious user testing in the same window as the full control set is one that will drop something without deciding to.

##### CO-2.3.2 Annual Review Execution and Findings Documentation

- **Description:** Execute the cycle against the defined scope, recording for every control in scope a determination of whether it is implemented correctly, operating as intended, and producing the intended outcome, together with the evidence examined and the specific weakness behind any determination other than satisfied.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the assess-the-controls element of the outcome's CA-2 (partial) mapping, the execution half of its CA-2(2) (full) mapping, and the performing half of its CA-7(5) (full) mapping, the actions themselves having been defined in the sibling scope activity.

  The consistency determination is the finding only a whole-boundary cycle produces, one control implemented three different ways in three enclaves with each implementation locally satisfied, and it is reached by comparing implementations across the estate rather than by assessing each in isolation. Record a determination for every control the scope placed in the cycle, the satisfied ones included, on the reasoning the Risk domain's SAR Development and Authoring records: a record listing only failures cannot demonstrate coverage.

  The Recurring cost is rated High because the assessment labor itself, whether bought as a services engagement or staffed internally, is ordinarily the program's largest recurring compliance expenditure, the contracting and coordination overhead around it sitting with the sibling capability's Assessor Assignment and Coordination.

##### CO-2.3.3 Annual Review Findings Integration into Risk Register/POA&M

- **Description:** Open a POA&M item for every weakness the cycle recorded that the program intends to remediate and a risk register entry for every one it intends to carry, linking each back to the determination it came from rather than restating it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Nothing here is a second plan of action or a second register, the position every finding-integration activity in this pillar has been given: the Risk domain's Plan of Action and Milestones (POA&M) holds the corrective action and the milestone and the Risk domain's Risk Register and Tracking holds the carried exposure, and both already name this outcome as a finding source from their own side.

  The condition this activity exists to prevent is the weakness with neither an item nor an acceptance, which is the mapping POA&M Item Creation and Tracking describes as running in both directions and the one an assessor reconstructs first from a prior cycle's findings. An exposure the program decides to carry rather than remediate is accepted through the Risk domain's Risk Acceptance Process's authority tiers rather than by the review team, so that it inherits an expiration date instead of becoming permanent by inattention.

### CO-3 Audit Management

Audit Management is how the program handles being examined, whether it arranged the examination itself or somebody outside it did. One half runs the program's own periodic look at whether the processes it has written down are the processes people actually follow, a question no control assessment asks directly and no owner of a process reliably asks about their own work; the other half receives an outside body's audit, assembles what that body asks for from evidence the program already holds, and carries what it finds through to closure. Neither half keeps a finding population of its own: both feed the registers and the plan of action the rest of the pillar already maintains, so that an audit finding competes for remediation attention on the same terms as every other exposure.

#### CO-3.1 Internal Audit Program

- **Description:** A plan approved two years ago and never opened since is indistinguishable at rest from one the program runs to the letter. Charter an internal audit function with enough independence to examine whether the program's plans, procedures, and governance activities are executed as written, run it on a scope and cadence reaching every process the program owes rather than only those with a convenient trail to follow, and record each divergence between documented process and observed practice as a finding. Verify remediation by re-examining the process rather than by accepting the owner's account that it has changed.
- **NIST Control Mapping:**
  - **PM-14 (full):** the framework's first citation of the control, whose subject is a process for ensuring that the organization's plans for security and privacy testing, training, and monitoring are developed, maintained, and continue to be executed, together with a review of those plans for consistency with the organizational risk management strategy and organization-wide priorities for risk response. That ensuring is the whole of what the control asks for, and it is exactly what an audit function does. The plans themselves are authored elsewhere and carry their own citations, the sibling Continuous Monitoring Plan (ConMon) holding CA-7's strategy, metric, and frequency elements, Policy and Awareness's Security Awareness and Training Program holding AT-2, AT-3, and AT-4, the Response domain's Incident Response Plan Testing and Exercises holding IR-3, and the Recovery domain's Backup Recovery Testing and Disaster Recovery Capabilities splitting CP-4 between them, none of which is reopened by a claim on the process that checks they are still being run. The claim is full rather than partial for two reasons: nothing else in the framework performs an oversight function over the plan population as a whole, each plan owner reviewing only their own document on their own cadence, and the review element resolves here as well, the risk management strategy the plans are read against being the Risk domain's Risk Assessment Methodology's and Risk Appetite and Tolerance Definition's and the organization-wide risk response priorities its Risk-Based Remediation Prioritization's, both of which this outcome reviews against rather than sets, the same arrangement the Risk domain's Plan of Action and Milestones (POA&M) records for PM-4's identically worded review clause. PM-14 has no enhancements in SP 800-53 Rev 5. The outcome's own scope is wider than the control's, the audit reaching the Identity domain's Account Management Plan (AMP), the Device and Infrastructure domain's Configuration Management Plan (CMP), and the governance procedures the Manage pillar establishes rather than only the testing, training, and monitoring population, and that surplus carries no additional citation.
  - **Declined:** the boundary the sibling Annual Security Review drew from its side is honored rather than blurred, that outcome determining whether the tailored controls are implemented correctly, operating as intended, and producing the intended outcome while this one determines whether the program does what its own documents say it does. The two questions fail independently: a control can be effective while the procedure governing it is followed by one team and improvised by two others, and a procedure can be followed exactly while the control it prescribes does not work, so a program that merges the exercises answers neither completely. CA-2 is accordingly not claimed here, its four-way split across the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and the siblings Control Assessment Scheduling and Annual Security Review being recorded there, and neither are its enhancements, CA-2(1) and CA-2(3) being held full at Control Assessment Scheduling and CA-2(2) full at Annual Security Review. CA-7 and its enhancements are fully placed across the sibling capability, the Application domain's STIG Risk Tracking and Architecture Risk Tracking, and the sibling Automated Technical Control Compliance Monitoring, and are not reopened; an internal audit is not continuous monitoring in the control's sense in any case, its subject being the program's conduct rather than the controls' state. The AU family is deliberately not reached for: its subject is the system audit record, its generation, review, analysis, reporting, retention, and protection, which is a different sense of the word from an organizational audit engagement, and it is already held across the Operate pillar by Correlated Threat Detection and Analytics, Identity Threat Detection, SIEM Capabilities, Log Retention Strategy, and Audit Log Integrity Protection among others, an audit engagement reading those records as evidence rather than producing or governing them, so a citation here would claim their production a second time. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, which is why the findings activity below opens items there instead of holding milestones of its own, and PM-1 and CA-1 are likewise untouched, the policy tier being Security Governance Structure's Security Policy Framework's and its currency Policy and Awareness's Policy Lifecycle Management's, and a finding that a policy is out of date routing to those owners rather than being fixed inside an audit report.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** process adherence is a property of the people and procedures covering the whole boundary rather than of any one hosting model, so the audit population follows the program wherever it runs.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the enclaves an audit most reliably skips are the ones whose evidence is hardest to reach, the control-system enclave and the isolated enclave, which is precisely where undocumented local practice accumulates.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** the plans, procedures, and governance activities the audit examines govern the whole of the program's estate, so no component class sits outside the population the audit scope has to reach.
  - **AI/ML System, OT/ICS Device:** named explicitly rather than left to a general clause, since these are the surfaces whose procedures are most often improvised locally and least often examined.
- **Security Impact:** Moderate, because the PM family is not baseline-allocated in SP 800-53 Rev 5 and every process this outcome examines is built, rated, and separately assessed elsewhere, so what goes uncompensated without it is the drift between the documented program and the operating one, which the annual control assessment surfaces only where that drift has already broken a control.

##### CO-3.1.1 Internal Audit Charter and Scope Definition

- **Description:** Charter the internal audit function, fixing the authority under which it may examine any process in the program, the reporting line that keeps it independent of the processes it audits, the population of plans and procedures inside its scope, and the criteria by which a divergence from documented process is recorded as a finding.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the implement-a-process element of the outcome's PM-14 (full) mapping. Independence is a property of the reporting line rather than of the auditor's employer, the same test the sibling capability's Assessor Assignment and Coordination states for assessors, and it bites harder here because the processes most worth auditing are the security organization's own: an ISSM auditing the plans the ISSM wrote has performed a self-review under another name.

  Enumerate the in-scope population by naming the plans and procedures rather than by describing a category, since a scope written as all program processes audits whichever ones the auditor can get records for, and record which position owns each so a finding has somewhere to go.

  State the finding criteria in advance, because the argument worth avoiding mid-engagement is whether a documented step nobody performs is a finding or an outdated document, and the answer is that it is one of the two and the charter should say which evidence settles it.

##### CO-3.1.2 Audit Schedule/Cadence and Execution

- **Description:** Lay the audit schedule out against the cadence the ConMon approved and the risk the program's remediation priorities attach to each process, then execute each engagement by comparing the documented process against the records it should have produced, the system state it should have left, and the accounts of the people who perform it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the developed-and-maintained and continue-to-be-executed determinations of the outcome's PM-14 (full) mapping and its review-for-consistency element, the latter performed by reading each plan in scope against the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition and against Risk-Based Remediation Prioritization's ordering rather than against the auditor's own sense of what matters.

  The record is what makes an audit an audit: a process that leaves no artifact behind cannot be shown to have run, and a finding that it produces none is more useful than an interview in which everyone agrees it does. Interview the people who perform the process rather than the ones who own it, since the divergence being looked for is almost always between what the owner believes happens and what the performer has quietly found workable.

  Schedule against risk instead of rotating evenly, because a program that audits everything once every three years audits nothing usefully, and the processes worth reaching first are the ones whose failure would go unnoticed until an incident.

##### CO-3.1.3 Audit Findings Tracking and Remediation Verification

- **Description:** Track every audit finding to a disposition and verify remediation by re-examining the process itself rather than by accepting the owner's account, opening a POA&M item for any finding that will not close inside the program's remediation window.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Nothing built here is a second plan of action, the position every finding-tracking activity in this pillar has been given: the Risk domain's Plan of Action and Milestones (POA&M) holds the corrective action and the milestone, its Risk Register and Tracking holds an exposure the program decides to carry rather than close, and the findings surface for reading through the sibling Compliance Evidence Collection and Retention's Compliance Posture Dashboard, which already reads audit findings from this outcome rather than re-tracking them.

  Verification by re-examination is the whole value of the activity, since a process finding is closed by people changing what they do and an owner who has updated the document has changed the description rather than the practice. A divergence the program decides to keep is resolved by amending the document through Policy and Awareness's Policy Lifecycle Management or by granting a bounded deviation through its Policy Exception Management, and the residual that deviation leaves is accepted through the Risk domain's Risk Acceptance Process so that it inherits an expiration date rather than becoming permanent by inattention.

  Closing a finding by quietly rewriting the standard to match current practice is the failure mode to design against, which is why an amendment runs through the policy owner and not through the audit report.

##### CO-3.1.4 Internal Audit Charter Periodic Review and Revision

- **Description:** Review the internal audit charter on the program's defined cadence and whenever the audit function's mandate or the program's organizational structure changes, and update its scope, its independence and reporting-line arrangement, and its finding criteria to match.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control claim of its own. PM-14 has no enhancements in SP 800-53 Rev 5, and the whole of its clause set, the process being developed, maintained, and continuing to be executed, and reviewed for consistency with the risk management strategy, is already discharged above by the sibling Internal Audit Charter and Scope Definition and Audit Schedule/Cadence and Execution activities; neither PM-1 nor CA-1 is available to carry a review-and-update claim here either, both having been declined at the outcome level on the ground that the charter is not the kind of document either control's policy tier reaches.

  What this activity closes instead is a reflexivity gap the outcome's own Description names: a plan approved once and never reopened is indistinguishable at rest from one the program runs to the letter, and until this activity existed that was true of the charter governing the audit function itself, the one document in this capability that audited every other process without ever being audited against its own currency.

  Revisit the independence and reporting-line arrangement first, since a program that grows or reorganizes around the audit function is the one most likely to quietly compromise the arrangement Internal Audit Charter and Scope Definition established without anyone deciding to. Feed a revision into the schedule and finding-criteria content those sibling activities consume rather than letting the updated charter stand as an isolated document nobody re-reads.

#### CO-3.2 External Audit Coordination

- **Description:** An audit notice arrives with a deadline already attached, and a program that begins organizing at that point argues its own scope from the back foot. Establish the intake path by which an external audit request or notification reaches a named position and is triaged for its requesting body, authority, scope, and deadline, run the response through a single coordination point that assembles the requested artifacts from evidence the program already holds and reviews them for release, and carry each finding the auditor issues through to a recorded closure on the auditor's books as well as the program's. Draw from the existing evidence repository and the existing registers throughout rather than standing up a parallel set for the engagement.
- **NIST Control Mapping:** None
  - **Declined:** no SP 800-53 Rev 5 control takes as its subject the receipt of, and response to, an audit that an external body conducts upon the program. The catalog's assessment apparatus describes assessments the organization arranges of its own systems and results it chooses to consume, and an engagement the program does not commission, cannot scope, and answers on someone else's schedule is the mirror image of that. CA-2(3) was the closest call and is declined twice over: its subject is leveraging the results of an assessment performed by an external organization in place of assessing a control oneself, which runs in the opposite direction from this outcome, the program there being the consumer of somebody else's assessment rather than its subject, and it is claimed full at the sibling Control Assessment Scheduling, whose Assessor Assignment and Coordination settles the acceptance requirements a leveraged result must meet, so a full claim is not available to be split in any case. CA-2(1) and CA-7(1) are held full at that same outcome and CA-2(2) and CA-7(5) full at the sibling Annual Security Review, none of which is reopened, and CA-2 at the base is split four ways across the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and those two siblings, no element of it describing this outcome regardless, since nothing is assessed here. The AU family is not reached for, on the same reasoning the sibling Internal Audit Program records: an audit record is not an audit engagement, and the family is held across the Operate pillar by Correlated Threat Detection and Analytics, SIEM Capabilities, Log Retention Strategy, and Audit Log Integrity Protection among others. PM-14 is the sibling Internal Audit Program's, its subject being the program's oversight of its own plans, and an external body's engagement is not a plan the program executes. SI-12 is not reopened for the response set: the sibling Compliance Evidence Collection and Retention operates the program's evidence repository and its retention rules, and this outcome draws a dated subset from it for a specific request, which is the same draw-rather-than-duplicate relationship the Authorization Management capability's Body of Evidence (BOE) Compilation records for the authorization package, the boundary against that outcome being audience and instrument rather than activity, BOE Compilation assembling the authorization package for the AO under the process JSIG and the RMF define while this outcome answers a body outside that process, an inspector general, a service audit agency, a customer's assessment team, or a certification body, whose request arrives with no predefined package structure and often no prior relationship. SR-8 is not reached for either, the Third-Party and Supply Chain Governance capability's Contract Security Requirements holding it full for agreements with supply chain entities covering notification of compromises and of assessment or audit results, which is the program receiving audit results from a supplier, and the same boundary separating this outcome from the right-to-audit clause that capability's Standard Security Clause Library maintains and from the assessments its Vendor Security Risk Assessment performs: those are audits the program conducts, and this outcome is audits the program undergoes. PM-6 is the sibling capability's Compliance Posture Dashboard's, and CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, which is why the findings activity below binds to items there. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Body of Evidence (BOE) Compilation and the sibling Regulatory Compliance Mapping each recorded, and the framework's own gap identification step, described in the Control Mapping Methodology, is where a program whose AO has tailored in an audit-response requirement from outside the catalog should record it.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** an external audit reaches whatever the requesting body's authority covers, without regard to how the evidence answering it happens to be hosted.
  - **Air-Gapped/Isolated:** carried with the exception that evidence held in the isolated enclave has to be extracted and reviewed by hand before it can leave, which the packaging activity records.
- **Affected Components:**
  - **Backup/Archive Repository:** the evidence repository a response set is drawn from rather than duplicated for. What this outcome touches is the evidence and its release path rather than the surfaces the audit asks about, each of which is already represented by the outcome whose evidence answers the question, and CI/CD Pipeline is accordingly not carried, unlike the sibling Compliance Evidence Collection and Retention, no activity here receiving anything on a feed.
  - **First-Party/Custom Application Code:** the interface through which the response is assembled, reviewed for releasability, and furnished.
  - **Virtual Machine/Server, Serverless/Platform Service:** the hosting behind the repository and that interface, wherever the program runs them.
- **Security Impact:** Moderate, because every artifact the response contains exists and is rated elsewhere, but an uncoordinated response carries two consequences nothing else compensates for: a deadline missed or a scope conceded that turns an answerable question into a finding, and material leaving the program without a releasability review, which is a disclosure the program cannot retract once it has been made.

##### CO-3.2.1 External Audit Request/Notification Intake Process

- **Description:** Establish the intake path by which an external audit request or notification reaches a named position, recording for each one the requesting body, the authority it audits under, the scope and period it covers, and the response deadline it carries.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** Recording the authority is what makes the rest of the response answerable, since the scope a requesting body is entitled to reach is settled by the instrument it audits under, a statute, a contract clause the sibling Regulatory Compliance Mapping's register already carries, or an interconnection agreement held by the Authorization Management capability's System Interconnection Agreements (ISA/MOU/MOA), and a request exceeding that instrument is negotiated before it is answered rather than after.

  Route intake to a named position rather than to an inbox, because an audit notice that arrives at a program manager, a contracts officer, and an ISSM simultaneously produces three partial responses and no record of which one the auditor received. Triage on arrival is worth the small effort it costs: an engagement scoped to a single control family and one scoped to the whole boundary need different amounts of the program's calendar, and that difference is negotiable only at the beginning.

##### CO-3.2.2 Audit Evidence Packaging and Response Coordination

- **Description:** Coordinate the response through a single point that assembles the requested artifacts from the program's evidence repository, reviews each one for classification, marking, and releasability before it leaves the program, and records what was furnished to whom on what date.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Assemble from the sibling Compliance Evidence Collection and Retention's repository rather than asking each artifact's author for a fresh copy, on the reasoning the Authorization Management capability's BOE Artifact Inventory and Collection records for its own package: a set gathered a second time produces two versions with two dates and no way to say which one the auditor was shown.

  The releasability review is the step that cannot be skipped under deadline pressure, because an artifact correct for internal use may carry markings, third-party proprietary content, or aggregation sensitivity that changes what it is once it leaves the program, and an aggregate response is routinely more sensitive than any single document inside it. Keep the furnished record complete enough to reproduce the response later, since the auditor's finding will be written against what they received and a program holding only its current artifacts cannot reconstruct that.

  Evidence held in the isolated enclave is extracted and reviewed by hand rather than pulled from the repository over a connection that does not exist, which is the exception the outcome records, and the extraction has to be planned into the response window rather than discovered inside it.

##### CO-3.2.3 External Audit Findings Tracking and Closure

- **Description:** Track each finding the external body issues through the program's own registers to a recorded closure, furnishing whatever evidence of closure the auditor requires and confirming the finding is retired on the auditor's record rather than only on the program's.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** An external finding enters the same machinery as every other, an item on the Risk domain's Plan of Action and Milestones (POA&M) where the program intends to remediate and an entry on its Risk Register and Tracking where it intends to carry the exposure, with acceptance running through the Risk domain's Risk Acceptance Process rather than being decided by whoever coordinated the response.

  The closure that counts is the auditor's, which is the difference between this activity and its internal counterpart: a finding the program considers fixed and the auditor has not retired stays open on the record the next engagement starts from, and reappears there as a repeat finding, which most external bodies weight far more heavily than the original. Answer a finding the program disputes through the requesting body's own reconsideration path and record the dispute as the disposition, since a finding neither closed nor contested defaults to accepted.

  Carry the source instrument on each item so the population stays separable inside the shared registers, the arrangement the sibling capability's Requirement-to-Control Mapping and Gap Analysis uses for the same reason.

### CO-4 Privacy Compliance

Privacy Compliance is the layer at which the program settles what it is permitted to do with personal information and who answers for that determination. The technical privacy work is built and rated elsewhere: the Artificial Intelligence domain's Privacy Requirements Definition, Training Data Privacy Controls, Inference-Time PII Handling, and Privacy-Attack Testing hold the model estate's, and the Data domain's Data Discovery, Labeling, and Classification and Data Minimization Requirement Definition hold the classification and minimization determinations the whole program runs on. What none of them supplies is a standing privacy function with a named official behind it and an assessment performed before a new system is built or a new collection begins, which is what this capability adds and what an assessor asks for first when the boundary contains personal information.

#### CO-4.1 Privacy Program Management

- **Description:** A privacy obligation with no standing owner is discharged by whoever happens to notice it, which for most programs means nobody until an inquiry arrives. Establish the privacy program: charter it and issue the privacy policy and procedures governing how the program collects, uses, retains, discloses, and disposes of personal information, appoint the official accountable for that position along with the data stewards who carry it into each system, and maintain the inventory of systems, applications, and projects that process personally identifiable information. Review the whole of it on a cadence, since a privacy position decays through changes in what the program collects rather than through anything a control assessment would flag. This outcome and the capability around it are conditioned on the program processing personally identifiable information at all, which under JSIG is settled by whether the AO tailored the PT family and RA-8 in; where none is processed, these activities are tailored out rather than carried at a lower tier.
- **NIST Control Mapping:**
  - **PT-1 (full):** claimed here by a prior reservation made twice and made unusually. Security Governance Structure's Security Policy Framework holds the policy tier of fifteen other families and defers each family's procedures to a named plan-type deliverable, and PT-1 is the single family it declined outright, recording that the control is left to this capability's Privacy Program Charter and Policy Development "whose subject is the privacy policy itself rather than the hierarchy it sits in." The Governance domain's Responsible AI Policy and Principles restated the same reservation by name when explaining why a responsible AI policy does not compete with the general privacy policy. Because no policy tier is held elsewhere, the claim is full rather than partial, and all three of the control's clauses land inside this outcome: the policy and its implementing procedures at the charter activity, the official designated to manage their development, documentation, and dissemination at the roles activity, and the review and update of both at the periodic review activity. PT-1 has no enhancements in SP 800-53 Rev 5, as is true of every policy-and-procedures control. The privacy policy nonetheless takes a place in the document structure Security Policy Framework defines and is approved, versioned, and reissued through Policy and Awareness's Policy Lifecycle Management rather than through a workflow of its own, which is what that outcome's declination left open rather than what it foreclosed.
  - **PM-18 (full):** the framework's first citation of the control, whose subject is the privacy program plan and which is the privacy counterpart of PM-1 clause for clause: the structure of the program and the resources committed to it, an overview of the requirements it answers to and of the privacy controls in place or planned against them, the role of the senior privacy official together with the identification and assignment of other privacy roles, management commitment and coordination among organizational entities, approval by a senior official accountable for the privacy risk being incurred, and periodic review and update. The boundary against PT-1 is subject rather than activity, and it is the same one Security Policy Framework draws between PM-1 and the family policy tier it issues: PT-1's subject is the policy that binds what people may do with personal information, and PM-18's is the plan describing the program that issues, resources, and staffs it. PM-18 has no enhancements in Rev 5.
  - **PM-19 (full):** likewise a first citation, for the appointment of the official with the authority, accountability, and resources to run the privacy program. Its operative verb is appoint, which is the verb Security Governance Structure's ISSO/ISSM Appointment Letters identified in PM-2 and split away from Security Roles and Responsibilities on, but that split is not repeated here because the framework carries no separate privacy appointment outcome: definition, assignment, and conferral all fall to one activity. Where the program issues the privacy official's designation as a formal letter, it is filed and tracked in that outcome's register rather than in a second register maintained here, which supports its record without opening a second claim on PM-2. PM-19 has no enhancements in Rev 5.
  - **PM-5(1) (full):** claimed by prior reservation. The AI/ML Governance capability's AI/ML Use Case Inventory holds PM-5 partial for the AI/ML portion of the system inventory, treats the program's full system inventory beyond that slice as a deliberate scope decision rather than an open gap, and states that the enhancement's subject, an inventory of the systems, applications, and projects that process personally identifiable information, belongs to this outcome. The register is established by the charter activity, populated through the sibling Privacy Impact Assessments (PIA)'s PIA Trigger Criteria and Intake Process, since a system tripping the PIA trigger is by definition one that processes personal information, and updated at the defined frequency by the review activity. The base PM-5 is not reopened.
  - **AT-3(5) (full):** also claimed by prior reservation. Policy and Awareness's Security Awareness and Training Program holds AT-3 full and records that AT-3(5) is left here, this outcome determining the personnel who process personally identifiable information and the content their instruction requires while the instruction itself is delivered as curriculum under that capability's Role-Based Specialized Training rather than as a parallel training program. This is the arrangement Third-Party and Supply Chain Governance's Hardware and Firmware Provenance Verification records for SR-11(1) and cites this outcome as the pattern for. Neither AT-2 nor the AT-3 base is reopened.
  - **PM-22 (full):** closes a gap two prior passages of this outcome left open. The control's subject is a process for an individual, or the data steward holding a record on their behalf, to have inaccurate personally identifiable information corrected or amended, together with the mechanism that carries an approved correction into the authoritative system of record and every downstream system or recipient that received the uncorrected value. Both clauses are one activity's work rather than two, the sibling PII Accuracy and Correction Request Handling running the request-and-adjudication path the first clause requires and the propagation the second requires, and reading the recipients to notify from the register the charter activity establishes rather than reconstructing them at request time. The claim is full because PM-22 has no enhancements in SP 800-53 Rev 5 and no other outcome in the framework performs either clause; the Data domain's classification and minimization determinations bound what is collected and retained but do not correct a value once it is found wrong. The claim is disjoint from PM-19's designation of the privacy official and from the charter's inventory, both of which the new activity consumes rather than duplicates: the official adjudicates a correction the data steward disputes, and the inventory tells the activity which systems hold the record, but neither existing activity runs the correction itself.
  - **Declined:** five further privacy controls in the PM family were examined and none is claimed, because this outcome has no activity performing them and the framework's discipline is to record a residual rather than absorb it. PM-20's subject is a public-facing central resource webpage through which the public reaches the privacy program, an obligation that runs to the department rather than to a program operating under JSIG and that a closed boundary has no means of discharging. PM-21, PM-26, and PM-27, respectively an accounting of disclosures, complaint intake and redress, and privacy reporting to oversight bodies, are each a department- or agency-level Privacy Act obligation that runs beyond a single program's closed JSIG accreditation boundary in the same way PM-20's does, and each is declared outside FSSDF scope for that reason rather than carried as an open gap; PM-21's accounting of disclosures in particular sits on the same Privacy Act System of Records boundary this outcome leaves unclaimed under PT-6. PM-24 applies only where the program conducts a computer matching program under PT-8, which nothing in the framework establishes, and PM-23 is not claimed because no data governance body is chartered anywhere in the framework, the Data domain's Data Management Plan (DMP) consolidating those determinations into a document rather than into a standing body. PM-25 is left to the Data domain's Data Minimization Requirement Definition, which holds SI-12(2) for minimizing personal information in test, training, and research data and is stated there to be the framework's single holder of the minimization determination; a second claim on the same subject from a different family would put two owners on one decision. The rest of the PT family is likewise unclaimed, PT-4's consent, PT-5's privacy notice, PT-6's system of records notice, PT-7's specific categories, and PT-8's matching requirements each describing an instrument no outcome in the framework issues; PT-5 in particular was already examined and declined by the Artificial Intelligence domain's Model Card Generation, and the position taken there holds here.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** a privacy obligation attaches to the program rather than to a hosting choice, so the charter, the policy, the appointments, and the inventory are the same work in every enterprise environment the program runs in.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed specifically because these hold the records most reliably absent from a privacy inventory, the operator and badge data an isolated enclave keeps locally and the imagery and telemetry a control system accumulates.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API:** every enterprise component class is listed because the inventory the charter activity maintains has to reach wherever personal information is held, moved, presented, or derived, and the policy binds all of it equally.
  - **AI/ML System:** the model estate sits on the same inventory and under the same policy, even though the technical privacy controls over training data and inference are built and separately rated by the Artificial Intelligence domain.
  - **OT/ICS Device:** the imagery, badge, and operator records a control system accumulates are the holdings nobody thinks of as records, which is exactly why they go missing from a privacy inventory that is not deliberately scoped to include them.
- **Security Impact:** Moderate. The PM and PT families are not allocated to the Low, Moderate, or High baselines in SP 800-53 Rev 5, and the technical protections over personal information are built and separately rated by the Data and Artificial Intelligence domains, so what goes uncompensated without this outcome is accountability and visibility rather than enforcement, a program with no named privacy owner and no list of what processes personal information.

##### CO-4.1.1 Privacy Program Charter and Policy Development

- **Description:** Charter the privacy program and author the privacy policy and its implementing procedures, fixing how the program collects, uses, retains, discloses, and disposes of personal information, what structure and resources the program is given, which requirements it answers to, which senior official approves it, and that a standing inventory of systems processing personally identifiable information is maintained under it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PT-1 (full) policy and procedures clause and the substance of its PM-18 (full) mapping, establishes the register the PM-5(1) (full) claim rests on, and states the instruction content that AT-3(5) (full) requires of the personnel the next activity names.

  Write the procedures alongside the policy rather than after it, because a privacy policy stating that collection must be authorized and minimized, with nothing saying who decides and against what, is the document most reliably cited in a finding and least reliably followed. Draft with counsel and the mission owners rather than inside the security organization, since almost every clause constrains what the mission may collect rather than how a system is engineered, and a privacy policy the mission reads as advisory is one the mission will route around.

  The document sits outside the family hierarchy Security Policy Framework issues, which is why that outcome declined PT-1 entirely, but it is versioned, approved, and republished through Policy Lifecycle Management like every other program policy, and a bounded departure from it is granted through Policy Exception Management rather than by informal agreement.

##### CO-4.1.2 Privacy Roles and Responsibilities Definition

- **Description:** Appoint the official accountable for the program's privacy position, with the authority and resources to carry it, name the data steward responsible for each system that processes personal information, and identify the personnel whose work involves that processing so their required instruction can be scoped.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-19 (full) mapping, the designation clause of its PT-1 (full) mapping, the roles clause of its PM-18 (full) mapping, and the personnel determination behind AT-3(5) (full). Authority and resources are the operative words in PM-19 and the ones an appointment most often lacks: an official who cannot question a mission owner's collection, or who holds the title alongside a full engineering workload, produces a privacy position on paper and none in practice.

  Data stewards are where the program layer actually reaches the system layer, and binding one to each system on the personally identifiable information inventory is what makes an assessment answerable by somebody other than the privacy official. Bind to positions rather than to individuals and reconcile against Security Governance Structure's Role Assignment and RACI/Responsibility-Matrix Documentation rather than keeping a second matrix, on the reasoning that outcome records; where the designation is issued as a formal letter, it is filed in ISSO/ISSM Appointment Letters' register.

  The recurring cost figure is the staffing commitment rather than tooling, and it is the line most often deleted in favor of collateral duty, which is the decision that makes the rest of this capability nominal.

##### CO-4.1.3 PII Accuracy and Correction Request Handling

- **Description:** Establish a process for an individual or the data steward acting on their behalf to request correction or amendment of inaccurate personally identifiable information, and propagate an approved correction into the authoritative system of record and to every downstream system or recipient the personally identifiable information inventory shows received the uncorrected value.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-22 (full) mapping. Read the systems to notify from the personally identifiable information inventory the charter activity establishes rather than reconstructing a recipient list at request time, since the inventory is already the record of everywhere a given data element is known to live.

  Route a correction the data steward disputes, or one that touches a system outside the steward's own authority to change, to the privacy official named under Privacy Roles and Responsibilities Definition for adjudication, on the same designated-authority reasoning that outcome applies to every other privacy determination it does not resolve at the system level. Log the request, the disposition, and the systems notified even where the request is declined, since a correction process with no record of its own declines is indistinguishable from one that grants every request without review.

  This activity does not reopen the sibling Privacy Impact Assessments (PIA) outcome's determinations of authority, purpose, or retention; correcting a value the program is authorized to hold is a different act from assessing whether the program should hold it at all, and a correction request that surfaces a question about the latter is routed to that outcome's PIA Trigger Criteria and Intake Process instead of resolved here.

##### CO-4.1.4 Privacy Program Periodic Review

- **Description:** Review the charter, the privacy policy and procedures, the role and steward assignments, and the personally identifiable information inventory on the program's defined cadence and after any change in what the program collects or the authority it collects under, correcting whatever no longer matches how the program operates.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the review and update clauses of the outcome's PT-1 (full) and PM-18 (full) mappings and the defined-frequency update element of its PM-5(1) (full) mapping.

  The finding worth designing the review around is a system sitting on the inventory whose assessment is older than the processing it now performs, which routes to the sibling PIA Periodic Review/Reassessment on System Change rather than being corrected inside this review. The boundary against the sibling capability's Internal Audit Program is the one that outcome states from its side: an audit asks whether the privacy procedures written here are the procedures people follow, and this review asks whether they are still the right ones, and the two fail independently.

  A gap the review cannot close by reassignment, most often an unfunded steward position, goes to the Risk domain's Risk Register and Tracking rather than being left open in the inventory, and an exposure the program elects to carry is accepted through its Risk Acceptance Process so that it inherits an expiration date.

#### CO-4.2 Privacy Impact Assessments (PIA)

- **Description:** Personal information enters a program through a collection nobody flagged far more often than through a system somebody assessed. Define the criteria that oblige a privacy impact assessment, run it before the system is developed or procured and before the collection begins, and record in it the authority the processing rests on, the purposes it is limited to, what is collected and from where, how it is used, shared, retained, and disposed of, and the risks the design carries with the mitigation chosen against each. Reassess when the processing changes rather than when the calendar turns, since what invalidates an assessment is a new data element, a new recipient, or a new purpose rather than the passage of time. Completed assessments are retained through the sibling capability's Compliance Evidence Collection and Retention and travel into the authorization package as Body of Evidence (BOE) Compilation artifacts, with their determinations reflected in the System Security Plan (SSP) rather than restated there.
- **NIST Control Mapping:**
  - **RA-8 (partial):** claimed for the population the control's own text describes and this capability is named for: an assessment conducted before information technology processing personally identifiable information is developed or procured, and before a new collection of such information is initiated, across the program's non-ML systems and collections. This and the two PT claims below are second, disjoint-by-population slices of controls the Artificial Intelligence domain's Privacy Requirements Definition holds partial, and that outcome is named in each because the disjunction only holds if the two are read together. Privacy Requirements Definition holds the first slice, scoped by its own terms to what the program is permitted to do with personal information in an ML context, and the Artificial Intelligence domain's Privacy-Attack Testing declined to reopen the control and named that outcome as holding it for the privacy impact assessment; that reservation is honored rather than displaced, an ML use case's assessment continuing to run through the design-time path that domain's AI Use Case Intake and Onboarding feeds rather than through the intake built here. RA-8 has no enhancements in SP 800-53 Rev 5, which Privacy Requirements Definition records, so the base is the maximum available specificity and the population split has to be carried in this rationale rather than in the identifier.
  - **PT-2 (partial), PT-3 (partial):** claimed on the same population basis, for the determination and documentation of the authority under which the general population's personal information may be processed and of the purposes that processing is limited to, both of which are literal privacy impact assessment content rather than a separate exercise. Which clauses are and are not taken is worth stating precisely. PT-2a and PT-3a are held here. PT-2b and PT-3c, restricting processing to what is authorized and to purposes compatible with those identified, are enforcement rather than determination and run through the Data domain's Data Discovery, Labeling, and Classification and Attribute-Based Data and Application Access Enforcement (ABAC), which is the same reasoning Privacy Requirements Definition gave for citing both controls at the base rather than at their data-tagging and automation enhancements. PT-3d, monitoring changes in the processing of personally identifiable information and ensuring those changes conform to the requirements set for them, is held by the reassessment activity below and is the element that makes this claim more than a restatement of the ML one. The Governance domain's Responsible AI Policy and Principles recorded that PT-2, PT-3, and RA-8 are left to Privacy Requirements Definition, and that statement is not displaced either: it was made to explain why an AI ethics policy does not compete with a privacy determination, at a point when this capability was undefined, and what is taken here is only what that outcome's three partial claims left open.
  - **Declined:** PT-2(1), PT-2(2), PT-3(1), and PT-3(2) are not claimed, their data-tagging and automation subjects sitting on the enforcement side of the boundary the PT claims draw. PT-3b, describing the purposes in public privacy notices, is not claimed either: it is PT-5's subject, which the Artificial Intelligence domain's Model Card Generation examined and declined, and no outcome in the framework issues a privacy notice, so it is recorded as a gap under the Control Mapping Methodology's gap identification step. RA-3 is deliberately not reached for despite a privacy impact assessment being a risk assessment in form, both because RA-8 names the privacy assessment directly and is the more specific citation and because the control is already divided three ways by granularity across the Application and Artificial Intelligence domains' Deployment Risk Threshold Evaluation outcomes and the Governance domain's AI/ML Use Case Inventory. RA-2 is the Authorization Management capability's Security Categorization, whose information-type determinations bound this assessment rather than being produced by it. SI-12(1) and SI-12(2) are not reopened: the Data domain's Data Minimization Requirement Definition holds the minimization decision and its Data Retention and Disposition Schedule Definition the retention schedule, and an assessment records against both rather than issuing competing values.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the trigger, the assessment, and the reassessment attach to a system or a collection rather than to where it is hosted, so the same path runs across every enterprise environment the program fields into.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** retained on the basis Privacy Requirements Definition recorded for the same environments, a control system's or an isolated enclave's imagery, badge, and operator records carrying identifiable information as readily as an enterprise dataset and being the collections least likely to be flagged for assessment without an explicit trigger.
- **Affected Components:**
  - **Storage/Database, Application/API, Compute:** the surfaces the assessment reaches are those that hold, present, or derive personal information, which is where a collection is actually instantiated. Network Infrastructure is excluded for the converse reason, transport not being processing in the sense the assessment reaches.
  - **Directory/Platform Core Infrastructure, Identity Lifecycle and Governance:** the identity surface is cited at these sub-values rather than at the bare category, the directory entry and the proofing and enrollment record being where an identity platform actually holds personal information, while the authentication, workload-identity, and certificate functions built on it hold none of their own.
  - **Endpoint/Workstation:** locally held collections on user devices are processing in the sense the assessment reaches, and are a common source of the unassessed collection the trigger criteria exist to catch.
  - **AI/ML System:** cited because a system can carry both populations, an assessment reaching the non-ML processing around a model whose own privacy determination runs through Privacy Requirements Definition.
  - **Industrial Controller/SCADA:** the control-system surface is cited at this sub-value and is retained at all on the basis Privacy Requirements Definition recorded for the same environment, a control system's imagery, badge, and operator records carrying identifiable information as readily as an enterprise dataset.
- **Security Impact:** Moderate. RA-8 and the PT family are not allocated to the Low, Moderate, or High baselines in Rev 5, and the Data domain's classification, minimization, and retention determinations provide real compensating coverage over what is held, so what is uncompensated without this outcome is narrower and still material, a program processing personal information with no written finding of the authority it does so under and no record of the purposes it is bound to.

##### CO-4.2.1 PIA Trigger Criteria and Intake Process

- **Description:** Define the criteria that oblige an assessment, covering the development or procurement of any system that will process personal information and the initiation of any new collection of it, and establish the intake path that routes a triggered assessment to the privacy official and registers the system on the personally identifiable information inventory.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the trigger element of the outcome's RA-8 (partial) mapping and is what populates the register the sibling Privacy Program Management holds under PM-5(1) (full).

  Write the trigger against the collection and not only against the system, because the collection that goes unassessed is almost always one added to a system already fielded and already assessed: a new field on a form, a new feed from a partner, a new log recording who did what. Wire it into paths teams already travel rather than relying on self-report, since the Application domain's Application Intake and Onboarding and the Artificial Intelligence domain's AI Use Case Intake and Onboarding both already collect a declared data profile, and the Device and Infrastructure domain's Asset Lifecycle Change Control performs a pre-change impact analysis that surfaces exactly this kind of change.

  A use case arriving from the ML path routes to Privacy Requirements Definition instead, which is the population boundary the outcome records, and an intake that quietly absorbs it produces two assessments of one system that will disagree within a year.

##### CO-4.2.2 PIA Execution and Documentation

- **Description:** Conduct the assessment before the system is developed or procured and before the collection begins, documenting the authority the processing rests on, the purposes it is limited to, the personal information collected and its sources, how it is used, shared, retained, and disposed of, and the privacy risks identified with the mitigation selected against each.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PT-2 (partial) and PT-3 (partial) mappings and the substance of its RA-8 (partial) mapping. Before is the whole of the control's value, since an assessment run after fielding documents a decision rather than informing one, and every mitigation it identifies then arrives as a change request competing against a delivery schedule it will lose to. Get the authority finding in writing from counsel rather than inferring it from the fact that the program already holds the data, because possession is the weakest evidence of permission and the inference is the one an inquiry tests first.

  Retention periods and minimization limits are read from the Data domain's Data Management Plan (DMP) and Data Minimization Requirement Definition rather than decided here, and a system needing a value neither supplies is a finding against those outcomes instead of a local exception.

  A risk the assessment identifies and the program elects not to mitigate is accepted through the Risk domain's Risk Acceptance Process so that it inherits an expiration date, and one it intends to mitigate opens an item on its Plan of Action and Milestones (POA&M) rather than remaining a paragraph in an assessment nobody reopens.

##### CO-4.2.3 PIA Periodic Review/Reassessment on System Change

- **Description:** Reassess an existing assessment whenever the system takes on a new data element, a new source, a new recipient, a new purpose, or a changed retention period, and work the assessed population on the program's cadence so that no assessment omits processing the system has started or describes processing it has stopped.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries PT-3d, the monitoring of changes in the processing of personally identifiable information, together with the update dimension of the outcome's RA-8 (partial) mapping.

  The change that invalidates an assessment rarely announces itself as a privacy change: a new recipient is agreed as a data-sharing decision, a longer retention is taken as a storage decision, and a new field is added as a product decision, none of which reaches the privacy official by any route the program has not deliberately built. The most reliable single source of those triggers is the security impact analysis the Device and Infrastructure domain's Change Risk Assessment performs before a change is implemented, which is the connection the Authorization Management capability's SSP Periodic Review and Revision makes for the same reason, and a program that wires the two has assessments staying current without anyone auditing them for currency.

  A change of purpose that no longer fits the original authority is not an update, and treating it as one is the failure this activity exists to prevent: it returns through the sibling PIA Trigger Criteria and Intake Process as a new determination rather than being amended into an assessment whose finding no longer supports it.
