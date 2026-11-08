# Security Architecture & Baseline Engineering Reference (SABER) Framework

This is the rendered book form of the SABER framework's markdown source. Start with the Introduction chapter that follows for framework purpose, the POMAV model, and document conventions.

The framework's structure, decisions, and content were directed by the author. Prose throughout the document was drafted with AI assistance, and all content was reviewed and approved by the author prior to publication.

This framework and its source material are for internal program use only. To request direct access to the source repository, for self-use, adaptation, or edits, reach out to the author on GitHub ([@jessestarkey](https://github.com/jessestarkey)).

## Version History

| Version | Date | Author | Description of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-08-27 | Jesse Starkey | Initial release: SABER framework complete across all three pillars (Protect, Operate, Manage), twelve domains, dotted-decimal ID scheme, and Quarto PDF build. |
| 1.1 | 2026-11-08 | Jesse Starkey | Renamed the Application (AP-4) and Artificial Intelligence (AI-6) capability Continuous Certification to Field (CCTF) to Certification to Field (CtF), so it supports periodic baseline releases as well as continuous per-build fielding. Reordered and renumbered the Artificial Intelligence capabilities to follow the OpenSSF MLSecOps whitepaper's lifecycle stages (Validation and Continuous Delivery is now AI-5, Certification to Field AI-6, Continuous Training AI-7, Model Serving AI-8), and redrew Figure 6-1 with Continuous Training as a loop. Added data trust tiers (AI-2.1.1), federated learning participants (AI-7.4.1), and a block on rolling back to withdrawn model versions (AI-8.14). |
