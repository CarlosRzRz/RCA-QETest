# RCA-QETest

This repository contains the `scheduling-bug-rca` skill and supporting references for evidence-based AspenTech bug retrieval and root-cause analysis (RCA).

## Included skill

- `SKILL.md` — main skill definition and end-to-end RCA workflow.

## Reference files

- `references/retrieval-scope.md` — strict Azure DevOps retrieval filters and WIQL paging rules.
- `references/bug-lifecycle.md` — working summary of AspenTech Bug Processing and Lifecycle Procedure (P3402 v11.0).
- `references/definition-of-done.md` — working summary of Definition of Done Guidelines (G3504 v1.3).
- `references/generators.md` — role-based investigation and analysis instructions:
  - BugInvestigator
  - FishboneDiagram
  - RootCauseDetermination
  - EscapeAnalysis
  - 5Whys
  - CAPAGenerator
  - ReportGeneration

## What this skill does

1. Retrieves matching closed Post Development Bugs from Azure DevOps using exact scope criteria.
2. Applies an RCA eligibility gate per bug before analysis.
3. Collects evidence from work items, links, PRs, commits, tests, and build/release artifacts.
4. Produces structured RCA analyses and an executive report.
5. Requires explicit citation of evidence and process criteria (P3402/G3504).

## RCA eligibility gate

A bug is analyzed only if all required fields match:

- Product Name = Aspen Unified Scheduling
- Work Item Type = Post Development Bug
- Primary Version For Fix = V16.3
- Severity = 1-Critical or 2-High

If any required field is missing, eligibility is marked undetermined and RCA is not performed.

## Output expectations

The final report includes:

- Executive summary
- Business and technical impact
- Technical and process root cause
- Fishbone summary and ranked potential causes
- Escaped quality gate findings
- Corrective and preventive actions
- Risk and recurrence estimate (or `Unable to Determine` when unsupported)
- Appendix with evidence matrix, search log, and detection-gate mapping

## Operating constraints

- Read-only investigation (no updates to ADO artifacts).
- No unsupported assumptions.
- Clear separation of Fact / Hypothesis / Unable to Determine.
- No individual blame; focus on systemic/process conditions.
