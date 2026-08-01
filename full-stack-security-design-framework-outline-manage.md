Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Manage

Manage covers the mission assurance functions that hold the security program accountable and keep it improving rather than static. Where Protect builds defenses and Operate runs them, Manage governs both, establishing who decides what an acceptable posture is and how that decision is documented and defended. The pillar is organized into three domains. Governance defines the policies, roles, third-party and AI/ML oversight, and authorization artifacts that give the program its structure. Risk analyzes threats and vulnerabilities, records and prioritizes findings, and drives remediation to a resourced conclusion. Compliance collects evidence, monitors control effectiveness, and demonstrates that requirements continue to be met over time. Together these domains translate the PMO ISSE's JSIG-derived, AO-scoped requirements into an oversight structure that the Protect and Operate pillars can be held against.

## Governance

Governance establishes the policies, organizational structures, and authorization artifacts that determine how the security program is designed and who is accountable for its decisions. It makes the technical choices in Protect and Operate traceable to a named authority rather than to implicit engineering convention. The domain spans five areas of scope. The security governance structure and policy and awareness capabilities define the policy hierarchy, roles and responsibilities, steering committee, and training that set expectations across the program. Third-party and supply chain governance extends that oversight to vendors and the software and hardware supply chain, including the supply chain risk management plan, and AI/ML governance adds a dedicated approval layer for machine learning use cases, responsible AI principles, and a governance review board. Authorization management carries the program toward an Authorization to Operate, producing the Security Architecture and Design Document, the Security Implementation Plan, the System Security Plan, categorization, traceability matrix, and Body of Evidence that an AO adjudicates. These capabilities fit together as one accountable line from policy through authorization.

### Security Governance Structure

Security Governance Structure is where the program's authority is constituted rather than exercised. It establishes the tiered policy hierarchy that the family-level policy citations made throughout the Protect and Operate pillars resolve to, the security roles the program staffs and the letters that formally confer them, the governing body that adjudicates decisions no engineering team can settle on its own, and the zero trust maturity baseline and roadmap against which the Protect pillar's architecture is measured. Nothing in it is a technical control: what it produces is the authority under which the technical controls elsewhere are selected, resourced, and enforced. It is placed first in the domain because an assessor following any other outcome's mapping far enough arrives at a policy, a role, or a decision made here.

#### Security Policy Framework

- **Description:** A control citation that defers to the program's overarching policy is worth exactly as much as the document behind it. Establish the tiered policy, standard, and procedure structure that governs security documentation for the program, map each policy in that structure to the JSIG-tailored control families it satisfies, and define the taxonomy and scope statements that fix which policy binds which system, enclave, and population. This is the top of the document tree every plan-type deliverable in the Protect and Operate pillars hangs beneath.
- **NIST Control Mapping:** PM-1 (partial), AC-1 (partial), AU-1 (partial), CA-1 (partial), CM-1 (partial), CP-1 (partial), IA-1 (partial), IR-1 (partial), MP-1 (partial), PL-1 (partial), RA-1 (partial), SA-1 (partial), SC-1 (partial), SI-1 (partial), SR-1 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** PM-1 is claimed partial for the organization-wide program plan's structure and its description of the program management and common controls in place, which the policy hierarchy and the control-family mapping below together produce. Its remaining clauses are split by design and tracked jointly: the identification and assignment of roles, responsibilities, and coordination among organizational entities is the sibling Security Roles and Responsibilities, and the periodic review, update, and protection of the plan belong to Policy and Awareness's Policy Lifecycle Management. The senior-official approval clause is retained inside this claim rather than opened as a separate one, since what the sibling Security Governance and Steering Committee supplies there is the forum in which the approval is exercised rather than a second slice of the control. PM-1 has no enhancements in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity, as is true of every policy-and-procedures control cited here. This outcome is the counterpart claim that the framework's plan-type deliverables have each been deferring to by name, and each pairing is disjoint by layer, the plan operationalizing its family's procedures while the family-level policy is issued here: AC-1 with the Identity domain's Account Management Plan (AMP), CM-1 with the Device and Infrastructure domain's Configuration Management Plan (CMP), RA-1 and SI-1 with that domain's Vulnerability and Patch Management Plan (VPMP), SC-1 with the Data domain's Key Management Plan (KMP), MP-1 with the Data domain's Media Protection Policy and Procedures, IR-1 with the Respond domain's Incident Response Plan (IRP), and CP-1 with the Recover domain's Contingency Plan (CP). Six further families are claimed here for the policy tier alone, with no procedures counterpart yet anywhere in the framework, and each residual is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes rather than treated as satisfied: AU-1's audit procedures await the Detect domain's still-bare SIEM Platform capability, CA-1's assessment procedures the Compliance domain's Continuous Monitoring Plan (ConMon) and Control Assessment Scheduling, PL-1's planning procedures the Authorization Management capability's System Security Plan (SSP), SA-1's acquisition procedures Third-Party and Supply Chain Governance's Contract Security Requirements, SR-1's supply chain procedures that capability's Supply Chain Risk Management Plan (SCRM), and IA-1's identity procedures the AMP, which claimed AC-1 without opening IA-1. Three policy controls are deliberately not claimed. PE-1 and PS-1 are the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual. PT-1 is left to the Compliance domain's Privacy Program Charter and Policy Development, whose subject is the privacy policy itself rather than the hierarchy it sits in. What is recorded here remains design intent: the policy documents this outcome produces become evidence only through the separately maintained JSIG traceability artifact and the SSP. All five deployment types and every component class are listed because a policy framework that names only the enterprise IT estate leaves the control-system enclave, the isolated enclave, and the model estate governed by nothing, which is the failure the scope and applicability activity exists to prevent. Security Impact is High on the baseline-compliance clause of the rating scale: every policy-and-procedures control cited here is drawn into every categorization tier's baseline.

##### Policy Framework Structure Definition

- **Description:** Define the tiered structure of the program's security documentation, fixing what a policy, a standard, and a procedure each are, which authority approves each tier, and how a document at one tier cites the tier above it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The distinction that pays downstream is the one between a standard and a procedure: a standard states a mandatory value the program is assessed against, whereas a procedure states the steps a person follows, and programs that blur the two bury assessable requirements inside step lists no assessor reads. Machine-enforceable policy is out of scope here and belongs to Policy and Awareness's Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable, which encodes decisions this structure holds rather than restructuring it.

##### Policy-to-Control Mapping

- **Description:** Map each policy and standard in the framework to the JSIG-tailored control families and controls it satisfies, and record the mapping so that a change to the tailored control set identifies the policies that must change with it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is what the outcome's family-level policy claims actually rest on, since a policy nobody has traced to a control family satisfies that family only by assertion. The mapping runs in the opposite direction from the framework's own NIST Control Mapping field: that field starts at an outcome and names the controls it addresses, while this one starts at the AO-tailored control set and asks which policy covers each family, so a family with no policy behind it surfaces as a gap rather than staying invisible. Its Event-Driven cadence is deliberate, the mapping being re-run when the AO retailors the control set or applies an overlay rather than on a calendar.

