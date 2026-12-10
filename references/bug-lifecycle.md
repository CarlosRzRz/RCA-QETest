# AspenTech Bug Processing and Lifecycle Procedure
**Document:** AspenTech Bug Processing and Lifecycle Procedure (P3402)  
**Version:** 11.0  
**Source:** User-provided parsed procedure text  
**Scope:** Process baseline for AspenTech bug intake, triage, lifecycle, investigation, testing, escalation, and corrective/preventive actions.

This file is a working summary of the provided procedure, not a replacement for the controlled source document. Use the official document for exact state definitions, role assignments, severity/priority tables, and any details not summarized below. Do not invent missing section numbers or process requirements.

## Criteria relevant to RCA
- P3402 distinguishes in-development bugs from post-development bugs. Confirm and report the bug's actual work-item type and lifecycle context rather than treating all bugs alike.
- Customer-reported post-development bugs are triaged through CS&T. P1/P2 issues require immediate evaluation. The "Defining" state does not stop the ART SLO clock.
- Section 7 requires RCA for customer-reported P1-P4 bugs and recording the root cause at the "Validating" state.
- Section 8 requires initiation of the CAPA system for bugs escalated to L3/L4/L5.
- Agile teams are expected to attach unit-test results, create or update regression test cases, and verify fixes in the target environment.
- Apply the procedure's severity, impact, priority, ownership, escalation, and state-transition rules only when the corresponding work-item evidence is available. Do not infer compliance from a final state alone.

## How to cite this reference
Cite **P3402 v11.0, §7** for customer-reported P1-P4 RCA and root-cause recording at Validating; cite **§8** for CAPA initiation for L3/L4/L5 escalations. For other criteria above, cite the named process criterion and document version unless the controlled source supplies a verifiable section number.
When the official text or relevant work-item history is unavailable, state that explicitly and mark the affected process finding **Insufficient reference** or **Unable to Determine**, as appropriate.
