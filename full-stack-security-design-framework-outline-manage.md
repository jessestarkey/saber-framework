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

Most of what a program fields, it did not build, and every control in the Protect and Operate pillars is layered on top of components someone else designed, manufactured, and delivered. This capability governs the parties on the far side of that boundary: the vendors whose security posture the program inherits along with their products, the contracts that are the only instrument through which a requirement reaches an organization the program has no authority over, the concentration and provenance exposure the resulting supply chain carries, and the supply chain risk management plan (SCRM) that consolidates the whole of it. Its layer is organizational and contractual rather than technical, and the technical supply chain work is deliberately not repeated here. Composition records, component acceptance, build provenance, and artifact signing belong to the Application domain's Development and Continuous Integration capability, through SBOM Generation and Enrichment, Vendor SBOM Intake, Dependency Review, Build Provenance and Attestation (SLSA), and Image Signing, and their model-estate counterparts belong to the Machine Learning domain, through AI-BOM Generation, Model Provenance and Integrity Verification, and Trusted Model Registry Source Validation. What none of those outcomes can do is oblige a supplier to disclose anything, qualify the supplier in the first place, or reach hardware that never passes through a build pipeline, which is where this capability begins.

#### Vendor Security Risk Assessment (general vendor population; AI/ML vendors receive additional scrutiny under AI/ML governance)

- **Description:** A vendor's security posture becomes the program's the moment its product is fielded, and none of that transfer is visible from inside the boundary. Assess each vendor in the program's general supplier population against a defined security questionnaire, tier the population so that assessment depth and reassessment frequency follow the consequence of a vendor's compromise rather than the value of its contract, and drive the findings each assessment returns to a tracked disposition. What this produces is the record that makes a supplier decision reviewable later, when the question is no longer whether to onboard the vendor but why the program ever did.
- **NIST Control Mapping:** PM-30(1) (partial), SR-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** SR-6 is claimed partial as a fourth slice, disjoint by population from the three the Protect pillar's Machine Learning domain already holds: Model Selection and Justification assesses the supplier of a model or pretrained checkpoint before adoption, Label Integrity Verification assesses an external labeling supplier, and Third-Party/Foundation Model API Dependency Governance performs the recurring review of a foundation-model API vendor. This outcome holds the general supplier population none of them reaches, and the relationship the heading's qualifier states is additive rather than alternative: an AI/ML vendor is assessed here on the same baseline as any other supplier and then receives the model-specific scrutiny those outcomes and the sibling AI/ML Governance capability add on top. All four are partial and tracked together, since the control's obligation is to assess and review supply chain risks associated with suppliers at a defined frequency and no one population discharges it. The base is cited on the reasoning those three outcomes already recorded, SR-6(1) addressing testing and analysis of delivered elements rather than review of the supplier, and testing a delivered element is work the Application and Machine Learning domains perform under their own claims. PM-30(1) is claimed partial for the prioritization and assessment of suppliers of critical or mission-essential products and services, which the tiering and questionnaire activities perform; the identification half of that enhancement, determining which components and services are critical in the first place, is held by the sibling Supply Chain Risk Assessment and Dependency Mapping, and the two are tracked together. SA-9 is not claimed here: its subject is the external system service specifically rather than the supplier population generally, and it is held by the sibling Contract Security Requirements for the compliance obligation and its monitoring, and by the Machine Learning domain's foundation-model API outcome for that vendor. CA-5 and PM-4 are not claimed by the remediation-tracking activity, both being the plan of action and milestones, reserved by name for the Risk domain's Plan of Action and Milestones (POA&M); a vendor finding the program cannot close through the vendor becomes an accepted risk or a POA&M item there rather than a second plan of action maintained here. All five deployment types and every component class are listed because the supplier population supplies the whole estate, and the vendors most often assessed by nobody are the ones behind the control-system equipment and the isolated enclave, whose procurement frequently runs outside the enterprise vendor process. Security Impact is Moderate rather than High: the assessment informs and constrains a supplier decision without preventing anything itself, and the program's compensating position is that anything a vendor delivers still passes the technical acceptance gates the Protect pillar operates. SR-6 is allocated to the Moderate and High baselines rather than to Low, so a Low-categorized program carries this outcome only where the AO tailors the control in.

##### Vendor Security Questionnaire/Assessment Process

- **Description:** Establish the security questionnaire and assessment process every vendor completes before onboarding, fixing the questions asked, the evidence and attestations accepted in place of an answer, the reviewer who adjudicates the response, and the disposition that lets an engagement proceed.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the assessment element of the outcome's SR-6 (partial) mapping. Accepting an independent audit report or a recognized certification in place of a completed questionnaire is worth building in deliberately, because a questionnaire the vendor's sales team answers from a template is the most common form this artifact takes and the least informative; naming which third-party attestations substitute for which sections is what keeps the process proportionate without making it ceremonial. Foreign ownership, control, or influence and the vendor's own subordinate suppliers are the two subjects an assessment most often omits and an AO most often asks about, and both belong in the question set from the first version rather than being added after the first finding.

##### Vendor Risk Tiering and Periodic Reassessment

- **Description:** Define the criteria that place each vendor in a risk tier, covering the sensitivity of the data it handles, the access its products or personnel hold, and the mission consequence of its failure, and set the reassessment frequency each tier carries so that the highest-consequence suppliers are revisited on a schedule rather than at renewal.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the recurring-review element of the outcome's SR-6 (partial) mapping and the prioritization element of its PM-30(1) (partial) mapping. Tiering by contract value is the failure mode worth naming, since the supplier with the smallest invoice is routinely the one with the widest access, and a tier model that produces that inversion will be ignored by the people it is meant to direct. Reassessment on a tier's cadence rather than at contract renewal is the operative distinction: renewal cycles are set by procurement for reasons unrelated to risk, and a multi-year agreement otherwise means a vendor is assessed once and then trusted indefinitely.

##### Vendor Assessment Findings Remediation Tracking

- **Description:** Record every finding an assessment or reassessment returns with its severity, the vendor commitment and date attached to it, and its current state, and escalate a finding the vendor will not or cannot close to the risk decision that either accepts it or ends the engagement.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control claim beyond the outcome's, on the reasoning the outcome records for CA-5 and PM-4. It has a terminus the other tracking registers in this framework do not: the program cannot remediate on a vendor's behalf, so an open finding resolves as a vendor fix, a compensating control the program builds around the product, an accepted risk carried through the Risk domain's Risk Acceptance Process, or a decision not to use the vendor, and a register whose items simply age is recording the fourth of those without anyone having chosen it. Findings that recur across several vendors are the ones worth reading as a clause problem rather than a vendor problem, and they belong back in the sibling Contract Security Requirements clause library.

#### Contract Security Requirements