##### Policy Taxonomy and Scope/Applicability Definition

- **Description:** Classify every document in the framework under a defined taxonomy, and write the scope and applicability statement that names which systems, enclaves, environments, and personnel populations each policy binds.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Applicability statements are where a program's least conventional environments are either covered or quietly lost: one written around the enterprise IT estate leaves the control-system enclave and the air-gapped enclave governed by nothing, which is why both populations are named explicitly rather than left to a general clause. This activity is what makes the breadth recorded in the outcome's Deployment Type and Affected Components real rather than nominal.

#### Security Roles and Responsibilities

- **Description:** Security work that is everyone's responsibility is reliably no one's. Name the security functions the program requires, including the ISSO, ISSM, ISSE, and AO roles JSIG uses, state what each is accountable for and which decisions each may make on its own, and bind every named function to a specific position through a responsibility matrix that separates who performs the work from who approves it. Review the result on a cadence, since role structures decay through reorganization faster than any other governance artifact.
- **NIST Control Mapping:** PM-1 (partial), PM-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** PM-2 is claimed partial for the definitional and assignment half of the appointment obligation: this outcome establishes that a role exists, what it is accountable for, and which position holds it, while the sibling ISSO/ISSM Appointment Letters issues the instrument that actually confers it. Neither satisfies the control alone, so both are partial and tracked together, and PM-2 has no enhancements in SP 800-53 Rev 5. The role titles here are JSIG and DoW vocabulary rather than SP 800-53 vocabulary, and the mapping is to the control's roles and senior-official clauses rather than to any title match. PM-1 is claimed partial for the clause requiring the program plan to include the identification and assignment of roles, responsibilities, management commitment, and coordination among organizational entities, which the sibling Security Policy Framework's own PM-1 claim expressly left here. The designate-an-official clause each policy-and-procedures control carries is discharged through the assignment made here and the letter issued next door, which supports the Security Policy Framework's claims on those controls rather than opening a second set of claims on them. PS-2 is not claimed: position risk designation is the PSO's under JSIG, and what this outcome records is the clearance or qualification a role presumes rather than the designation itself. Every deployment type and component class is listed because accountability is assigned across whatever the program operates, and the surfaces most often left unowned are the control-system estate and the model estate, where the responsible position sits outside the security organization. Security Impact is High because an unassigned control has no implementer, and PM-2 applies at every categorization tier.

##### Role Definition for Security Functions

- **Description:** Define each security function the program requires, including the ISSO, ISSM, ISSE, and AO roles JSIG names, stating for each its accountabilities, its decision authority, and the clearance or qualification it presumes.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A definition earns its place by saying what the role decides, not by restating its title: the question a program has to answer is which of the ISSM and the ISSE signs off on a design change, and no control text settles it. Roles the PSO owns under JSIG, personnel and physical security among them, are named here as interfaces so the boundary is explicit, but they are defined by the PSO rather than in this document.

##### Role Assignment and RACI/Responsibility-Matrix Documentation

- **Description:** Bind every defined security function to a named position in a responsibility matrix that separates who performs each activity from who approves, is consulted on, and is informed of it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Bind to positions rather than to individuals wherever the program can, since a matrix built on names goes stale the first time someone changes jobs while one built on positions survives it, and the sibling ISSO/ISSM Appointment Letters is where the person currently filling a position is recorded. A cell in which the same party is both responsible and accountable for a security decision is what an assessor looks for, and resolving it at authoring time costs far less than resolving it at assessment time.

##### Roles and Responsibilities Periodic Review

- **Description:** Review the role definitions and the responsibility matrix on the program's defined cadence and after any reorganization, contract change, or boundary change, correcting assignments that no longer match how the program operates.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** The review's most useful finding is rarely a corrected name; it is an unowned activity, a responsibility that fell between two positions during a reorganization and stayed invisible until someone read the matrix against the current organization chart. A gap that cannot be closed by reassignment, typically because the position no longer exists and has not been refunded, goes to the Risk domain's risk register rather than being left open in the matrix.

#### ISSO/ISSM Appointment Letters

- **Description:** Formal conferral is what turns a defined role into an accountability someone has accepted in writing. Issue signed appointment letters naming the individual, the role, the systems and boundary the appointment covers, the authority conferred, and the effective date, and maintain a register of every letter in force. Reissue and terminate letters on personnel change so that the register and the responsibility matrix never disagree about who currently holds a role.
- **NIST Control Mapping:** PM-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** This outcome holds the second and disjoint slice of PM-2, and it carries an independent citation rather than being folded into the sibling Security Roles and Responsibilities as a supporting activity because the control's operative verb is appoint, which no amount of role definition discharges. The letter is the instrument that performs it, and the two slices divide cleanly by function: definition and assignment there, conferral and its currency here. PM-2's literal subject is a senior agency information security officer appointed at the organizational level, and where the program operates under such an official appointed above it, that letter is filed in this register rather than reissued; what the program itself confers under JSIG is the ISSM and ISSO appointment, which is the conferral claimed here. PM-2 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity. The designate-an-official clause the policy-and-procedures controls carry is discharged through these letters in support of the Security Policy Framework's claims on those controls, not as a second claim on them. Letters in force are part of the Body of Evidence (BOE) Compilation the Authorization Management capability assembles. Security Impact is Moderate rather than High because the accountability itself is established by the sibling outcome and is independently visible in the responsibility matrix, leaving this outcome's own contribution the currency and provability of the record; its activities are nonetheless Level 1, since an authorization package without current appointment letters will not be accepted, which is a statement about ATO necessity rather than about posture significance.

##### Appointment Letter Template Development

- **Description:** Develop the appointment letter template, fixing the fields every letter must carry: the individual, the role, the system or boundary the appointment covers, the authority conferred, the responsibilities accepted, the effective date, and the signatures of both the appointing official and the appointee.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Every letter inherits the template's defects, which makes this worth getting right once: a template that omits the covered boundary produces a file of letters unable to answer which system a given ISSO was appointed over, and that is the question an assessor actually asks. The appointee's own signature line is not decorative, since a letter the appointee never signed records an intent rather than an acceptance.

##### Appointment Letter Issuance and Tracking

- **Description:** Issue a signed letter for every security role the responsibility matrix assigns, and maintain a register recording each letter's holder, role, covered boundary, effective date, and current status.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the conferral half of the outcome's PM-2 (partial) mapping, and the register is what makes the appointments assessable as a set rather than as a drawer of individual documents. Reconcile it against the sibling Role Assignment and RACI/Responsibility-Matrix Documentation output rather than maintaining two independent lists of who holds what: the two disagreeing is the common failure, and the register governs on the question of who currently holds a role.

##### Appointment Letter Renewal/Update on Personnel Change

- **Description:** Reissue or terminate the affected letters whenever an appointee departs, changes position, or has their covered boundary or authority changed, and update the register within the period the program sets.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Termination matters as much as issuance and is the half programs skip: a lapsed letter left in force means the register asserts an accountability nobody holds. That is why a departure is worth wiring to this activity through the same personnel trigger the Identity domain's Deprovisioning-on-Termination Automation runs on, rather than discovering it at the next periodic review. Where a role would otherwise sit vacant, issue an interim appointment instead of leaving the position unfilled on paper.

