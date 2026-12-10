# AspenTech Definition of Done Guidelines
**Document:** Definition of Done (DoD) Guidelines (G3504)  
**Version:** 1.3  
**Source:** User-provided parsed guideline text  
**Scope:** DoD baselines at User Story, Feature, Capability, and Epic levels.

This file is a working summary of the provided guideline, not a replacement for the controlled source document. The source summary available here does not establish section numbering; cite the named criterion and document version rather than inventing a section number.

## Criteria relevant to RCA
Evaluate the applicable work-item level and verify the corresponding evidence. The guidelines emphasize observable artifacts rather than unsupported completion claims:
- **Requirements and traceability:** acceptance criteria should be clear, testable, and linked to relevant work and test evidence.
- **Review:** peer review should be completed, with blocking review concerns resolved.
- **Testing and quality gates:** relevant unit/component, integration, and acceptance tests should be run; automated tests and enforced CI quality gates should pass.
- **Risk and nonfunctional checks:** applicable nonfunctional and security checks should be completed.
- **End-to-end validation:** appropriate end-to-end validation should demonstrate the intended behavior.
- **Documentation and acceptance:** required documentation should be updated, and PO/PM acceptance should be recorded where applicable.

These are investigation criteria, not proof that a particular bug violated the DoD. Identify the applicable level, cite the story/feature and test/PR/build evidence, and distinguish missing evidence from evidence of a failed gate.

## How to cite this reference
Cite **G3504 v1.3** plus the named criterion (for example, acceptance criteria traceability, peer review, automated CI quality gates, or PO/PM acceptance). Consult the controlled guideline for exact wording and section numbering when available.
If the official text or the artifacts needed to verify a criterion are unavailable, disclose the gap and mark the finding **Insufficient reference** or **Unable to Determine**, as appropriate.