- **Description:** Everything else in this capability is advisory until it appears in an executed agreement, because a supplier owes the program only what the contract says it owes. Maintain the library of standard security clauses the program's acquisitions draw from, verify that each executed contract and each subcontract beneath it actually carries the clauses its scope requires, and monitor supplier performance against those obligations for the life of the agreement. This is the single instrument through which any requirement in this framework reaches a party outside the program's authority.
- **NIST Control Mapping:** SA-1 (partial), SA-4 (partial), SA-9 (partial), SR-3(3) (full), SR-5 (partial), SR-8 (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** SA-1 is claimed partial here by prior reservation: Security Governance Structure's Security Policy Framework holds the acquisition family's policy tier and names this outcome as the counterpart holding the family-specific procedures, the same disjoint-by-layer pairing that outcome records for AC-1 with the Account Management Plan (AMP) and CP-1 with the Contingency Plan (CP). SA-1 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity. SA-4 is claimed partial as a third slice of a base control the framework divides by function: the Application domain's Security Requirements Definition produces the security functional, strength-of-mechanism, and assurance requirements for software the program specifies, the Machine Learning domain's Model Selection and Justification produces the eligibility criteria a candidate model must satisfy, and this outcome holds the contractual instrument that carries either into an acquisition and adds the elements neither produces, namely the documentation requirements, the allocation of responsibility for security, privacy, and supply chain risk management, and the acceptance criteria. Both of those outcomes named this capability from their own side as owning the flow-down, and all three are partial and tracked together. The base is cited rather than any enhancement because SA-4's enhancements each name a specific deliverable an acquisition may demand back from a developer, and which of them a given acquisition includes is a tailoring decision recorded in the clause library rather than a separate outcome; a program whose AO has tailored in SA-4(1), SA-4(2), or SA-4(8) satisfies them through clauses maintained under this outcome and should cite them here at that point. SR-3(3) is claimed full because sub-tier flow down, ensuring the controls in a prime contractor's contract also appear in its subcontractors' contracts, is precisely the flow-down verification activity below and is unheld elsewhere; the base SR-3 is not reopened here, being held by the sibling Supply Chain Risk Assessment and Dependency Mapping and by two Application domain outcomes. SR-8 is claimed full and is the framework's first citation of the control, whose subject is establishing agreements and procedures with supply chain entities for notification of supply chain compromises and of assessment or audit results; both halves are clause content maintained here and performance monitored below, and SR-8 has no enhancements in Rev 5. SR-5 is claimed partial for the contract tools element of employing acquisition strategies, contract tools, and procurement methods against supply chain risk, joint with the sibling Hardware and Firmware Provenance Verification, which holds the procurement-methods element for trusted-supplier and authorized-reseller sourcing; the two are disjoint and tracked together, and SR-5(1) and SR-5(2) are not claimed here, the first being unheld anywhere in the framework and the second belonging to Dependency Review and Model Selection and Justification for their own artifact classes. SA-9 is claimed partial for the requirement that external system service providers comply with the program's security requirements and for the definition of provider oversight and user roles, which is clause content, together with the compliance-monitoring element applied to the general provider population; the Machine Learning domain's Third-Party/Foundation Model API Dependency Governance holds the same monitoring element for a foundation-model API vendor, the two are disjoint by population, and both are tracked together. SA-9(2) is not reopened, the Network and Environment domain holding it for the functions, ports, and protocols a provider-managed service needs inside the program's network. PS-7 is deliberately not claimed: the security requirements imposed on external personnel, and the screening and notification obligations that follow them, are the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual; where a clause in the library carries a personnel requirement, it carries the PSO's language rather than language written here. All five deployment types and every component class are listed because an acquisition can be for anything the program operates, and the agreements most often lacking security clauses are the ones for control-system equipment and for isolated-enclave hardware, bought through vendors whose contract templates predate the program's security requirements. Security Impact is High on the baseline-compliance clause of the rating scale, SA-4 being drawn into every categorization tier's baseline, and because a control the program cannot enforce against a supplier by any other means is enforceable only through this outcome or not at all.

##### Standard Security Clause Library

- **Description:** Build and maintain the library of reusable security clauses acquisitions draw from, covering the security functional and assurance requirements, documentation and its protection, allocation of responsibility for security, privacy, and supply chain risk management, acceptance criteria, right-to-audit and assessment access, compromise and audit-result notification obligations, personnel and data handling terms, and the obligation to flow the same clauses down to subcontractors.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-4 (partial), SA-9 (partial), SR-5 (partial), and SR-8 (full) mappings, and the clause it is most often missing is the right to assess: without it, the sibling Vendor Security Risk Assessment can request a questionnaire response and cannot compel one, and the audit-result notification half of SR-8 has no mechanism behind it. Clause language is drafted with contracting and legal counsel rather than by the security organization alone, which is a sequencing constraint on the whole outcome and the reason its effort and duration exceed anything else in this capability. Tier the library so that a clause set matches the acquisition rather than attaching every clause to every purchase, since a template that makes a commodity purchase uneconomic is the template a program routes around.

##### Contract Security Requirement Flow-Down Verification

- **Description:** Verify before award, and at each modification, that the executed contract carries the clause set its acquisition tier requires, and that the prime contractor has flowed the same obligations down into its subcontracts.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-3(3) (full) mapping and the verification half of its SA-4 (partial) mapping. The sub-tier is where the obligation is actually lost, because a prime that accepted a clause has an incentive to accept it and no particular incentive to pass it on, and a program that has verified only the prime contract has verified the layer least likely to be the problem. Verifying before award is the point that matters: after award the only available remedy is a modification the supplier must agree to, which converts a security requirement into a negotiation the program has already lost leverage in.

##### Contract Security Compliance Monitoring

- **Description:** Monitor each supplier's performance against the security obligations its contract carries for the life of the agreement, collecting the attestations, assessment results, and notifications the clauses require and recording non-performance as a finding against the vendor.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the monitoring element of the outcome's SA-9 (partial) mapping and the performance half of its SR-8 (full) mapping. Its annual cadence covers the attestation and assessment-result collection only; a supplier compromise notification arriving under SR-8 is event-driven and is handled as an incident through the Operate pillar's Respond domain rather than absorbed into a compliance review, which is the distinction most worth building into the intake path before the first notification arrives. Findings raised here are recorded against the vendor in the sibling Vendor Security Risk Assessment's remediation register rather than in a second register maintained by contracting, so that assessment history and contract performance resolve to one view of the supplier.

#### Supply Chain Risk Assessment and Dependency Mapping

- **Description:** Concentration is the exposure a supply chain hides best, because each individual acquisition looks reasonable and only the aggregate shows how much of the mission rests on one supplier, one component, or one country of origin. Run the standing supply chain risk assessment across the software and hardware the program acquires, map the components, services, and vendors the mission depends on so that single-source and concentration exposure is visible before it is load-bearing, and drive what the assessment finds to a tracked disposition. The assessment here is organizational and continuing, distinct from the per-component checks the build pipeline performs on a manifest change.
- **NIST Control Mapping:** PM-30(1) (partial), RA-3(1) (partial), SR-3 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** RA-3(1) is claimed partial as a second slice, disjoint by subject from the Machine Learning domain's Model Selection and Justification, which assesses the supply chain risk of a candidate model, its producer, and its declared training corpus; what is claimed here is the general assessment across the software and hardware the program acquires, together with the update obligation the enhancement attaches on significant supply chain change, and the two are tracked together. SR-3 is claimed partial as a third slice of a base control the framework divides by altitude rather than by artifact: the Application domain's Dependency Review holds the component acceptance policy enforced at a pull request and Vendor SBOM Intake holds the supplier-manifest intake process, both of which are pipeline-triggered moments, while this outcome holds the standing organizational process the control's first and third elements describe, establishing a process to identify and address weaknesses in supply chain elements and documenting the selected supply chain processes and controls. All three are partial and tracked together, and the distinction is worth stating because a program that has only the two pipeline checks has a supply chain process that runs when a developer changes a manifest and at no other time, which leaves every acquired appliance, service, and piece of equipment unexamined. PM-30(1) is claimed partial for the identification of suppliers of critical or mission-essential technologies, products, and services, which the dependency mapping activity performs; the prioritization and assessment of those suppliers is the sibling Vendor Security Risk Assessment's tiering and questionnaire work, and the two are tracked together. Four nearby citations are declined. RA-9 is not claimed even though critical-component identification is nominally its subject: the Operate pillar's Asset Criticality and Business Impact Assessment holds the general criticality analysis and states that the rating should be drawn from one shared asset register rather than rated twice on scales that disagree, a position the Recover domain's Backup Coverage Strategy and Recovery Objective Definition (RTO/RPO) each honored in turn, and what this outcome adds is the supplier and component dependency graph laid over that register rather than a fresh criticality rating. SR-3(1) is not claimed: identifying where the program has no diverse supply base is work performed here, but employing a diverse set of sources is a procurement action this outcome informs rather than executes, and it is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes. SR-5(1) is declined on the same basis for ensuring adequate supply of critical components. SR-7 is not claimed either: supply chain operations security, protecting information about what the program buys and from whom, runs through the program's OPSEC discipline under the PSO in a SAP context rather than through any FSSDF outcome, and the findings this outcome produces are marked and handled accordingly. CA-5 and PM-4 are not claimed by the remediation-tracking activity, both being reserved by name for the Risk domain's Plan of Action and Milestones (POA&M). All five deployment types and every component class are listed because the assessment covers whatever the program acquires, and the dependencies that surface last are the ones underneath the control-system estate, where a single vendor frequently supplies the equipment, its firmware, its engineering software, and its maintenance. Security Impact is Moderate: the assessment produces visibility and prioritization rather than an enforcement mechanism, and the enforcement that acts on it lives in the sibling contract and provenance outcomes.

##### Software/Hardware Supply Chain Risk Assessment

- **Description:** Assess the supply chain risk carried by the software, hardware, and services the program acquires, examining each source's origin, ownership and control, development and delivery practices, and support commitments, and update the assessment on the program's cadence and whenever the supply chain, the system, or its operating environment changes materially.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3(1) (partial) mapping and the process-establishment element of its SR-3 (partial) mapping. Scope it against the acquisition population rather than the code population: the components a build pipeline already resolves are assessed by Dependency Review on every manifest change and need no second treatment here, whereas the appliance, the managed service, the engineering workstation, and the OT controller reach the program through a purchase order and are otherwise assessed by nobody. Assessment results are scored on the program's existing scale from the Risk domain's Risk Assessment Methodology rather than on a supply-chain-specific scale, so that a supply chain finding is comparable against the rest of the register when it competes for the same remediation budget.

##### Critical Component/Vendor Dependency Mapping

- **Description:** Map which components, services, and vendors the program's mission-essential functions actually depend on, reading criticality from the program's shared asset register rather than rating it again, and record where a single supplier, component, or country of origin carries more of that dependency than the program has decided to accept.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-30(1) (partial) mapping and is the identification half tracked jointly with Vendor Risk Tiering and Periodic Reassessment. The mapping is worth at least one level below the direct supplier, because concentration usually appears there rather than at the prime: several independent vendors resolving to one upstream manufacturer, one certificate authority, or one cloud region is the pattern that looks like diversity on a vendor list and behaves like a single point of failure in an outage. Where the program lacks visibility below the prime, the gap itself is the finding, and the clause that would close it belongs in the sibling Contract Security Requirements library.

##### Supply Chain Risk Finding Remediation Tracking

- **Description:** Record each supply chain risk finding with its owner, its planned treatment, and its target date, and track it to closure or to an explicit risk decision when the treatment available to the program does not reduce the exposure.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control claim beyond the outcome's, on the reasoning the outcome records for CA-5 and PM-4. Supply chain findings resist closure more than most, because the treatments available are slow ones, qualifying a second source, migrating off a component, or renegotiating a term at renewal, and a register that only counts open items will show this population as permanently failing. Recording the treatment path alongside the finding is what makes the difference legible to the AO, and a finding whose only honest treatment is acceptance is escalated to the Risk domain's Risk Acceptance Process rather than carried open indefinitely.

#### Hardware and Firmware Provenance Verification

- **Description:** Hardware arrives having passed through hands the program never sees, and a component substituted, modified, or counterfeited in transit sits beneath every control layered above it. Restrict procurement to suppliers and resellers the program has qualified, inspect what arrives and what returns from vendor service for the counterfeit and tamper indicators the program defines, and authenticate firmware cryptographically against its producer before it is installed. The equipment in scope is the program's own: the hardware underneath a cloud-hosted workload belongs to the provider and is reached through supplier assessment rather than through inspection.
- **NIST Control Mapping:** SI-7(15) (partial), SR-4 (partial), SR-5 (partial), SR-9 (partial), SR-10 (full), SR-11 (full), SR-11(1) (full), SR-11(2) (partial)
- **Deployment Type:** On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Endpoint/Workstation, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** SR-11 is claimed full and is the framework's first citation of the control: the anti-counterfeit policy and procedures its first element requires are produced across the sourcing and receipt activities below, and the reporting of a detected counterfeit to its source and to the roles the program names is part of the receipt activity's disposition path. SR-11(1) is claimed full for training the receiving and engineering personnel who perform detection, with the instruction itself delivered as a curriculum under Policy and Awareness's Role-Based Specialized Training rather than as a parallel training program, which is the arrangement that activity states and the same pattern the Compliance domain's Privacy Program Management uses for AT-3(5). SR-11(2) is claimed partial for the inspection a serviced or repaired component receives before it returns to service, the custody and configuration record of the component while it is out for service running through the Device and Infrastructure domain's asset inventory and Configuration Management Plan (CMP) rather than here. SR-11(3) is not claimed, this outcome performing inspection at receipt and on defined indications rather than a standing counterfeit scan at a fixed frequency, and it is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes. SR-10 is claimed full for the inspection of systems and components to detect tampering, covering both the receipt case and the indication-triggered case the control contemplates, equipment returning from vendor service or from travel among them. SR-9 is claimed partial: a tamper protection program spans the full life of a component, and what this outcome implements is its delivery, receipt, and in-service inspection portion. SR-9(1) is not claimed, employing anti-tamper technologies throughout the system development life cycle being developmental program protection engineering that no FSSDF outcome currently performs, and it is likewise recorded as a gap. SR-4 is claimed partial for the hardware and firmware artifact class, which is the one the framework's eight existing SR-4 (partial) claimants do not reach: those cover software packages, container images, build artifacts, registry content, models, AI-BOMs, and datasets across the Application, Machine Learning, and Data domains, and none of them documents or maintains provenance for a physical component or the firmware loaded onto it. SI-7(15) is claimed partial for the cryptographic authentication of firmware prior to installation, which is that enhancement's literal subject, joining the group tracked jointly with the Application domain's Image Signing and the Machine Learning domain's Model Provenance and Integrity Verification, Signed/Hashed Reference Models, and Training Artifact Signing, split from all of them by artifact class. SR-5 is claimed partial for the procurement-methods element of the control, the authorized-reseller and qualified-supplier sourcing requirement, joint with the sibling Contract Security Requirements' contract-tools element and tracked together. PE-3 and the rest of the physical protection family are not claimed: the security of the receiving area and the custody of equipment inside the facility are the PSO's under JSIG (Section 1.2 of the introduction), which the Control Mapping Methodology treats as addressed outside the FSSDF's scope, and what is claimed here is the security inspection performed on the article rather than the physical control of the space it is inspected in. Cloud is excluded from Deployment Type because a cloud-hosted system's underlying hardware is the provider's and is neither procured, received, nor inspected by the program; a program with any hybrid footprint carries this outcome for its own equipment, and the provider's hardware supply chain is reached through the sibling Vendor Security Risk Assessment instead. Application/API and ML Model/Artifact are excluded from Affected Components as artifact classes with no physical article to inspect. Security Impact is High: SR-11 and its first two enhancements are drawn into every categorization tier's baseline, and a counterfeit or tampered component defeats controls that sit above it without any of them registering a failure. SR-9 and SR-10 are High-baseline allocations, so a Low or Moderate program carries the tamper-inspection content of this outcome only where the AO tailors those controls in, while the counterfeit content under SR-11 applies regardless.

##### Trusted Supplier and Authorized Reseller Sourcing Requirements

- **Description:** Define the sourcing requirement that binds procurement to original manufacturers, authorized resellers, and suppliers the program has qualified, name the evidence a supplier provides to establish that status, and state the approval path for the exceptions a sole-source or obsolescence situation forces.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the prevention element of the outcome's SR-11 (full) mapping and its SR-5 (partial) mapping, restricting the path a component can take into the program being the cheapest counterfeit control available. The exception path is the part that has to exist rather than the part that has to be strict: end-of-life OT and legacy equipment is frequently obtainable only through secondary markets, and a sourcing rule with no sanctioned exception produces undocumented grey-market purchases instead of compliance. An exception granted here is recorded through Policy and Awareness's Policy Exception Management and carries a heightened inspection requirement at receipt rather than standing on its own.

##### Counterfeit and Tamper Detection at Receipt

- **Description:** Inspect incoming hardware and components on receipt, and again when a serviced or repaired component returns, against the program's defined counterfeit and tamper indicators, covering packaging and seal integrity, markings, serial and lot verification against the supplier's record, and physical characteristics, and report a detected counterfeit to its source and to the roles the program names.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-10 (full), SR-11(2) (partial), and SR-11(1) (full) mappings together with the detection and reporting elements of SR-11 (full), and the SR-9 (partial) claim's receipt and in-service portion. Inspection has to happen before the component is placed into service and before its packaging is discarded, which makes it a receiving-dock process rather than an engineering one, and the personnel who perform it are frequently logistics staff rather than security staff, which is exactly why SR-11(1)'s training obligation is claimed by this outcome. Indication-triggered inspection is the other half worth writing down: equipment returning from vendor service, from a repair depot, or from travel outside program control has left custody and is inspected on return whether or not anything looks wrong. A detected counterfeit is quarantined rather than returned to the seller as a first move, since returning it destroys the only evidence available to the incident and the reporting obligation both.

##### Firmware Provenance and Integrity Verification

- **Description:** Obtain firmware only from the manufacturer or an authorized distribution channel, verify its signature or published hash against the producer before installation, and record the verified version, source, and verification result for each device so the provenance of what is running is answerable later.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-7(15) (partial) and SR-4 (partial) mappings. Cross-Cutting Discipline is recorded as None because the verification is procedural wherever the device cannot enforce it: where the platform supports signed firmware and secure update, the activity is realized as an automated gate in the update path and is properly recorded as Automate at that point, but the OT and legacy population this outcome exists for largely cannot, and a manual hash check against a manufacturer-published value is the honest form the control takes there. The version and source record produced here is written into the same device inventory the Device and Infrastructure domain's Secure OT/Legacy Device Baselines tracks approved firmware levels in, rather than a second inventory maintained by this capability; that outcome establishes which version is approved and this one establishes that the bytes installed are the manufacturer's. Boot-time verification of the running image is not claimed here, the Device and Infrastructure domain's Endpoint Detection holding SI-7(9) for the endpoint and compute fleet.

#### Supply Chain Risk Management Plan (SCRM)

- **Description:** Author the supply chain risk management plan (SCRM) as this capability's governing deliverable, consolidating the vendor assessment questions and tiering criteria, the contract clause standards and flow-down obligations, the supply chain risk assessment method and the critical component and vendor dependency picture, the sourcing, inspection, and firmware verification requirements, and the team that leads the work with the roles it holds. Approve it, distribute it to the elements it names, protect it from unauthorized disclosure and modification, and revise it as the determinations feeding it change. A program that made every determination in this capability and recorded none of them has, from the position an assessor reads from, made none of them.
- **NIST Control Mapping:** PM-30 (partial), SR-1 (partial), SR-2 (full), SR-2(1) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Endpoint/Workstation, Application/API, ML Model/Artifact, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** SR-2 is claimed full, and the reasoning is the clause-by-clause one the Respond domain's Incident Response Plan (IRP) applied to IR-8 and the Recover domain's Contingency Plan (CP) applied to CP-2 rather than either conclusion carried across. SR-2's three clauses map onto the three activities below without residue: developing the plan for managing supply chain risks across research and development, design, manufacturing, acquisition, delivery, integration, operations and maintenance, and disposal is SCRM Development and Authoring, reviewing and updating it at a defined frequency or as threat, organizational, or environmental change requires is SCRM Periodic Review and Revision, and protecting it from unauthorized disclosure and modification is met by holding it under the marking, version control, and access restriction the program applies to its other authorization artifacts. The comparison that decides the claim is the one CP-2 forced: CP-2 carries seven live enhancements, three of them held by sibling outcomes, which made the base claim a statement about division rather than about completeness. SR-2 carries exactly one enhancement, SR-2(1), and unlike IR-8(1), whose subject is a breach population the framework does not assume, SR-2(1)'s subject is the SCRM team itself, which this outcome constitutes; it is therefore claimed full alongside the base rather than left to a tailoring decision, and no sibling holds any share of either. SR-1 is claimed partial for the supply-chain-family procedures dimension, closing a gap Security Governance Structure's Security Policy Framework opened by name: that outcome holds SR-1's policy tier and records this outcome as the still-missing procedures counterpart, and the pairing is the same disjoint-by-layer arrangement it records for SC-1 with the Key Management Plan (KMP) and IR-1 with the IRP. SR-1 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity. PM-30 is claimed partial for the supply chain risk management strategy dimension the SCRM carries at program level: the risk appetite for supply chain risk, the mitigation approaches the program will accept, and the roles that own the work. The control's own subject is an organization-wide strategy sitting above any single system, and where the program operates beneath such a strategy the SCRM implements it rather than replacing it, which is why the claim is partial; PM-30(1) is not claimed here, being held jointly by the siblings Vendor Security Risk Assessment and Supply Chain Risk Assessment and Dependency Mapping, which perform the identification, prioritization, and assessment it requires. The plan consolidates rather than originates, and each contributing outcome deposits into it from its own side. Vendor Security Risk Assessment supplies the question set, the substitution rules for third-party attestations, the tier criteria, and the reassessment cadence each tier carries. Contract Security Requirements supplies the clause library's tiering, the flow-down obligation, and the compliance monitoring cadence, and its SR-8 notification terms are recorded in the plan beside the reporting path the Respond domain's IRP holds, so no responder has to infer which document governs a supplier compromise. Supply Chain Risk Assessment and Dependency Mapping supplies the assessment method, its cadence and change triggers, and the dependency and concentration picture. Hardware and Firmware Provenance Verification supplies the sourcing rule and its exception path, the counterfeit and tamper indicator set, the inspection triggers, and the firmware verification requirement. All five deployment types and every component class are listed because the plan governs acquisition for the whole estate, and the content that exists in it for no other reason is the OT and legacy sourcing exception path and the isolated enclave's media and equipment transfer terms. Security Impact is High on the baseline-compliance clause of the rating scale: SR-2 and SR-2(1) are both drawn into every categorization tier's baseline, and every determination this capability made is reachable, by an assessor or by the person who has to apply it, only through this document.

##### SCRM Development and Authoring

- **Description:** Author the supply chain risk management plan, consolidating the vendor assessment and tiering criteria, contract clause and flow-down standards, supply chain risk assessment method and dependency picture, and sourcing, inspection, and firmware verification requirements this capability produced, naming the supply chain risk management team, its members' roles and responsibilities, and the activities it leads, and marking and storing the result at the classification and access restriction its content requires.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the plan-development clause of the outcome's SR-2 (full) mapping, the whole of its SR-2(1) (full) mapping, and the protection clause SR-2c requires, which is why marking and storage are stated in the Description rather than assumed: a document naming the program's critical suppliers, its single-source dependencies, and the components it inspects most closely is a targeting aid for anyone who obtains it, and that is the exact concern SR-7's operations security subject describes. It is authored once the determinations it consolidates exist and does not make them itself. The team named under SR-2(1) is a standing cross-functional group rather than a new organization, drawing the ISSE, contracting, procurement, logistics, and the engineering owners of the OT estate, and naming its members by position rather than by individual follows the same rule Security Governance Structure's Security Roles and Responsibilities applies to its responsibility matrix.

##### SCRM Review and Approval

- **Description:** Route the drafted SCRM through stakeholder review, secure formal approval from the accountable authority, and distribute the approved plan to the contracting, procurement, logistics, and engineering elements it assigns responsibilities to.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Approval fixes the frequency at which the plan must be reviewed again, and that frequency is the cadence SCRM Periodic Review and Revision runs on rather than a separate schedule chosen there. Distribution matters more for this plan than for most, because the people whose behavior it governs sit largely outside the security organization: a receiving clerk who never received the inspection requirement will not perform it, and a contracting officer who never received the clause library will award without it. Where the plan's supplier and dependency content is more sensitive than its procedural content, distribute a procedural extract to the operating elements and hold the full document to the approving authority and the SCRM team rather than restricting the whole plan to the point where nobody who needs it can read it.

##### SCRM Periodic Review and Revision

- **Description:** Review the SCRM on the cadence its approval fixed, and revise it when a threat to the supply chain, a change in the program's supplier base or dependency picture, an organizational or contracting change, or a problem encountered in applying the plan makes any determination it records wrong.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries SR-2b of the outcome's mapping and supersedes the One-Time issuance SCRM Development and Authoring produces. The annual cadence is a floor, and the trigger that actually drives revision here is external rather than internal: a supplier acquisition, an ownership change, a public compromise, or a component reaching end of support all invalidate plan content without anything inside the program having changed, which is a pattern the framework's other plan-type deliverables do not share. Revisions are fed by the two sibling remediation registers and by the dependency mapping refresh, so a finding that could only be closed by changing the plan resolves here rather than staying open against an outcome that cannot close it.

### AI/ML Governance

An AI/ML system is settled as a mission decision well before it becomes an engineering one, and every control the Machine Learning domain operates presumes that decision was taken deliberately by someone entitled to take it. What is governed here sits above those controls rather than inside them, spanning the inventory of what the program is actually doing with AI/ML and how much risk each use carries, the responsible AI principles it commits to, the board that admits a use case by tier before data engineering begins, the crosswalk to the AI-specific frameworks the program answers to, and the escalation path for supplier and model risk the technical assessments can surface but not dispose of. Nothing technical is built here: model registration, robustness and adversarial testing, red teaming, model cards, and drift monitoring belong to the Machine Learning domain and are referenced by name rather than restated.

#### AI/ML Use Case Inventory (risk tiering) (governance/approval layer; consumes machine learning domain's technical model registration and inventory)

- **Description:** A program cannot govern AI it does not know it is running, and the uses that reach a fielded decision path without ever having looked like a project are the ones no control has touched. Maintain the authoritative inventory of the AI/ML use cases the program operates or has proposed, fed by the engineering intake path and by active discovery of work already underway, and assign each entry a risk tier from documented criteria covering mission consequence, data sensitivity and authority, human oversight, and autonomy. Reassess the inventory and its tiers on a cadence, since a use case's tier moves when its purpose, its data, or its degree of autonomy changes rather than when its code does.
- **NIST Control Mapping:** PM-5 (partial), PM-11 (partial), RA-3 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Application/API, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** PM-5 is claimed partial and is the framework's first citation of the control, whose subject is an organization-wide inventory of systems rather than of components. What is held here is the AI/ML portion of that inventory together with the defined-frequency update the control requires; the program's full system inventory is unheld anywhere in the framework and is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes. The base is cited because PM-5(1)'s subject is an inventory of personally identifiable information, which belongs to the Compliance domain's Privacy Program Management rather than to this outcome. CM-8 and CM-8(1) are deliberately not reopened: the Machine Learning domain's Model Registration and Inventory Logging holds them for the trained model version written at the certification gate, and the Device and Infrastructure domain's Asset Inventory and Discovery holds them for the compute, storage, and platform-service estate underneath it. A use case is neither of those, and the two registers are linked rather than merged, an entry here pointing at the model versions registered against it, while a registered model version with no use-case entry above it is exactly the finding the discovery activity exists to produce. RA-3 is claimed partial as a third slice of a base control the framework divides by granularity, and both prior claimants are named because the distinction only holds if all three are read together: the Application domain's Deployment Risk Threshold Evaluation assesses a candidate release of the program's own software and the Machine Learning domain's identically named outcome assesses a candidate trained model version, both being system-level assessments of a specific deployable unit performed at a promotion gate. What is claimed here is the assessment performed on a use case at the business and mission level, before a model has been selected or a system exists to score, which is the perspective RA-3b names when it requires risk assessment results and risk management decisions taken from the organization and mission and business process perspectives to be integrated with system-level assessments; the two gate outcomes consume the tier this one assigns rather than producing it, and the control's review and update elements are held here at use-case granularity by the reassessment activity. The Machine Learning domain's Self-Reported ML Risk and Data Profile Questionnaire declined RA-3 on the reasoning that a pre-development declaration reaches neither of the two existing granularities, and that reasoning is left undisturbed: what that activity collects is an unverified statement from the requesting team, and what is claimed here is the adjudicated determination the governance function makes against documented criteria, which is the difference between an input and an assessment. All three RA-3 claims are partial and tracked together. PM-11 is claimed partial for the control's second element, the determination of the information protection needs arising from the program's defined mission and business processes, which is precisely what the tier criteria encode when they fix what review depth and control rigor an AI/ML-enabled mission process requires. It is disjoint by subject from the Application domain's Capability Gap Identification and Planning, which holds the same element for the software development process, and disjoint by element from the sibling AI/ML Governance Review Board, which holds PM-11c; all three are partial and tracked together, and PM-11 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity. RA-2 is not claimed: the impact-level categorization of a system and its information types is the Authorization Management capability's Security Categorization, and a governance tier decides how much oversight a use case receives rather than issuing a categorization against the program's information-type definitions, which is the basis the Machine Learning domain's intake questionnaire and the Data domain's Data Discovery, Labeling, and Classification both recorded. The PM family is not allocated to the Low, Moderate, or High baselines in SP 800-53 Rev 5, being deployed organization-wide independently of any one system's categorization, so neither PM-5 nor PM-11 carries the baseline-compliance argument the framework's High ratings usually rest on, and RA-3, which is allocated to every baseline, is contributed to here rather than satisfied. Security Impact is Moderate on that reading: the inventory and its tiers direct where the Machine Learning domain's controls are applied and at what depth without enforcing anything themselves, and the compensating position is that a use case arriving through the engineering path still meets that domain's ML Use Case Intake and Onboarding. All five deployment types are listed because a model is fielded wherever the program operates, and the components named are the surfaces a use case is realized on, the model artifact, the interface that serves it, and the controller it drives, rather than the register that records them.

##### AI/ML System/Use-Case Discovery and Inventory Intake Process

- **Description:** Establish the inventory's intake path with the Machine Learning domain's ML Use Case Intake and Onboarding submissions as its primary feed, and run periodic discovery across procurement records, cloud AI service usage, and the features vendors have enabled inside products the program already owns, so that AI/ML already in use but never submitted is found rather than assumed absent.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-5 (partial) mapping. Discovery rather than intake is what earns it: an intake path only ever sees the teams that used it, and the two populations it structurally cannot see are the commercial AI service reachable with a corporate card and an API key, and the model a vendor switched on inside a product the program bought for another reason and never re-reviewed. Both are found through procurement and egress records rather than through engineering channels, which makes this the one activity in the capability whose sources sit outside the security and engineering organizations. The unit registered here is the use case rather than the artifact, so an entry persists across retraining and across model substitution, and it is linked to the model versions Model Registration and Inventory Logging writes rather than duplicating them.

##### Risk Tiering Methodology and Criteria Definition

- **Description:** Define the criteria that place each use case in a risk tier, covering the mission consequence of an incorrect or manipulated output, the sensitivity and processing authority of the data involved, whether a person reviews the output before it is acted on, and who can reach the inference interface, and state what each tier buys in review depth, control rigor, and reassessment frequency.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) and PM-11 (partial) mappings, and a tier that does not resolve to a stated consequence is a label rather than a criterion, which is why the required review depth and control rigor are written into the criteria themselves. Tiering on model sophistication is the failure mode worth naming: a small regression model informing a targeting or safety decision outranks a large language model summarizing meeting notes, and a scheme that inverts those two will be overridden by the people it is meant to direct. Autonomy and human oversight do more work than any other criterion, since the same model recommending an action and taking one are different risks with identical technical properties. The criteria consume the answers the Machine Learning domain's Self-Reported ML Risk and Data Profile Questionnaire collects and adjudicate them against evidence rather than accepting them, which is what makes the assigned tier a determination rather than a restatement of what the requesting team declared.