#### Security Governance and Steering Committee

- **Description:** Decisions that cross team boundaries stall indefinitely when no body has the standing to settle them: a risk acceptance one program element wants and another objects to, or a control the delivery schedule cannot accommodate, sits unresolved until someone with authority adjudicates it. Charter a governance and steering committee with named membership, a stated decision authority, and a standing meeting cadence, hold it to a tracked record of every decision and action item it produces, and give leadership a posture view current enough that the committee is deciding against real numbers. This is the program's risk executive function in practice.
- **NIST Control Mapping:** PM-29 (partial), PM-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** PM-29 is claimed partial for establishing a risk executive function that views and analyzes risk from an organization-wide perspective and keeps risk management consistent across the program, which is what the charter, membership, and decision-authority activities produce. The appointment of a Senior Accountable Official for Risk Management that the control's other clause requires is made above the program at the organizational level and is recorded in the charter rather than performed here, so the claim stays partial; where the program does make it, the sibling ISSO/ISSM Appointment Letters supplies the instrument. PM-6 is claimed partial for the leadership-facing measures of performance the dashboard activity develops, monitors, and reports, scoped to the program-level view rather than to the registers behind it, with the Risk domain's Enterprise Risk Posture Dashboard and the Compliance domain's Compliance Posture Dashboard producing the feeder views whose own slices settle when those capabilities are populated. Neither PM-29 nor PM-6 has enhancements in SP 800-53 Rev 5. Three nearby controls are deliberately declined. PM-9 is the Risk domain's, produced by Risk Assessment Methodology and Risk Appetite and Tolerance Definition: this committee consumes the appetite and tolerance thresholds those outcomes set rather than setting them, and the acceptances it grants run through Risk Acceptance Process's authority tiers. PM-31 is the Compliance domain's Continuous Monitoring Plan (ConMon), whose reporting clause is discharged against that plan's own cadence; what is reported here is program posture to leadership, which PM-6 describes more precisely. CA-7 is not reopened, being held extensively across the Protect and Operate pillars for system-level continuous monitoring, and this outcome performs no assessment of its own. Every deployment type and component class is listed because the committee's remit is the program rather than any one surface, and the decisions most likely to reach it, an OT containment restriction or an isolated enclave's inability to host a required service, come from exactly the surfaces a narrower list would drop. Security Impact is Moderate: the committee changes how quickly and how defensibly decisions are made rather than closing a technical exposure, and a program without one still has the AO and the ISSM as decision authorities.

##### Committee Charter and Membership Definition

- **Description:** Charter the committee, stating its purpose, scope, standing membership by position, quorum, and its relationship to the AO, the ISSM, and the program's other decision forums.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Membership is stated by position on the same reasoning the sibling responsibility matrix records for role assignment. The charter's most load-bearing clause is the one stating what the committee cannot decide: a body that appears to hold authority the AO actually retains will produce decisions that later have to be unwound, and naming the reserved authorities explicitly costs one paragraph.

##### Meeting Cadence and Decision-Authority Definition

- **Description:** Set the committee's standing meeting cadence and the out-of-cycle escalation path, and define which decisions it makes itself, which it recommends to the AO, and what risk-level, cost, or schedule threshold moves a decision from one tier to the other.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the substance of the outcome's PM-29 (partial) mapping, since what makes a body a risk executive function rather than a status meeting is a defined authority to decide. Its thresholds align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a second, competing set, and where the two would disagree the risk tolerance statement governs. An escalation path that works between meetings is what keeps the cadence from becoming the program's critical path.

##### Governance Decision/Action Item Tracking

- **Description:** Record every committee decision and action item with its owner, due date, and current status, and carry open items forward to each subsequent meeting until they close.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** A decision that was made but never written down is indistinguishable at assessment time from a decision that was never made, and this record is what lets an ISSE point at the authority behind an architecture choice years after the meeting. Items that resolve into accepted risk are handed to the Risk domain's Risk Acceptance Documentation and Expiration Tracking rather than carried in the committee's log indefinitely, so that an acceptance inherits an expiration date instead of becoming permanent by inattention.

##### Security Program Metrics/Posture Dashboard for Leadership Reporting

- **Description:** Build the leadership-facing dashboard that reports the program's security posture measures, drawing its figures from the risk register, the POA&M, compliance status, and the Operate pillar's detection and response feeds rather than recomputing them.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** It is tagged Visualize as a dashboard that surfaces program posture in a consumable form, and it carries the outcome's PM-6 (partial) mapping, the measures of performance being what it develops, monitors, and reports. It aggregates rather than calculates: the Risk domain's Enterprise Risk Posture Dashboard and the Compliance domain's Compliance Posture Dashboard hold the register-level and control-level views, and reproducing their arithmetic here would give leadership two answers to the same question, which is the failure a decision-support view can least afford. It is Level 2 because PM-6's reporting obligation can be met by a periodic written report, with the dashboard form strengthening the committee's ability to decide against current rather than quarter-old figures.

#### Zero Trust Maturity Assessment and Roadmap

- **Description:** The Protect pillar is named for and built against the DoW zero trust strategy, and a program that has adopted that architecture without measuring itself against it holds an aspiration rather than a plan. Assess current maturity across the reference architecture's pillars, identify the distance between that assessment and the target level the program is required to reach, and sequence the closure work into a roadmap carrying owners, dependencies, and dates. Reassess on a cadence so the roadmap reflects capability actually delivered rather than capability once projected.
- **NIST Control Mapping:** None — see Supplemental Guidance
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** No SP 800-53 Rev 5 control describes maturity self-assessment against an external reference architecture or the development of a roadmap toward a target maturity level. Zero trust is a DoW strategic and architectural initiative this framework is grounded in (Section 7 of the introduction) rather than a control family, and the catalog's nearest neighbors were each considered and declined. PM-7 and PL-8 cover developing an enterprise architecture and the system's own security architecture, which is the Authorization Management capability's Security Architecture and Design Document (SADD), not an assessment of an existing estate against someone else's model. CA-2 covers assessing implemented controls against the tailored baseline, which is the Compliance domain's Control Assessment Scheduling and Annual Security Review, and a maturity tier is not a control assessment result. SA-8 is held by the Application domain's Security Requirements Definition and is not reopened for a single architectural property, on the reasoning the Data domain's Post-Quantum Cryptography Readiness recorded when it declined the same control. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped and recorded as strategy alignment work. Its value sits upstream of the control mapping rather than inside it: the gaps it produces become work in the Protect and Operate pillars' own outcomes, which do carry citations, and the roadmap is what tells the PMO ISSE which of those to sequence first. Cyber-Physical System (OT/ICS) and OT/ICS Device are excluded because the reference architecture's pillars assume an identity, device, and application posture a fielded controller does not present; the equivalent maturity work for that estate is the Network and Environment domain's IT/OT Zone and Conduit Segmentation (IEC 62443). ML Model/Artifact is excluded on the same basis, the model-serving path being assessed against the Machine Learning domain's own outcomes. Air-Gapped/Isolated is retained deliberately, since the reference architecture's assumption of continuously reachable, cloud-delivered policy decision services is exactly the assumption an isolated enclave breaks, and recording that as a scoped deviation is a more useful result there than a permanently unachievable target.

