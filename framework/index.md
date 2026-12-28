# Security Architecture & Baseline Engineering Reference (SABER) Framework

This is the rendered book form of the SABER framework's markdown source. Start with the Introduction chapter that follows for framework purpose, the POMAV model, and document conventions.

The framework's structure, decisions, and content were directed by the author. Prose throughout the document was drafted with AI assistance, and all content was reviewed and approved by the author prior to publication.

The SABER is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose if you credit the SABER Framework, link to the license, and say what you changed. Its source is at [github.com/jessestarkey/saber-framework](https://github.com/jessestarkey/saber-framework), where questions and suggestions are welcome as issues.

## Version History

| Version | Date | Author | Description of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-08-27 | Jesse Starkey | Initial release: SABER framework complete across all three pillars (Protect, Operate, Manage), twelve focus areas, dotted-decimal ID scheme, and Quarto PDF build. |
| 1.1 | 2026-11-08 | Jesse Starkey | Renamed Continuous Certification to Field to Certification to Field and reordered the Artificial Intelligence capabilities to follow the MLSecOps lifecycle stages. Added data trust tiers, federated learning participants, and a block on rolling back to withdrawn model versions. |
| 1.2 | 2026-11-08 | Jesse Starkey | Broadened scope to DoW programs at IL5, IL6, and higher under DoD RMF, JSIG, or ICD 503, with framework-neutral authorization artifacts. Closed Moderate-baseline control gaps, recalibrated Maturity Model and Security Impact, and rewrote the prose in a more direct style. |
| 1.3 | 2026-11-10 | Jesse Starkey | Added an AI Cyber Test and Evaluation methodology, with operational adversarial re-testing and a model evidence annex for the authorization package. Shortened the outcome rationale and activity guidance by about 60% and renamed domains to focus areas to avoid confusion with security domains. |
| 2.0 | In progress | Jesse Starkey | Governing plans now name the products the Security Implementation Plan selects, so their procedures can be followed as written. Added agentic AI controls, use-case-based model certification, and governance for the AI the program uses in its own security work, and extended detection to AI threats and MITRE ATLAS. Added more than fifty control claims and several activities found by checking a full control selection. Unified the application, model, identity, and cryptographic inventories, and aligned post-quantum readiness and vulnerability prioritization with NSA guidance and CISA BOD 26-04. Threat model risks now enter the program risk register, and new modeling tool, rule set, and ATT&CK or ATLAS releases trigger re-review. Added System Restoration and Reconstitution, Inference Session and Cache Isolation, and activities closing gaps a whole-framework review found, renamed Annual Security Review to Security Control Assessment to cover the initial assessment, and named the SCA's role in the assessment plan and report. |