##### Inventory Periodic Review and Reassessment

- **Description:** Review the inventory on the program's cadence and reassess an entry's tier whenever its purpose, data sources, degree of autonomy, or user population changes, closing out entries for use cases the program no longer runs.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the update elements of the outcome's PM-5 (partial) and RA-3 (partial) mappings. Repurposing is the change most likely to move a tier without producing anything a release process would notice, since a model already fielded for one decision and pointed at another has new data authority, a new consequence profile, and frequently a new user population while its weights and its code are untouched; the reassessment trigger is therefore written against purpose and data rather than against deployment. Closing out entries matters as much as opening them, because an inventory that only grows overstates the estate and dilutes the attention each entry receives, and retiring a use case is a governance act distinct from disposing of the artifacts behind it, which runs through the Machine Learning domain's Model Registry Hygiene Report. Where the program's tolerance thresholds are revised by the Risk domain's Risk Appetite and Tolerance Definition, the review is re-run against the new thresholds rather than waiting for the annual cycle.

#### Responsible AI Policy and Principles

- **Description:** Principles a program never wrote down are the ones it will be accused of abandoning and unable to show it held. Author the responsible AI policy stating the program's commitments on fairness and unwanted bias, on transparency about when and how an AI system participates in a decision, on accountability for what a model produces, and on safety and human oversight, expressed specifically enough that a reviewer can tell whether a given design meets them. Trace each commitment to the technical control that enforces it, then publish the result through the program's existing policy machinery and put it in front of the populations whose decisions it constrains.
- **NIST Control Mapping:** None — see Supplemental Guidance
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Application/API, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** No SP 800-53 Rev 5 control takes responsible AI principles as its subject. Fairness across affected populations, disclosure that an automated system participated in a decision, and accountability for a model's output are not obligations the catalog expresses anywhere, which is why NIST issued the AI RMF as a separate framework rather than as a control family, and the catalog's nearest neighbors were each considered and declined. PM-9 is not opened here even though it is unclaimed: the risk management strategy is reserved by name for the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition, a reservation the sibling capability's Security Governance and Steering Committee and Policy Exception Management have both already honored, and a statement of ethical commitments is not a determination of risk tolerance in any case. The policy-and-procedures controls are not reached either: the framework issues family-level policy through Security Governance Structure's Security Policy Framework, and Rev 5 has no AI family for that hierarchy to issue, so the responsible AI policy takes its place in the hierarchy as a program policy with no control family standing behind it. PT-1 is left to the Compliance domain's Privacy Program Charter and Policy Development, and PT-2, PT-3, and RA-8 to the Machine Learning domain's Privacy Requirements Definition; this outcome's subject is deliberately not privacy, and it neither restates nor competes with those determinations. SA-8 is not reopened, being held by the Application domain's Security Requirements Definition and having been declined for a single design property by both the Data domain's Post-Quantum Cryptography Readiness and the sibling capability's Zero Trust Maturity Assessment and Roadmap; its enhancements each name a security engineering principle, and none of them is fairness, transparency, or human oversight. AT-2 and AT-3 are not claimed by the awareness activity, the Security Awareness and Training Program holding both full, with instruction on this policy delivered as curriculum content under its Role-Based Specialized Training rather than as a parallel training program, the same arrangement Hardware and Firmware Provenance Verification records for SR-11(1). Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap and Policy Exception Management both recorded when they did the same. Its contribution to the control mapping is indirect and real: the principle-to-control mapping activity is what converts an unmappable commitment into named Machine Learning domain outcomes that do carry citations, and a principle that survives that activity with nothing behind it is a gap the program can see. All five deployment types and the whole model estate are listed because a principle that applies only to the enterprise-hosted model estate leaves the control-system autonomy stack and the isolated enclave's models governed by nothing, which is the same applicability failure the Policy Taxonomy and Scope/Applicability Definition activity exists to prevent for the policy set generally. Security Impact is Moderate: the outcome closes no exposure of its own, and what it prevents is a board and a set of engineers deciding fairness, transparency, and oversight questions case by case with no written commitment to be measured against.