##### Zero Trust Maturity Self-Assessment

- **Description:** Assess the program's current maturity against each pillar of the DoW zero trust reference architecture, evidencing every rating from the Protect and Operate pillars' implemented outcomes rather than from opinion.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A rating sourced from the outcomes the program has actually implemented is defensible and one sourced from a workshop is not, so each pillar score should name the outcomes standing behind it. Ratings covering the isolated enclaves are recorded with the scoped deviation the outcome's guidance describes rather than scored against a capability the environment structurally cannot host, which keeps a legitimate architectural constraint from reading as neglect.

##### Target-Level Gap Identification and Roadmap Development

- **Description:** Compare the current maturity assessment against the target level the program is required to reach, and sequence each resulting gap into a roadmap entry with an owner, its dependencies, and a target date.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Express each gap as a named Protect or Operate pillar outcome that is missing or only partly implemented rather than as a score to be raised, so that the roadmap entry and the issue-tracker story it becomes are the same unit of work. A gap whose closure requires funding the program does not hold goes to the Risk domain's risk register as recorded exposure with a review date, rather than sitting on the roadmap as perpetually unstarted.

##### Roadmap Progress Tracking and Reassessment

- **Description:** Track roadmap entries to closure and re-run the maturity assessment on the program's defined cadence, updating the roadmap to reflect delivered capability and any revision to the target level.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Reassessment is what separates a roadmap from a one-time briefing slide: the target level itself moves as DoW guidance is revised, and a roadmap measured only against its original target will report success against a standard that no longer applies. Progress is reported to the sibling Security Governance and Steering Committee through its posture dashboard rather than through a separate reporting line into leadership.

### Policy and Awareness

Policy and Awareness puts the governance structure into circulation and keeps it current. Where the preceding capability constitutes the policy hierarchy, the roles, and the forum that decides, this one runs the machinery around them: the workflow that drafts, approves, publishes, and retires a policy document, the route by which a requirement that cannot be met is deviated from openly rather than quietly, the training that puts each policy in front of the population it binds, and the rules of behavior every user acknowledges before access is granted. Its outcomes are what make a policy a live obligation rather than an artifact filed for an assessor. One boundary is worth naming at the outset: an exception granted here is a bounded deviation from a written requirement, while the residual risk that deviation leaves is carried through the Risk domain's Risk Acceptance Process under that domain's tolerance thresholds.

#### Policy Lifecycle Management

- **Description:** Every policy the program issues has a date after which it describes a system that no longer exists. Establish the workflow that carries a security policy from draft through review and approval to publication, hold each document to a review cadence and to the event triggers that force an off-cycle revision, and retire or supersede documents so that only one version of a requirement is ever in force. Publish through a version-controlled repository every bound population can actually reach, and encode into machine-enforceable form the subset of policy statements a system can evaluate on its own.
- **NIST Control Mapping:** PM-1 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** PM-1 is claimed partial for the slice the sibling capability's Security Policy Framework expressly left here, the periodic review, update, and protection of the program's security policy: that outcome builds the hierarchy, this one keeps it current and controls the copies in circulation, and the two claims are disjoint and tracked jointly. PM-1 has no enhancements in SP 800-53 Rev 5, so the base citation is already the maximum available specificity. The review-and-update clause every policy-and-procedures control carries is discharged through the cadence set here in support of that outcome's claims on AC-1, AU-1, CA-1, CM-1, CP-1, IA-1, IR-1, MP-1, PL-1, RA-1, SA-1, SC-1, SI-1, and SR-1, rather than opening a second set of fifteen claims on them, on the same reasoning Security Roles and Responsibilities applied to the designate-an-official clause. Three nearby controls are deliberately declined. SI-12 is not claimed for the repository, retention of the program's records belonging to the Compliance domain's Compliance Evidence Collection and Retention. CM-3 is not reopened for the approval workflow, its subject being changes to the system rather than to the documents that govern it. No SP 800-53 Rev 5 control describes the authoring of machine-enforceable policy, so Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable carries no citation of its own: the enforcement points that consume an encoded rule keep their own mappings, among them the Application domain's pipeline gates and the Network and Environment domain's Network Policy Verification, and what is added here is a single authoritative expression of the rule rather than a second enforcement mechanism. That activity is also narrower in applicability than the outcome as a whole, since a fielded controller presents no policy engine to evaluate a rule; the outcome-level Deployment Type is the union across its activities, and the other four apply in every environment listed. Security Impact is High on the baseline-compliance clause of the rating scale, PM-1 being drawn into every categorization tier's baseline, and because a policy tier nobody has revised undermines every family-level claim resting on it.

##### Policy Drafting/Authoring Workflow

- **Description:** Define the workflow by which a new or revised security policy is drafted, naming the author, the required contributors, the template each tier uses, and the coordination a draft completes before it enters formal review.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The template is what makes the workflow cheap to run: a drafting process that leaves structure to the author produces a policy set in which no two documents state their scope, their applicability, or their enforcement consequence the same way, and an assessor reads all of them. Draft against the tier definitions the sibling capability's Policy Framework Structure Definition fixes rather than deciding at authoring time whether a document is a policy, a standard, or a procedure.

##### Policy Review and Approval Cadence

- **Description:** Set the review cadence each policy tier is held to and the event triggers that force an off-cycle revision, and fix the approval authority that must sign a document at each tier before it takes effect.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review-and-update half of the outcome's PM-1 (partial) mapping, and it is the half an assessor tests directly by asking when a named policy was last reviewed and by whom. The event triggers matter more than the calendar: a boundary change, a re-categorization, an AO retailoring of the control set, or a serious incident each invalidate policy content faster than an annual cycle will catch it, so name those triggers explicitly rather than relying on the anniversary. Approval runs to the authority the sibling capability's structure definition assigns to that tier rather than to whoever is available to sign.

##### Policy Retirement/Supersession Process

- **Description:** Establish how a policy is retired or superseded, requiring the superseding document to name what it replaces, the retired version to be withdrawn from circulation, and an archived copy to be retained for the period the program sets.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** Two versions of the same requirement in force at once is the failure this prevents, and it is more common than an absent policy because retirement is nobody's deliverable. Withdrawal has to reach the places users actually read, the shared drives and wiki pages a superseded copy tends to survive on, rather than only the authoritative repository. Retaining the archived version is what later lets the program show which rule was in force on the date an event occurred, which is the question an investigation or an adverse action turns on.

##### Policy Publication and Version Control

- **Description:** Publish approved policies to a version-controlled, access-controlled repository every bound population can reach, recording each document's version, effective date, approving authority, and change history.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the protection half of the outcome's PM-1 (partial) mapping, the control requiring the plan be protected from unauthorized disclosure and modification, which is a question of who may publish rather than of who may read. Reachability is the design constraint an enterprise repository usually fails: a policy published only to a network an isolated enclave or a control-system operator cannot reach binds a population with no way to read it, so each enclave needs its own distribution path and a means of showing that the copy it holds is current.

##### Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable

- **Description:** Express the subset of policy statements a system can evaluate, such as required configuration values, permitted regions, and mandatory tagging, as version-controlled code that enforcement points consume directly rather than as prose an engineer transcribes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Policy-as-code is a named automation-engineering practice, which is the basis for the Automate discipline here, and it carries no independent control citation for the reason the outcome's guidance sets out. The sibling capability's Policy Framework Structure Definition records the relationship from the other side, that this activity encodes decisions the policy structure holds rather than restructuring it, so every rule expressed here traces to an approved policy statement rather than originating in the codebase. Only a minority of policy is machine-enforceable, and a program that tries to encode judgment-bearing prose produces rules nobody trusts and everybody overrides; scope it to statements with a checkable value. Applicability is narrower than the outcome's Deployment Type suggests, since a fielded controller offers no policy engine to evaluate the rule, and the machine-enforceable slice of control-system policy is carried instead by the Network and Environment domain's IT/OT Zone and Conduit Segmentation (IEC 62443).

#### Policy Exception Management

- **Description:** A requirement that cannot be met is met on paper whenever the program offers no honest way to say otherwise. Open a route by which a system owner requests a bounded, time-limited deviation from a specific policy requirement, have each request assessed for the risk it creates and approved at an authority proportionate to that risk, and record every granted exception with its scope, its compensating measures, and the date it expires. Enforce those expirations and report on the population as a whole, since the shape of an exception register is the most direct evidence available of where the program's policy set and its operational reality disagree.
- **NIST Control Mapping:** None — see Supplemental Guidance
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** No SP 800-53 Rev 5 control takes exception or waiver management as its subject. The catalog treats a deviation as a clause inside the control being deviated from rather than as a process in its own right, and the nearest neighbors were each considered and declined. CA-5 and PM-4 are the tempting parallel and are the wrong one: both are the plan of action and milestones, reserved by name for the Risk domain's Plan of Action and Milestones (POA&M), a reservation the Application domain's STIG Risk Tracking records from the other side while holding the application-layer STIG finding register as CA-5 (partial). The distinction this framework relies on is between a proactive, approved, time-bound deviation from a written requirement, which is what is granted here, and reactive remediation planning for a control deficiency an assessment discovered, which is what a POA&M item is; an exception that reaches its expiration without the underlying requirement being met stops being a deviation and becomes a deficiency, and it is handed to the POA&M rather than renewed a third time. CM-6 carries the catalog's closest language in its clause on identifying, documenting, and approving deviations from established configuration settings, but its subject is configuration values and it is held for that scope by the Identity domain's Identity Platform Protection and the Application domain's ASD STIG Compliance; a configuration deviation approved under those claims is recorded in this register rather than re-claimed here. PM-9 is not reopened, the risk management strategy belonging to the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition. The boundary the PMO ISSE will need most often is the one against Risk Acceptance Process, annotated on that outcome from its own side: an exception is the deviation from a requirement, a risk acceptance is the decision to carry the residual risk that deviation leaves, and a request whose residual exceeds the program's tolerance is escalated there for an authority-tiered acceptance rather than granted here. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning the sibling capability's Zero Trust Maturity Assessment and Roadmap recorded when it did the same. Its value to the control mapping is indirect and real: a well-kept exception register is the fastest way to find the controls whose implementation statements in the SSP no longer describe what is deployed. All five deployment types and every component class are listed because a deviation can be requested against any requirement in the tailored set, and the requests most likely to arrive come from the control-system and isolated enclaves, where a required control frequently has no implementable form. Security Impact is Moderate: the outcome closes no technical exposure of its own, but without it the deviations still happen and simply become invisible, which is the condition it exists to prevent.

##### Exception Request and Risk-Based Approval Workflow

- **Description:** Define the exception intake, requiring each request to cite the specific policy requirement being deviated from along with its justification, scope, proposed compensating measures, and requested duration, and route it to an approval authority tiered by the risk the deviation creates.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Requiring a specific requirement rather than a general area is what keeps the register assessable, since an exception written against the hardening standard as a whole can never be checked for closure. The approval tiers align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a competing ladder, and a request whose residual risk exceeds the tolerance that alignment sets goes to Risk Acceptance Process instead of being approved at a lower tier. A duration is mandatory on every request: an exception granted with no expiry is a policy change made through the wrong instrument.

##### Exception Tracking and Expiration Enforcement

- **Description:** Maintain the register of granted exceptions with each entry's owner, scope, compensating measures, and expiration date, and act at expiry by requiring remediation, re-justification, or escalation rather than letting the entry lapse unnoticed.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Expiration enforcement is the substance of this activity, because an exception register without it is a list of permanent deviations that happen to have dates on them. Notify the owner and the approving authority ahead of expiry rather than at it, so the choice among remediation, re-justification, and escalation is made deliberately instead of by default. An exception renewed more than once is evidence that the requirement, the architecture, or the tailoring is wrong, and it belongs in front of the sibling capability's Security Governance and Steering Committee rather than in a third renewal.

##### Exception Trend Reporting

- **Description:** Report the exception population on a defined cadence by requirement, control family, owning organization, age, and renewal count, so that concentrations of deviation surface as a design signal rather than as a series of individual approvals.
- **Control Type:** Process
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** It is tagged Visualize as a report that surfaces the program's deviation posture in a consumable form, and the view that earns its keep is the one grouped by requirement rather than by requester: five teams excepted from the same control is a statement about the control, not about the teams, and it is the one finding this report produces that nothing else in the program will. Feed the aggregate into the sibling capability's Security Program Metrics/Posture Dashboard for Leadership Reporting rather than opening a second reporting line to leadership. It is Level 2 because the register and its expirations satisfy the mandatory obligation on their own, with the trend view improving the quality of the decisions made against them.

#### Security Awareness and Training Program

