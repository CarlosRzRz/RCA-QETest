# Retrieval scope
Use the Azure DevOps MCP read-only WIQL query operation for organization `aspentechnology`, project `AspenTech SAFe`. Search and compile bugs only when all of the following match:

| Field | Required value |
|---|---|
| Work Item Type (`System.WorkItemType`) | Post Development Bug |
| Product Name (`Custom.ProductName`) | Aspen Unified Scheduling or Aspen Unified Planning |
| Reported Version (`Custom.ReportedVersion`) | V16.3 |
| State (`System.State`) | Closed |
| Severity (`Microsoft.VSTS.Common.Severity`) | 1-Critical or 2-High |
| Resolution Description (`Custom.ResolutionDescription`) | Fixed |
| Area Path (`System.AreaPath`) | Exactly one of the four paths below |

- `AspenTech SAFe\ZZ - Archive\Orchard ART\Grape`
- `AspenTech SAFe\ZZ - Archive\Orchard ART\Pineapple`
- `AspenTech SAFe\ZZ - Archive\Orchard ART\Tomato`
- `AspenTech SAFe\ZZ - Archive\Orchard ART\Avocado`

Use exact area-path equality, not `UNDER`, so descendant paths are excluded. The severity reference name above is the Azure DevOps field corresponding to the requested `Commmon.Severity`. Do not substitute `Primary Version For Fix` for Reported Version.

## WIQL
Execute with MCP `wit_query` action `wiql`, `orgName` = `aspentechnology`, `project` = `AspenTech SAFe`, and `top` = 1000:

```sql
SELECT [System.Id]
FROM WorkItems
WHERE [System.TeamProject] = @project
  AND [System.WorkItemType] = 'Post Development Bug'
  AND [Custom.ProductName] IN ('Aspen Unified Scheduling', 'Aspen Unified Planning')
  AND [Custom.ReportedVersion] = 'V16.3'
  AND [System.State] = 'Closed'
  AND [Microsoft.VSTS.Common.Severity] IN ('1-Critical', '2-High')
  AND [Custom.ResolutionDescription] = 'Fixed'
  AND [System.AreaPath] IN (
    'AspenTech SAFe\ZZ - Archive\Orchard ART\Grape',
    'AspenTech SAFe\ZZ - Archive\Orchard ART\Pineapple',
    'AspenTech SAFe\ZZ - Archive\Orchard ART\Tomato',
    'AspenTech SAFe\ZZ - Archive\Orchard ART\Avocado'
  )
ORDER BY [System.Id] ASC

```

The WIQL tool limits each response to 1,000 items. If a page reaches the limit, repeat the same query with `AND [System.Id] > <last returned ID>` in the WHERE clause, retaining the ascending ID order, until a page contains fewer than 1,000 items. Preserve one query `ASOF` timestamp across pages if supported; otherwise disclose that concurrent changes can affect completeness. Do not silently truncate results.

Retrieve each resulting work item's fields using MCP `wit_work_item` action `get_batch` in supported batches. Compile a table with ID and work-item link, title, product, reported version, state, severity, resolution, area path, and assignee; include Primary Version For Fix when available to help assess RCA eligibility. Recheck all filter fields from retrieved records, disclose records changed or unavailable between query and fetch, and do not claim a complete snapshot when consistency cannot be established. Report the query time, total and counts by product, and any access, query, pagination, or missing-field gaps.

If a query fails because a field or area path cannot be resolved, report the exact error and request the correct value or access. Do not drop a filter, guess a replacement, broaden an area to descendants, or present partial results as a complete compilation. A retrieval match is not automatically RCA-eligible: apply the separate RCA scope gate in `../SKILL.md` before investigating a bug.