##### Responsible AI Policy Development

- **Description:** Author the responsible AI policy, stating the program's commitments on fairness and unwanted bias, on disclosing when and how an AI system participates in a decision, on who is accountable for a model's output, and on safety and human oversight, and write each commitment as something a reviewer can test a design against rather than as an aspiration.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A principle no design could fail is not a principle, and the test to apply while drafting is whether a reviewer holding the document could reject a specific proposal with it; a fairness commitment in particular needs a named affected population and a stated measure or it cannot be evaluated by anyone. It is Level 2 as written and rises to Level 1 for any program bound by a departmental responsible AI directive, where the policy is an obligation the program already carries rather than an improvement on its posture. Drafting draws mission owners, legal counsel, and the privacy function alongside the security organization, since most of these commitments constrain what the mission may do rather than how a system is built, and a policy written by the security organization alone will be read as advisory by the people whose choices it is meant to bound. The document takes its place in the tier structure Security Policy Framework defines and is approved, versioned, and reviewed through Policy Lifecycle Management rather than through a workflow of its own.

##### Principle-to-Control Mapping (linking policy to machine learning domain technical controls)

- **Description:** Map each principle in the policy to the specific Machine Learning domain outcomes that enforce it, so that transparency resolves to Model Card Generation, safety resolves to the robustness suites, Red Teaming, and the Rollback/Kill-Switch Mechanism, and a principle with nothing behind it surfaces as a gap rather than standing as a claim.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no control claim of its own and is the reason the outcome carries none either, the enforcement being held entirely by the outcomes it names, each of which brings its own mapping. The direction of travel is what makes it useful: running principle to outcome exposes a commitment nothing implements, while running outcome to principle only confirms that the controls the program already built can be described in the policy's vocabulary. Fairness is the principle most often left mapped to nothing, since the Machine Learning domain's validation suites test robustness, jailbreak resistance, poisoning, and privacy leakage rather than disparate performance across populations, and a program in that position should record the gap in the sense the Control Mapping Methodology's gap identification step describes rather than mapping the principle to the nearest available test and calling it covered. Its cadence is event-driven because the mapping is re-run when the policy is revised or a Machine Learning domain outcome is added or retired, not on a calendar.

