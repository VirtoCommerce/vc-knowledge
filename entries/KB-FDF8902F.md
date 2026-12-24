---
id: KB-FDF8902F
subject: "SqlQueries restore counts its skip/unconfigured-connection \"Warning.\" lines as import errors: the job ends \"Completed with errors\" and \"Imported 'VirtoCommerce.SqlQueries' with N error(s)\" even though valid queries are restored"
plane: experiential
question: Does a SqlQueries-only platform restore report errors when the backup contains legacy or unconfigured-connection queries, and are the valid queries still restored?
questions:
  - text: Why does a SqlQueries restore finish with 'Completed with errors' and an Import error banner?
  - text: Are SqlQueries skipped-query warnings counted as restore errors?
  - text: Does a deleted SQL query come back with the same id after a SqlQueries backup restore?
status: active
appliesTo:
  - axis: module
    value: virtocommerce.sqlqueries
  - axis: surface
    value: admin-api
anchors:
  - coordinate: POST /api/platform/import
  - coordinate: POST /api/platform/export
evidence:
  - method: observation
    deployment: vcptcore_qa
    conditions: platform=3.1116.0-pr-3205-ca8d; module:VirtoCommerce.SqlQueries=3.1012.0-pr-40-2d84; passwordProtect=false
    at: 2026-12-18T06:41:57.638Z
    by: session:51f4ebd5
---
Seeded one query (connection SqlQueries.VirtoCommerce), exported only VirtoCommerce.SqlQueries unencrypted via POST /api/platform/export (archive part VirtoCommerce.SqlQueries.json, key SqlQueries, 123 rows incl. the seed), deleted the seed, restored the same archive selecting only SqlQueries. The seed came back with the same id and identical name/query/connectionStringName/description (createdDate/modifiedDate reset to the restore time); no other row changed and the count returned to the archive count. The restore notification however showed 'Restore finished' with a red module row, 'Completed with errors', an 'Import error' banner and final line "Imported 'VirtoCommerce.SqlQueries' with 64 error(s)": the 64 entries were all 'Warning.'-prefixed lines — 59 "SQL query '<name>' (Id=…) was skipped: Connection string 'VirtoCommerce' is not available. Only names starting with 'SqlQueries.' are allowed." and 5 "Connection string '<name>' is not configured on this host; 1 imported query uses it. Re-point them in the Admin UI before the first run." So warnings are surfaced through the errors channel; a stand holding legacy queries can never show a clean SqlQueries restore.