- **Description:** Most of the program's controls are enforced by a system; the ones that are not are enforced by people acting on what they were taught. Give every person with access a general literacy curriculum at onboarding and on an annual cycle thereafter, built around the behaviors a user is the only available sensor for: social engineering, insider threat indicators, and anomalous system activity they are expected to recognize and report. Add role-based curricula for the populations whose mistakes carry more consequence than a general audience's, and reconcile completion against the access roster so the obligation is enforceable rather than merely offered.
- **NIST Control Mapping:** AT-2 (full), AT-2(2) (full), AT-2(3) (full), AT-2(4) (full), AT-3 (full), AT-4 (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** AT-2 is claimed full and is the framework's first citation of the control, this outcome being the only place a general literacy training obligation is discharged. Three of its enhancements are claimed full alongside the base, their subjects being content the baseline curriculum carries rather than separate programs: AT-2(2) for recognizing and reporting potential insider threat indicators, whose reports are received and worked by the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection under its PM-12 (full) claim; AT-2(3) for recognizing and reporting social engineering and social mining; and AT-2(4) for suspicious communications and anomalous system behavior. AT-2(1) is deliberately not claimed, this capability running no simulated-event exercise as part of literacy training, and it is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes rather than treated as satisfied. AT-2(5) and AT-2(6) are likewise unclaimed; where the AO tailors either in, the threat content is added to this curriculum, drawn from the Risk domain's Threat Landscape Monitoring, rather than given an outcome of its own. AT-3 is claimed full and is claimed here by prior reservation: the Respond domain's Incident Response Team Structure and Training holds IR-2 for its own population and states that the program's general role-based training obligation sits with this capability, which its team training feeds rather than duplicates, and the same relationship holds for the role-specific instruction every other pillar builds. AT-3(1) and AT-3(2) are not claimed, environmental and physical security training being the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual. AT-3(3) is not claimed either, hands-on exercises for the population most in need of them running under the Respond domain's IR-3(3) claim, and AT-3(5) is left to the Compliance domain's Privacy Program Management, which determines the personnel processing personally identifiable information and the content their instruction requires, delivered through this outcome's curricula. AT-4 is claimed full for the documentation, monitoring, and retention of individual training activity, and it has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity. AT-1 is not claimed here: the framework issues family-level policy and procedures controls through the sibling capability's Security Policy Framework hierarchy rather than in the operational capability, and AT-1 is not among the families that outcome currently enumerates, so it is recorded as a gap rather than absorbed into this claim. All five deployment types and every component class are listed because the role-based curricula are written per estate, and the populations they name, control-system operators and model developers among them, operate surfaces a narrower list would drop. Security Impact is High on the baseline-compliance clause of the rating scale, AT-2, AT-3, and AT-4 each being drawn into every categorization tier's baseline.

##### Baseline Security Awareness Training

- **Description:** Deliver the general literacy training every person with system access completes at onboarding and annually thereafter, covering the program's rules of behavior, its reporting paths, and the recognition of social engineering, insider threat indicators, and anomalous system behavior.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AT-2, AT-2(2), AT-2(3), and AT-2(4) claims, and the content dimensions those three enhancements name are what keep it from being an annual click-through. Refresh the material on the program's cycle and after any incident whose cause a user could plausibly have recognized, since a curriculum that never changes teaches its audience that the obligation is ceremonial. Delivery into an isolated enclave needs a locally hosted course rather than a link to an enterprise learning platform, and the annual obligation applies to that population identically.

##### Role-Based Specialized Training

- **Description:** Establish and run the role-based curricula the program's higher-consequence populations complete before their role is authorized and on the cycle thereafter, covering privileged administrators, developers, control-system operators, and the personnel who build and operate the program's models.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AT-3 (full) mapping and is the general role-based obligation the Respond domain's Incident Response Team Structure and Training defers to by name; specialized instruction other pillars build for their own populations is delivered as curricula under this activity rather than as parallel training programs with their own records. Before authorizing access is the operative timing, which means a curriculum has to exist before the role is filled rather than being assembled after the first cohort is already working. The populations easiest to miss are those whose reporting line sits outside the security organization, control-system operators and model developers in particular, and their instruction has to be written against the equipment and artifacts they actually touch rather than against enterprise systems.

##### Training Completion Tracking and Enforcement

- **Description:** Track individual completion of the baseline and role-based curricula against the program's access roster, retain the records for the period the program sets, and apply the access consequence policy defines when the obligation goes unmet.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AT-4 (full) mapping, whose obligation is documenting, monitoring, and retaining individual training activity rather than delivering the training itself. Reconciling against the access roster rather than against the roster the learning platform holds is what turns a record into an enforceable control, since the population that never enrolled is invisible in any report the platform can produce on its own. The consequence for non-completion has to be stated in policy and then actually applied, which in practice means account suspension executed through the Identity domain's account lifecycle machinery rather than a reminder sequence with no terminus.

#### Rules of Behavior and Acceptable Use Policy

- **Description:** Holding a user to a limit presumes the user was told the limit in writing and said so. Author the rules of behavior and the acceptable use provisions stating what a person with access may and may not do, including the handling of organizational information, the use of external sites and social media, and the prohibition on using organization-issued identifiers and authenticators to create accounts elsewhere. Collect a documented acknowledgment from every individual before access is authorized, re-collect it on the program's cycle and whenever the rules are revised, and give non-acknowledgment and violation a defined escalation path.
- **NIST Control Mapping:** PL-4 (full), PL-4(1) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** PL-4 is claimed full and is the framework's first citation of the control, whose elements map onto this outcome's activities almost one for one: establishing and providing the rules is Rules of Behavior Drafting and Publication, the documented acknowledgment before access is authorized and the re-acknowledgment on revision are User Acknowledgment Collection and Tracking, and the review and update of the rules runs on the cadence Policy Lifecycle Management's review activity sets for this document alongside the rest of the policy set. PL-4(1) is claimed full because the acceptable use half of this outcome is precisely that enhancement's subject: restrictions on social media and external sites, on posting organizational information publicly, and on using organization-provided identifiers and authenticators to create accounts on external applications. A program whose rules stop at system usage and say nothing about external sites should not carry the PL-4(1) claim, and the drafting activity is where that content is either written or knowingly omitted. Three nearby controls are declined. PS-6 is the closest neighbor, its subject being the access agreements an individual signs, but the PS family is the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope; PL-4 is the planning-family control whose subject is the rules themselves, which is what this outcome authors. PS-8 is declined on the same basis for the sanctions a violation draws, the escalation activity here carrying the security-side referral rather than the personnel action that follows it. AC-8 is not claimed: the logon banner is a technical notification configured on the system rather than the rules document, no outcome in the framework currently holds it, and it is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes. PL-1 is not reopened, the planning family's policy tier being held by the sibling capability's Security Policy Framework. All five deployment types and every component class are listed because the rules bind every person with access to anything the program operates, and the acknowledgment most often missing is the control-system operator's or the vendor engineer's, whose access arrived through a path the enterprise onboarding process never touched. Security Impact is High on the baseline-compliance clause of the rating scale: PL-4 is drawn into every categorization tier's baseline, and an unacknowledged rule set is what an adverse action against a user founders on.

##### Rules of Behavior Drafting and Publication

- **Description:** Write the rules of behavior and their acceptable use provisions, stating the responsibilities and expected behavior for information and system usage, the restrictions on external sites, social media, and public posting, and the prohibition on reusing organization-issued identifiers and authenticators elsewhere, then publish them where every bound population can reach them.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the establish-and-provide element of the outcome's PL-4 (full) mapping and the whole of its PL-4(1) claim. Write for the reader rather than for the assessor: a rules document a user cannot finish is one they will acknowledge without reading, which forfeits the acknowledgment's entire evidentiary value and is the most common defect in the artifact. Publication and versioning run through Policy Lifecycle Management's repository rather than a separate distribution, so that the exact version an individual acknowledged can be identified later.

##### User Acknowledgment Collection and Tracking

- **Description:** Collect a documented acknowledgment from each individual that they have read, understood, and agree to abide by the rules before their access is authorized, and re-collect it on the program's defined cycle and whenever the rules are revised.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the acknowledgment and re-acknowledgment elements of the outcome's PL-4 (full) mapping, and before authorizing access is a sequencing requirement rather than a preference, which puts the acknowledgment inside the provisioning path the Identity domain's account lifecycle machinery runs instead of in a parallel process that catches up afterward. Record which version each individual acknowledged, since a re-acknowledgment obligation triggered by revision is unenforceable against a record that says only that the person once signed something. Populations onboarded outside the enterprise process, vendor engineers and control-system operators among them, are the ones this record most often misses.

##### Non-Acknowledgment/Violation Escalation Workflow

- **Description:** Define the escalation path for an individual who has not acknowledged the rules within the required period or is found to have violated them, naming the access consequence, the security-side referral, and the point at which the matter leaves the security organization.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** The workflow's boundary is the part worth fixing in writing: the security organization withholds or suspends access and refers the matter, while any personnel action or sanction runs through the PSO's own process under JSIG, which is why the outcome declines PS-8. A violation indicating deliberate misuse rather than error is handed to the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection investigation workflow rather than resolved as an access-administration matter. Non-acknowledgment is the more common case and needs a terminus: a reminder sequence with no access consequence produces a standing population of unacknowledged users, which is the condition the outcome's PL-4 claim cannot survive.

### Third-Party and Supply Chain Governance
#### Vendor Security Risk Assessment (general vendor population; AI/ML vendors receive additional scrutiny under AI/ML governance)
##### Vendor Security Questionnaire/Assessment Process
##### Vendor Risk Tiering and Periodic Reassessment
##### Vendor Assessment Findings Remediation Tracking
#### Contract Security Requirements
##### Standard Security Clause Library (contract language templates)
##### Contract Security Requirement Flow-Down Verification
##### Contract Security Compliance Monitoring
#### Supply Chain Risk Assessment and Dependency Mapping
##### Software/Hardware Supply Chain Risk Assessment
##### Critical Component/Vendor Dependency Mapping
##### Supply Chain Risk Finding Remediation Tracking
#### Hardware and Firmware Provenance Verification
##### Trusted Supplier and Authorized Reseller Sourcing Requirements
##### Counterfeit and Tamper Detection at Receipt
##### Firmware Provenance and Integrity Verification
#### Supply Chain Risk Management Plan (SCRM)
##### SCRM Development and Authoring
##### SCRM Review and Approval
##### SCRM Periodic Review and Revision
### AI/ML Governance
#### AI/ML Use Case Inventory (risk tiering) (governance/approval layer; consumes machine learning domain's technical model registration and inventory)
##### AI/ML System/Use-Case Discovery and Inventory Intake Process
##### Risk Tiering Methodology and Criteria Definition
##### Inventory Periodic Review and Reassessment
#### Responsible AI Policy and Principles
##### Responsible AI Policy Development (fairness, transparency, accountability, safety)
##### Principle-to-Control Mapping (linking policy to machine learning domain technical controls)
##### Policy Publication and Awareness
#### AI/ML Governance Review Board
##### Review Board Charter and Membership Definition
##### Use-Case Review/Approval Workflow (gated by risk tier)
##### Review Board Decision Tracking and Escalation
#### AI/ML Regulatory Mapping (NIST AI RMF, DoD RAI) (AI/ML-specific layer; complements compliance pillar's general regulatory compliance mapping)
##### Regulatory/Framework Requirement Mapping and Gap Analysis
##### Control-to-Requirement Traceability Maintenance
##### Regulatory Landscape Monitoring and Update Process
#### AI/ML Vendor/Model Risk Assessment (AI/ML-specific governance/approval layer; complements third-party governance's general vendor security risk assessment and machine learning domain's technical model/API risk assessment)
##### Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow
##### Governance-Level Risk Assessment Findings Escalation and Remediation Tracking
### Authorization Management
#### Security Architecture and Design Document (SADD)
##### SADD Development and Authoring
##### SADD Review and Approval
##### SADD Periodic Review and Revision
#### Security Implementation Plan
##### Security Implementation Plan Development and Authoring
##### Security Implementation Plan Review and Approval
##### Security Implementation Plan Periodic Review and Revision
#### System Security Plan (SSP)
##### SSP Development and Authoring
##### SSP Review and Approval
##### SSP Periodic Review and Revision
##### SSP Machine-Readable Authoring/Maintenance (OSCAL doc-as-code) [A]
#### Information Categorization and Selection Checklist (ITCSC)
##### Information Type Identification and Inventory (per NIST SP 800-60/CNSSI 1253)
##### Provisional Impact Value Assignment per Information Type
##### ITCSC Periodic Update (system change-driven)
#### Security Categorization
##### System-Level CIA Impact Determination (aggregated from ITCSC provisional values)
##### Categorization Documentation and AO Concurrence
##### Categorization Periodic Reassessment
#### System Validation Letter
##### Validation Letter Drafting and Evidence Compilation
##### Validation Letter AO/DAO Submission and Tracking
##### Validation Letter Renewal on System Change
#### System Interconnection Agreements (ISA/MOU/MOA)
##### Interconnecting System Identification and Boundary Documentation
##### ISA/MOU/MOA Development and Signatory Approval
##### Interconnection Agreement Periodic Review and Renewal
#### Authorization to Operate (ATO) Process
##### ATO Package Assembly and Submission
##### AO Risk Determination and Adjudication Tracking
##### ATO Condition/POA&M Closure Tracking
#### Body of Evidence (BOE) Compilation
##### BOE Artifact Inventory and Collection
##### BOE Completeness/Quality Review
##### BOE Version Control and Submission Packaging
#### Security Controls Traceability Matrix (SCTM)
##### SCTM Development (control-to-implementation mapping)
##### SCTM Review and Validation against SSP
##### SCTM Periodic Update (control change-driven)
##### SCTM Automation via Machine-Readable Format (OSCAL) for Tool-Based Control Traceability [A]
#### Ongoing Authorization
##### Continuous Monitoring Data Feed into Authorization Posture (consumes compliance pillar's continuous monitoring program)
##### Risk-Based Reauthorization Trigger Criteria
##### Periodic Authorization Status Reporting
## Risk

Risk analyzes threats and vulnerabilities, processes findings from across the program, and converts them into prioritized, resourced remediation work. It gives the program a defensible basis for deciding which exposures to accept, which to mitigate, and in what order. The domain is organized into three areas. Risk assessment and treatment establishes the methodology, appetite and tolerance, risk register, and the assessment and reporting artifacts, including the security assessment plan, security assessment report, risk assessment report, and plan of action and milestones. Threat intelligence adds a strategic, program-level view of the threat landscape that complements the operational intelligence work in the Operate pillar's detect function. Enterprise risk prioritization then ranks remediation across teams and grounds business impact analysis so that limited effort is directed at the highest-consequence exposures first. The capabilities move from measuring risk, to understanding the threats that drive it, to sequencing the work that reduces it.

### Risk Assessment and Treatment
#### Risk Assessment Methodology
##### Risk Assessment Methodology Definition (qualitative/quantitative scoring model)
##### Methodology Application Guidance and Training
##### Methodology Periodic Review and Update
#### Risk Appetite and Tolerance Definition
##### Risk Appetite/Tolerance Statement Development (per mission/data criticality)
##### Tolerance-to-Acceptance-Authority Tier Alignment
##### Periodic Review and Revision
#### Risk Register and Tracking
##### Risk Register Structure and Intake Process
##### Risk Owner Assignment and Status Tracking
##### Risk Register Periodic Review and Reporting
##### Risk Register Automation/Integration with POA&M and SCTM (single source of truth) [A]
##### Enterprise Risk Posture Dashboard (risk register status, POA&M aging, appetite/tolerance threshold breaches) [V]
#### Risk Acceptance Process (residual-risk acceptance decision; complements governance's policy exception management)
##### Risk Acceptance Request and Approval Workflow (authority-tiered by risk level)
##### Risk Acceptance Documentation and Expiration Tracking
##### Risk Acceptance Periodic Re-Review
#### Security Assessment Plan
##### Security Assessment Plan Development and Authoring
##### Security Assessment Plan Review and Approval
##### Security Assessment Plan Periodic Review and Revision
#### Security Assessment Report (SAR)
##### SAR Development and Authoring (assessor findings documentation)
##### SAR Review and Validation
##### SAR Delivery to AO/Stakeholders
#### Risk Assessment Report (RAR)
##### RAR Development and Authoring (risk-focused synthesis of SAR findings)
##### RAR Review and Validation
##### RAR Delivery to AO/Stakeholders
#### Plan of Action and Milestones (POA&M)
##### POA&M Item Creation and Tracking (findings-to-remediation-plan mapping)
##### POA&M Milestone Monitoring and Status Reporting
##### POA&M Closure Verification and Evidence Collection
#### Emerging Technology Risk Assessment
##### Emerging Technology Horizon Scanning
##### Technology Adoption Risk Assessment Process
##### Emerging Tech Risk Findings Integration into Risk Register
### Threat Intelligence (strategic/program layer; complements detect pillar's operational threat intelligence enrichment and IOC feed management)
#### Threat Intelligence Program
##### Threat Intelligence Program Charter and Source/Feed Strategy
##### Threat Intelligence Analyst Function/Roles Definition
##### Program Maturity Assessment and Periodic Review
#### Threat Landscape Monitoring
##### Strategic Threat Actor/Campaign Tracking (Sector/Mission-Relevant)
##### Emerging TTP (tactics, techniques, procedures) Monitoring
##### Threat Landscape Reporting to Leadership/Risk Function
#### Indicator Sharing and Enrichment (external/inter-org sharing and strategic curation; complements detect pillar's operational IOC feed management and alert enrichment)
##### Inter-Org/ISAC Indicator Sharing Participation
##### Strategic Indicator Curation and Quality Vetting
##### Indicator Hand-Off to Detect Pillar's IOC Feed Management
### Enterprise Risk Prioritization
#### Risk-Based Remediation Prioritization
##### Enterprise Remediation Ranking Model (consumes risk assessment methodology scores and risk appetite/tolerance thresholds)
##### Cross-Team Remediation Prioritization Workflow
##### Prioritization Periodic Recalibration
#### Business Impact Analysis (BIA) (enterprise-wide/strategic BIA; feeds recover pillar's RTO/RPO determination and complements respond pillar's incident-scoped business impact assessment)
##### BIA Methodology Definition and Criticality Tiering
##### BIA Execution per System/Mission-Critical Process
##### BIA Periodic Review and Update (system/mission change-driven)
## Compliance

Compliance continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to demonstrate that requirements are met on an ongoing basis. It produces the evidentiary record that shows the design decisions made across Protect, Operate, and the rest of Manage are implemented and operating as intended. The domain covers four areas of scope. Regulatory and framework compliance maps external obligations such as FISMA, DFARS, and CMMC to controls and runs automated technical control monitoring alongside evidence collection and retention. The continuous monitoring program maintains the ConMon plan, the formal control assessment cadence, and the annual security review that feed authorization posture. Audit management coordinates internal and external audits and tracks their findings to closure, and privacy compliance adds program-level privacy management and privacy impact assessments that complement the machine learning domain's technical privacy controls. These capabilities keep the program's compliance state current between formal assessments rather than reconstructing it only when an audit arrives.

### Regulatory and Framework Compliance
#### Regulatory Compliance Mapping
##### Regulatory/Framework Requirement Inventory (FISMA, DFARS, CMMC, sector-specific)
##### Requirement-to-Control Mapping and Gap Analysis
##### Regulatory Landscape Monitoring and Update Process
#### Automated Technical Control Compliance Monitoring (STIG/benchmark scan-based; complements continuous monitoring program's formal RMF assessment cadence; aggregates technical scan results from endpoint pillar configuration compliance scanning and application pillar ASD STIG compliance) [A]
##### Technical Control Compliance Status Aggregation and Scheduling [A]
##### Compliance Drift Detection and Alerting [A]
##### Non-Compliant Finding Remediation Tracking
#### Compliance Evidence Collection and Retention (program-level evidence repository/retention; aggregates pillar-level evidence automation feeds, e.g., application pillar's compliance evidence collection automation)
##### Evidence Collection Automation (per control/assessment cycle) [A]
##### Evidence Repository Management and Retention Policy Enforcement
##### Evidence Completeness/Quality Validation
##### Compliance Posture Dashboard (control status, audit findings, POA&M aging) [V]
### Continuous Monitoring Program
#### Continuous Monitoring Plan (ConMon)
##### ConMon Development and Authoring
##### ConMon Review and Approval
##### ConMon Periodic Review and Revision
#### Control Assessment Scheduling (formal RMF ConMon assessment cadence; complements regulatory compliance's automated technical control monitoring)
##### Control Assessment Calendar/Cadence Definition (per control family/frequency tier)
##### Assessor Assignment and Coordination
##### Assessment Completion Tracking and Reporting
#### Annual Security Review (RMF/ConMon-mandated control assessment; complements audit management's independent internal audit function)
##### Annual Review Scope and Methodology Definition
##### Annual Review Execution and Findings Documentation
##### Annual Review Findings Integration into Risk Register/POA&M
### Audit Management
#### Internal Audit Program
##### Internal Audit Charter and Scope Definition
##### Audit Schedule/Cadence and Execution
##### Audit Findings Tracking and Remediation Verification
#### External Audit Coordination
##### External Audit Request/Notification Intake Process
##### Audit Evidence Packaging and Response Coordination
##### External Audit Findings Tracking and Closure
### Privacy Compliance (governance/program layer; complements machine learning domain's technical privacy controls, e.g. PII handling, differential privacy, privacy-attack testing)
#### Privacy Program Management
##### Privacy Program Charter and Policy Development
##### Privacy Roles and Responsibilities Definition (privacy officer, data stewards)
##### Privacy Program Periodic Review
#### Privacy Impact Assessments (PIA)
##### PIA Trigger Criteria and Intake Process (new systems/data collection)
##### PIA Execution and Documentation
##### PIA Periodic Review/Reassessment on System Change