##### Policy Publication and Awareness

- **Description:** Publish the approved responsible AI policy through the program's existing policy repository, and have its content reach the model developers, data scientists, and mission owners it binds as part of their role-based curriculum rather than as a one-time briefing.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** This activity carries no independent claim, publication running through Policy Lifecycle Management's Policy Publication and Version Control and instruction through Security Awareness and Training Program's Role-Based Specialized Training, both of which hold the corresponding mappings. The audience worth naming explicitly is the mission owner who proposes a use case rather than only the engineers who build one, because the decisions this policy actually constrains, whether to automate a judgment at all and whether a person will review the result, are taken before any engineering starts. A policy circulated only inside the security organization reaches the population least able to violate it, and in an isolated enclave it needs the locally hosted delivery path Baseline Security Awareness Training already establishes rather than a link to an enterprise platform the enclave cannot reach.

#### AI/ML Governance Review Board

- **Description:** An assigned risk tier is an observation until someone is empowered to act on it, and a use case that reaches engineering on an informal nod leaves no record of what the program agreed to. Charter the board that adjudicates AI/ML use cases, with membership drawn from the mission, security, legal, privacy, and data science functions, a stated decision authority, and a committed turnaround fast enough that teams submit rather than route around it. Decide each use case against the responsible AI policy and its assigned tier by approving it, approving it with named conditions, or rejecting it, and track every decision and condition through to verified closure so that nothing proceeds into the Machine Learning domain's lifecycle on an unrecorded understanding.
- **NIST Control Mapping:** PM-11 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Application/API, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** PM-11 is claimed partial for the control's third element, reviewing and revising the mission and business processes until an achievable set of protection needs is obtained, which is exactly what a board does when it returns a use case with conditions: inserting a human review step before an output may be acted on, withdrawing a data source, or capping the autonomy of what the model drives are revisions to an AI/ML-enabled mission process made because its protection needs were otherwise unachievable. The claim is disjoint by element from the sibling AI/ML Use Case Inventory (risk tiering), which holds PM-11b, and by subject from the Application domain's Capability Gap Identification and Planning, which holds PM-11b for the software development process; all three are partial and tracked together, and PM-11 has no enhancements in SP 800-53 Rev 5. CA-6 was examined at length and is deliberately not claimed, and the conclusion is reached independently rather than carried over from the two engineering gates that reached it before. Those two, the Application and Machine Learning domains' Deployment Risk Threshold Evaluation outcomes, declined the control because a per-build or per-model promotion operates inside an authorization the AO has already granted, and treating it as the authorization act would misstate who authorized what. This board sits at the opposite end of the same lifecycle, deciding before any system, model, or boundary exists, and that timing difference does not produce a different answer: there is nothing yet to authorize, and the control's elements are unperformed either way, no authorizing official being assigned, no system authorized to operate, no inheritance of common controls accepted, and no authorization updated at a defined frequency. What the board issues is permission to begin engineering work under the authorization the program already holds, and the system eventually built from an approved use case still reaches the AO through the Authorization Management capability's Authorization to Operate (ATO) Process, where CA-6 is reserved by name. The Machine Learning domain's Governance Risk-Tier Routing and Review Board Submission recorded the same conclusion from the submitting side, and PM-10 is likewise left to that capability, the organization's authorization process being its subject rather than this board's. PM-29 is not claimed: the risk executive function is held partial by the sibling capability's Security Governance and Steering Committee, a program has one such function rather than one per subject area, and this board is a subordinate body whose unresolved decisions escalate to that committee and whose thresholds align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a competing ladder. All five deployment types and the full model estate are listed because the board adjudicates whatever the program proposes, and the submissions that most need it, an autonomy or sensor model destined for a control system and a model to be fielded inside an isolated enclave where independent review is scarcest, come from exactly the environments a narrower list would drop. Security Impact is Moderate: the board changes which use cases exist and on what terms rather than closing a technical exposure, and a program without one still has the Machine Learning domain's intake and certification gates, which constrain how a use case is built without ever asking whether it should be.

