# Facility Command Center V2

Independent management prototype in `v2/index.html`. The original root dashboard remains unchanged.

## Run
Open `index.html` locally in a modern browser (no package installation, backend or external scripts). The embedded data comes only from the existing public repository, `building-backlog-dashboard@15703558f8abdcb3aa91799694a80eafaa8e291a` (88 records, 50 outstanding, 37 completed, 1 unknown). It is not the latest password-protected Monitor or a live feed.

Local JSON import accepts Schema 1: object with `schemaVersion`, `label`, `source`, `asOf` (YYYY-MM-DD), `scope` (backlog/all), `totalReported`, and `tasks` array. Every task requires a unique string `id`, nonempty `title`, `owner`, status (open/working/blocked/verify/closed/unknown), `plan`, `received`, and `actual` (ISO date or empty), height (true/false/null), hours and cost (nonnegative number or null). Other text fields: category, requester, location, note, blocker, decisionOwner, nextAction, evidence, sourceIssue; reviewed is boolean.

Use the private offline copy for restricted data. Do not import confidential datasets on public hosting; client storage and JSON/CSV exports are not access-controlled enterprise storage. No private Monitor credential, personnel constraint, or newly collected data is included in this repository.

## Capabilities
- Executive control center with recalculated backlog/due-date buckets, source scope and selection
- Searchable work orders with per-owner/date/status filters, CSV and JSON export
- Risk triage by source flag and explicit keyword rules (review required, not a safety approval)
- Blocker list and structured decision owner / next action fields
- Capacity planning using only supplied hours and costs; missing values are unknown
- Data quality checks, duplicate candidates, local audit log
- Local edits, new tasks, close gate requiring actual date and evidence, and risk review recorded for flagged tasks

## Boundaries
This is an offline, client-side V2 prototype. LocalStorage is not a shared database, durable backup, authentication or tamper-proof audit. Changes do not affect the source Monitor. Risk labels and blocker classifications are indicative and require verification. Production would need controlled identity/RBAC, server validation, authoritative data integration, append-only audit, backups, security review and acceptance testing. Browser and mobile end-to-end verification was not available on the executor; JavaScript model/HTML-renderer smoke tests passed.

No automatic Pages deployment. Follow root PAGES_RELEASE_POLICY.md: validate and obtain release approval before running manual publish workflow.
