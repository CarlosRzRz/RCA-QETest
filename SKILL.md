---
name: scheduling-bug-rca
description: Search and compile Aspen Unified Scheduling and Planning Post Development Bugs from Azure DevOps, and perform evidence-based executive RCA for qualifying Scheduling bugs using Azure DevOps artifacts and AspenTech DoD and bug-lifecycle references. Use for the specified bug retrieval scope or a qualifying Scheduling bug investigation.
---
# Scheduling bug RCA
## Retrieval scope
For requests to search or compile bugs, read and follow `references/retrieval-scope.md`. The Azure DevOps MCP query retrieves both Aspen Unified Scheduling and Aspen Unified Planning bugs using the requested reported-version, state, severity, resolution, and area filters. Retrieval is read-only and does not by itself authorize an RCA.
## RCA scope gate
Before performing RCA on each bug, verify that ALL of the following fields match. If a field does not match, report which one and do not analyze that bug. If a required field is unavailable, mark eligibility undetermined and do not analyze it:
- Product Name: Aspen Unified Scheduling
- Work Item Type: Post Development Bug
- Primary Version For Fix: V16.3
- Severity: 1-Critical or 2-High
Azure DevOps: organization `aspentechnology`, project `AspenTech SAFe`.
The retrieval filter uses **Reported Version**, not **Primary Version For Fix**. A retrieved bug may therefore be outside or undetermined for RCA, particularly a Planning bug; do not silently substitute one field or expand the RCA scope. A retrieval-only request does not require the RCA gate.
## Step 1 - Load process references
Read `references/definition-of-done.md` and `references/bug-lifecycle.md` (note their version/date).
Treat the references as process baselines, not proof that a process step occurred. Cite the document and its section/criterion alongside the observed work-item, PR, test, or release evidence. If a criterion cannot be verified from an artifact, mark it "Unable to Determine"; do not infer compliance or noncompliance. If a reference is incomplete or a placeholder, disclose that and mark affected process-compliance findings "Insufficient reference".
## Step 2 - Collect artifacts (use the Azure DevOps MCP tools)
Use the connected Azure DevOps MCP for organization `aspentechnology` and project `AspenTech SAFe`. If the connector is unavailable or lacks access, do not claim to have investigated the artifacts; report the blocked sources and request that the user configure/authorize the connection.
Retrieve and cite IDs/links for each:
1. Bug: all scope-gate fields, description, repro steps, expected/actual results, area/iteration, assignee, tags, attachments, assignment and state history, and discussion/comments.
2. Parent User Story, Feature, and Epic, including acceptance criteria.
3. Related tasks, related bugs, and other linked work items; expand relations where possible.
4. Pull requests: description, review threads and outcomes, reviewers, changed files, linked builds, and branches.
5. Commits/changesets linked to the bug or PRs.
6. Test cases/plans/runs/results, and pipeline/build/release results linked to the story or fix.
Record artifact IDs and links. Search for relevant unlinked artifacts and maintain a search log using the `BugInvestigator` instructions in `references/generators.md`. List every unavailable or unlinked artifact as a gap; do not imply that a search found nothing unless the relevant source was queried.
## Step 3 - Run the analyses in sequence
Use the corresponding instructions in `references/generators.md`:
1. `BugInvestigator` collects evidence only and explicitly reports gaps.
2. `FishboneDiagram`, `RootCauseDetermination`, `EscapeAnalysis`, and `5Whys` analyze the collected evidence. Maintain the evidence matrix for significant claims and the detection-gate mapping in `references/generators.md`. Keep observations, hypotheses, and unknowns distinct.
3. `CAPAGenerator` proposes evidence-linked actions; label owner, priority, due date, or risk-reduction estimates as recommendations where the evidence does not establish them.
4. `ReportGeneration` synthesizes the analyses into the executive report without adding unsupported claims.
Compare observed artifacts with the DoD and lifecycle references. Evaluate whether expected artifacts or gates are present and whether they provide evidence of completion; mere linkage or a passing status is not by itself proof that the relevant requirement was adequately tested.
## Step 4 - Final report
Use the executive report format in `references/generators.md`. Include a fishbone summary and ranked potential causes, followed by the evidence matrix, search log, and detection-gate mapping as an appendix. Other detailed analysis may be included when requested; do not replace the required executive sections with a shorter template.
## Rules
- Read-only: never modify work items, PRs, test plans, or pipelines during an investigation.
- Separate verified facts, analytical hypotheses, and missing evidence. Cite ADO artifact IDs/links and process-reference criteria for factual claims.
- Do not state a root cause without supporting evidence. If multiple causes remain plausible, rank them and explain the uncertainty; prefer "Low" confidence over speculation.
- Prefer causes that explain both how the defect was introduced and why it escaped detection.
- Do not blame individuals. Frame causes as process, requirements, design, tooling, or system conditions.
- Do not invent business impact, test coverage, ownership, dates, recurrence probabilities, or risk ratings. Use "Unable to Determine" and explain the evidence gap when needed.
- Keep recommendations specific and verifiable, but distinguish recommendations from established facts.
- The process documents are internal baselines; summarize their relevant criteria and do not reproduce large sections verbatim.