##### Review Board Charter and Membership Definition

- **Description:** Charter the board, stating its purpose, its standing membership by position across the mission, security, legal, privacy, and data science functions, its quorum, which decisions it makes itself and which it recommends to the AO or the steering committee, and the turnaround it commits to at each risk tier.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Membership is stated by position on the same reasoning Role Assignment and RACI/Responsibility-Matrix Documentation records, and the clause that decides whether the board works is the committed turnaround, since the Machine Learning domain's Governance Risk-Tier Routing and Review Board Submission holds every use case out of data engineering until an answer is recorded and a board that answers in weeks is one teams route around by prototyping first and submitting afterward. Naming what the board cannot decide costs a paragraph and prevents decisions that later have to be unwound, which is the point Committee Charter and Membership Definition makes for the steering committee. It is Level 2 rather than Level 1 because a program too small to sustain a separate standing body discharges the function as a named recurring agenda item of the Security Governance and Steering Committee, drawing the mission, legal, and data science participants in for it; what is mandatory is the tier-gated decision below, not the existence of a second forum to take it in.

##### Use-Case Review/Approval Workflow (gated by risk tier)

- **Description:** Define the review path each risk tier follows, from a recorded desk review by the ISSE for the lowest tier through full board adjudication for the highest, and record an approval, an approval with named conditions, or a rejection for every use case before any data engineering or training work is authorized to begin.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PM-11 (partial) mapping, the conditioned approval being where a mission process is revised until its protection needs are achievable. Tiering the review depth is what keeps the board from becoming the bottleneck the Machine Learning domain's submission activity warns about, since routing every use case through a full quorum guarantees that low-consequence work queues behind high-consequence work and teaches teams to avoid the queue. Approval with conditions is the decision that does the most work and the one most often lost: a condition recorded in meeting minutes and nowhere else is not a condition, so each one is written into the intake record that the Machine Learning domain's Routing and Handoff to Scoping, Requirements, and Design opens downstream work from, with a named owner attached. A rejection needs a stated basis and a route back, because a board that only ever says no to a proposal it could have conditioned will stop receiving proposals.

