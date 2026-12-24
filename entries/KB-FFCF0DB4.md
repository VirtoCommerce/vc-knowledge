---
id: KB-FFCF0DB4
subject: On SqlQueries 3.1012.0-pr-40, save accepts any connectionStringName that starts with "SqlQueries." (case-insensitive, even "SqlQueries." alone) whether configured or not; the unconfigured name is refused only at run/export/preview with 400 "Connection string '<name>' is not available."
plane: experiential
question: Does POST/PUT /api/sql-queries accept a SqlQueries.-prefixed connectionStringName that is not configured, and what happens when such a query is run?
questions:
  - text: Is the SqlQueries. prefix check case-sensitive?
  - text: What error does a saved SQL query with an unconfigured connection string give at run or export?
  - text: Can a saved SQL query keep a connection string name that database-information does not list?
status: active
appliesTo:
  - axis: surface
    value: admin-spa
  - axis: surface
    value: rest-api
anchors:
  - coordinate: POST /api/sql-queries
  - coordinate: PUT /api/sql-queries
  - coordinate: POST /api/sql-queries/execute/{id}/{id}
  - coordinate: POST /api/sql-queries/execute-query/{id}
  - coordinate: POST /api/sql-queries/execute-preview
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 5195277d47d0cbb4
    conditions: module:VirtoCommerce.SqlQueries=3.1012.0-pr-40-2d84; platform=3.1116.0; role=administrator
    at: 2026-12-17T19:53:03.060Z
    by: session:51f4ebd5
    note: "distinct: Same coordinates as KB-915F0E99 but a later build whose save-time validation changed: unlisted prefixed names are now saved and refused only at run."
---
database-information listed only SqlQueries.VirtoCommerce. POST /api/sql-queries returned 200 and stored the name verbatim for "SqlQueries.AgentTestNope", "sqlqueries.X", "SQLQUERIES.X" and the bare "SqlQueries."; PUT changing an existing query to an unconfigured "SqlQueries.X" also returned 200. Names without the prefix ("VirtoCommerce", "SqlQueriesX.Foo", a leading space) returned 400 "Connection string '<name>' is not available. Only names starting with 'SqlQueries.' are allowed."; an omitted name returned 400 "Connection string name is required.". For the stored unconfigured names, POST execute/{id}/{csv|xlsx|html}, POST execute-query/{id} with a JSON object body, and execute-preview returned 400 "Connection string '<name>' is not available." (no prefix hint). execute-preview with "sqlqueries.VirtoCommerce" (lower case) resolved to the configured connection and reached the database, so lookup is case-insensitive. The Admin edit blade shows the stored unconfigured name in the Connection string name select (whose only option is the listed name) with no warning; opening the report runs it and shows the 400 text inline plus a "400: Bad request" banner. This differs from 3.1011.0, where save refused an unlisted prefixed name (KB-915F0E99).
