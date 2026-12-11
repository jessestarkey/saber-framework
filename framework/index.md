# Security Architecture & Baseline Engineering Reference (SABER) Framework

This is the rendered book form of the SABER framework's markdown source. Start with the Introduction chapter that follows for framework purpose, the POMAV model, and document conventions.

The framework's structure, decisions, and content were directed by the author. Prose throughout the document was drafted with AI assistance, and all content was reviewed and approved by the author prior to publication.

This framework and its source material are for internal program use only. To request direct access to the source repository, for self-use, adaptation, or edits, reach out to the author on GitHub ([@jessestarkey](https://github.com/jessestarkey)).

## Version History

| Version | Date | Author | Description of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-08-27 | Jesse Starkey | Initial release: SABER framework complete across all three pillars (Protect, Operate, Manage), twelve focus areas, dotted-decimal ID scheme, and Quarto PDF build. |
| 1.1 | 2026-11-08 | Jesse Starkey | Renamed Continuous Certification to Field to Certification to Field and reordered the Artificial Intelligence capabilities to follow the MLSecOps lifecycle stages. Added data trust tiers, federated learning participants, and a block on rolling back to withdrawn model versions. |
| 1.2 | 2026-11-08 | Jesse Starkey | Broadened scope to DoW programs at IL5, IL6, and higher under DoD RMF, JSIG, or ICD 503, with framework-neutral authorization artifacts. Closed Moderate-baseline control gaps, recalibrated Maturity Model and Security Impact, and rewrote the prose in a more direct style. |
| 1.3 | 2026-11-10 | Jesse Starkey | Added an AI Cyber Test and Evaluation methodology, with operational adversarial re-testing and a model evidence annex for the authorization package. Shortened the outcome rationale and activity guidance by about 60% and renamed domains to focus areas to avoid confusion with security domains. |
| 2.0 | In progress | Jesse Starkey | Governing plans name the products the Security Implementation Plan selects, so their procedures can be followed as written. Added agentic AI controls for agent memory, multi-agent coordination, capability composition, and fail-closed tool mediation. Certification now covers named use cases, and a model can enter ahead of its first use case. Nineteen control claims were added where an outcome already did the work, found by checking a full control selection. Detection now writes rules for AI and agent threats, covers MITRE ATLAS, and emulates AI techniques. Twenty-one more claims were added, and new activities cover portable storage sanitization, privacy notices, coding agent credentials, and wireless transmit power. The SSP template narrates each capability as a whole. Post-Quantum Cryptography Readiness now carries NSA's immediate post-quantum actions: an inventory that flags exposed systems and records mitigations, supplier readiness questions, hybrid key exchange as an interim step, and live detection of weak cryptography. Malicious Code Protection now scans the files users upload into applications. Vulnerability prioritization now follows CISA BOD 26-04's decision model, with a public exposure tag and a check for prior compromise when a known exploited flaw gives total control. |