##### Review Board Decision Tracking and Escalation

- **Description:** Record every board decision against its use case with the assigned tier, the conditions imposed, and their owners, verify each condition has been met before the use case reaches certification, and escalate a decision the board cannot reach or a condition a team will not accept to the Security Governance and Steering Committee.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent claim beyond the outcome's, and condition verification is what decides whether the board's decisions mean anything at all. The natural verification point is the Machine Learning domain's Continuous Certification to Field capability, where the model card, the validation report, and the acceptance log are already being reviewed before a version is fielded, so a condition attached at approval is checked by a gate that exists rather than by a follow-up nobody owns. Escalation follows the pattern Governance Decision/Action Item Tracking sets for the steering committee, and a residual the board is asked to carry rather than resolve goes to the Risk domain's Risk Acceptance Process under its authority tiers instead of being accepted at the board's own table, which is the same boundary Policy Exception Management draws between granting a deviation and accepting the risk it leaves. A decision that was made but never recorded is indistinguishable at assessment time from one that was never made, and for this board the record is also the only evidence that a use case was reviewed before the work began rather than after.

#### AI/ML Regulatory Mapping (NIST AI RMF, DoD RAI) (AI/ML-specific layer; complements compliance pillar's general regulatory compliance mapping)

- **Description:** The obligations an AI system carries arrive through instruments no security control catalog contains, and a program that has mapped only its tailored 800-53 baseline has not answered any of them. Identify which AI-specific frameworks, directives, and departmental policies actually bind the program, decompose each into discrete requirements, and map every requirement to the outcomes and controls that satisfy it, recording what is left over as an owned gap rather than as an assumption. Keep the resulting traceability current in both directions and re-run the analysis when an instrument is revised or a new one reaches the program, since this is the fastest-moving obligation set the program carries.
- **NIST Control Mapping:** None — see Supplemental Guidance
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Application/API, OT/ICS Device
- **Security Impact:** Low
- **Supplemental Guidance:** No SP 800-53 Rev 5 control has conformance to a framework outside the catalog as its subject. The catalog treats itself as the control set and reaches external obligation only through the clause each policy-and-procedures control carries requiring policy to be consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines, which Security Governance Structure's Security Policy Framework holds at the policy tier for the families it enumerates, and the nearest neighbors were each considered and declined. PM-1 is not reopened, its clauses already split three ways across that outcome, Security Roles and Responsibilities, and Policy Lifecycle Management. CA-2 covers assessing implemented controls against the tailored baseline and belongs to the Compliance domain's Control Assessment Scheduling and Annual Security Review; a framework crosswalk is not an assessment result, which is the distinction Zero Trust Maturity Assessment and Roadmap drew when it declined the same control for a maturity rating. SI-5 is not stretched to cover the monitoring activity: its subject is security alerts, advisories, and directives concerning vulnerabilities, held by the Device and Infrastructure domain's Vulnerability and Patch Management and the Operate pillar's Correlated Threat Detection and Analytics, and a revision to an AI policy framework is not a security advisory in that sense. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap and Policy Exception Management recorded. Its relationship to the Compliance domain's Regulatory Compliance Mapping is disjoint by population rather than by method: that outcome holds the program's general obligation set, FISMA, DFARS, CMMC, and sector-specific instruments among them, and this one holds the AI-specific instruments only, maintained here because the people able to judge whether a requirement is met are the ones running the model estate. The two should produce one combined requirement register rather than two competing ones, and whatever control position that outcome settles on when it is populated applies to its own population and does not extend to this one. The framework's own gap identification step, described in the Control Mapping Methodology, is the method this outcome applies in the opposite direction, starting from an external requirement and asking which outcome covers it. All five deployment types and the full model estate are listed because an obligation attaches to what a model does rather than to where it runs, and a control-system autonomy model and an isolated enclave's model are both in scope of instruments written without either environment in mind. Security Impact is Low, and the divergence from Zero Trust Maturity Assessment and Roadmap's Moderate is deliberate: that outcome measures the program against an architecture whose closure work is genuinely absent from the estate, whereas the substantive obligations this crosswalk identifies are implemented by outcomes elsewhere that carry their own ratings, including the sibling policy and board outcomes and the Machine Learning domain's card, red team, and robustness work, so what is added here is the ability to answer an external question rather than a change in posture. A program that finds the crosswalk producing large uncovered areas should treat that as a signal to revisit this rating rather than as a property of the outcome.

##### Regulatory/Framework Requirement Mapping and Gap Analysis

- **Description:** Determine which AI-specific frameworks, directives, and departmental policies bind the program and on what basis, decompose each into discrete testable requirements, and map every requirement to the outcomes that satisfy it, recording each unmatched requirement as a gap with a named owner.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Establishing which instruments actually bind the program is the step most often skipped and the one that sizes everything after it, because a framework the program has voluntarily aligned with and a directive it is obligated by call for very different responses to the same unmet requirement, and recording the basis alongside the instrument is what lets a later reader tell them apart. Decompose to the requirement rather than to the function or the principle, since a mapping drawn at the level of a framework's top-level function is unfalsifiable and will be read as coverage by everyone who did not draw it. The gaps that recur are governance-side rather than technical, documented human oversight, evaluation of disparate performance across populations, and disclosure to the people an automated decision affects being the three an 800-53-derived baseline will never produce, and each belongs back in the outcome that would close it rather than being carried as a compliance item nobody can build. Requirement rows produced here join the combined register the Compliance domain's Regulatory Compliance Mapping maintains rather than a second one kept by this capability.

##### Control-to-Requirement Traceability Maintenance

- **Description:** Maintain the traceability record in both directions, so that a change to an outcome identifies the AI framework requirements it affects and a revised requirement identifies the outcomes that must change with it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Bidirectionality is the entire value of the record, since a one-way crosswalk answers an auditor's question once and then silently decays as the outcomes underneath it are revised, which is the failure mode Policy-to-Control Mapping records for the policy set. The record lives with the program's existing traceability tooling rather than in a document maintained by this capability, and where the program authors its System Security Plan in OSCAL through Authorization Management's SSP Machine-Readable Authoring/Maintenance (OSCAL doc-as-code), the AI framework requirements are carried as an additional requirement set against the same control identifiers rather than as a parallel artifact. Reconciliation against the Security Controls Traceability Matrix (SCTM) is what keeps the two from diverging, and the direction of authority is worth fixing in advance: the SCTM governs on what a control's implementation is, and this record governs only on which external requirement that implementation also answers.

##### Regulatory Landscape Monitoring and Update Process

- **Description:** Assign a named position responsibility for watching the AI policy and regulatory landscape, and re-run the mapping and gap analysis whenever an instrument the program is bound by is revised, a new one reaches it, or a use case changes in a way that brings it into scope of requirements that did not previously apply.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate
- **Supplemental Guidance:** The cadence is quarterly rather than annual because AI policy is currently being written faster than the control catalogs that would otherwise absorb it, and an annual watch on this population will routinely be a year behind. An identically named activity sits under the Compliance domain's Regulatory Compliance Mapping for the general obligation set; run the two as one watch with two subject lists rather than as independent functions, since the person who notices a new AI directive is usually the person who notices a new acquisition rule. The trigger that matters most is internal rather than external: a use case that becomes autonomous, reaches a public-facing audience, or begins informing a consequential decision moves into scope of requirements that did not previously apply to it, and this activity takes that signal from the sibling AI/ML Use Case Inventory's reassessment rather than from watching for new publications.

#### AI/ML Vendor/Model Risk Assessment (AI/ML-specific governance/approval layer; complements third-party governance's general vendor security risk assessment and machine learning domain's technical model/API risk assessment)

- **Description:** Four assessments already examine the program's AI/ML suppliers and none of them decides what the program will do about what they returned. Take the findings the Machine Learning domain's Model Selection and Justification, Label Integrity Verification, and Third-Party/Foundation Model API Dependency Governance produce, together with the baseline the sibling Vendor Security Risk Assessment runs on the same vendors, and place each AI/ML supplier and adopted model in an organizational risk tier measured against the program's tolerance. Decide for every open finding whether the program will require a supplier fix, build a compensating control, carry the residual, or stop using the supplier or model, and track that decision through to a recorded disposition.
- **NIST Control Mapping:** RA-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Application/API, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** SR-6 is deliberately not claimed as a fifth slice. The control's obligation is to assess and review supplier risk, and the four slices already tracked jointly, the Machine Learning domain's Model Selection and Justification, Label Integrity Verification, and Third-Party/Foundation Model API Dependency Governance together with the sibling Vendor Security Risk Assessment's general baseline, perform all the assessing there is to perform; what this outcome adds is the disposition of what they found, which is a different verb, and a program that reads this outcome as a fifth questionnaire has built a duplicate of the four. RA-7 is claimed partial for responding to those assessment findings in accordance with the program's risk tolerance, a slice disjoint by finding population from the six the framework already holds: remediation prioritization in Vulnerability and Patch Management, compensating-control disposition in Unpatchable/Legacy Asset Compensating Controls, design-risk disposition in Architecture Risk Tracking, the release-level and model-version-level gate responses in the Application and Machine Learning domains' Deployment Risk Threshold Evaluation outcomes, and the per-model-version acceptance record in Risk Acceptance and Approval Log. None of the six reaches a supplier or acquired-model finding, all are partial and tracked together, and RA-7 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum available specificity. PM-30(1) is not claimed a third time: its prioritization element is held by Vendor Risk Tiering and Periodic Reassessment and its identification element by Critical Component/Vendor Dependency Mapping, and the tier assigned here is an AI/ML overlay folded onto the supplier tier that outcome already assigned rather than a competing rating, since a vendor should carry one tier and what is added are the exposures a general questionnaire does not ask about. CA-5 and PM-4 are not claimed by the tracking activity, both being the plan of action and milestones and reserved by name for the Risk domain's Plan of Action and Milestones (POA&M), the same reservation the sibling capability's Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking honored; a finding the program cannot close through the supplier becomes an accepted risk through the Risk domain's Risk Acceptance Process or an item on that POA&M rather than a third register maintained here. The acceptance authority tiers are likewise the Risk domain's, and this outcome routes a decision into them and records the routing rather than operating a parallel ladder, which is the arrangement Policy Exception Management established for deviations. Air-Gapped/Isolated is included in Deployment Type, and this is where the outcome's footprint differs from the Machine Learning domain's Third-Party/Foundation Model API Dependency Governance, which excludes it for want of a route to a hosted endpoint: a disconnected enclave still runs models it acquired from a supplier and had delivered on media, and the supplier risk travels with the weights whether or not a network path does. Cyber-Physical System (OT/ICS) is included because an autonomy or sensor model is as likely to be vendor-supplied as an enterprise one and is frequently supplied by the same vendor that built the equipment it runs on, which concentrates the exposure rather than dividing it. Security Impact is Moderate: the decisions made here direct and bound a supplier relationship without verifying anything themselves, the verification being held by the four assessments upstream and by the Machine Learning domain's Model Provenance and Integrity Verification, and the residual the program elects to carry is recorded and expired in the Risk domain rather than here.

##### Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow

- **Description:** Place each AI/ML supplier and adopted model in an organizational risk tier that folds the AI-specific exposures onto the supplier tier the general vendor process already assigned, and route any residual the program elects to carry into the Risk domain's Risk Acceptance Process for an authority-tiered decision rather than granting it here.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the risk-tolerance element of the outcome's RA-7 (partial) mapping. The exposures that distinguish an AI/ML supplier from any other are the ones a general security questionnaire has no question for: what the producer will not attest to about its training corpus, how often the model behind a stable API endpoint changes without notice or version, whether the program may continue using a model whose license or availability the supplier later restricts, and what the fallback is if it cannot. A tier that reduces to the vendor's general security posture has added nothing, since that tier already exists. It is Level 2 as written and rises to Level 1 wherever the program's tailored baseline includes SR-6 and the program fields an externally sourced model or a vendor-hosted model API, where the assessments it disposes of are themselves mandatory and a tier is what makes their output actionable. The acceptance decision is routed rather than taken here on the outcome's reasoning, and the routing record is what lets an assessor follow a finding from the assessment that raised it to the authority that carried it.

##### Governance-Level Risk Assessment Findings Escalation and Remediation Tracking

- **Description:** Record each AI/ML supplier or model finding escalated from the technical assessments with its severity, its decided treatment, its owner, and its target date, and drive it to a closed disposition of a supplier fix, a compensating control, an accepted residual, or a decision to stop using the supplier or model.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the response element of the outcome's RA-7 (partial) mapping and claims neither CA-5 nor PM-4, on the reservation the outcome records and on the terms the sibling capability's two remediation trackers already set. It is Level 1 where the tiering above it is Level 2 because an assessment finding with no recorded disposition is an unanswered control obligation rather than an unrefined one, and it is the condition an assessor reading the four upstream assessments will look for. The available termini are narrower here than for a conventional supplier finding and are worth stating before the first one arrives: a model producer will not retroactively fix a training-corpus disclosure gap, and no compensating control removes the exposure of a foundation model whose weights the program cannot inspect, so the honest dispositions for that population are acceptance, substitution for the runner-up the Machine Learning domain's Model Selection and Justification record already names, or withdrawal of the use case through the sibling AI/ML Governance Review Board. A finding that recurs across several model suppliers is a clause problem rather than a supplier problem and belongs back in the sibling capability's Standard Security Clause Library, which is the point Vendor Assessment Findings Remediation Tracking records for the general population.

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
