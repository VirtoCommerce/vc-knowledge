---
id: KB-D8BB08E8
subject: POST /api/sql-queries/execute-query/{id} with no body, a null body or a JSON array body returns 500 NullReferenceException from SqlQueriesController.ExecuteQueryById, before connection validation
plane: experiential
question: What does POST /api/sql-queries/execute-query/{id} return when the request body is missing?
status: active
appliesTo:
  - axis: surface
    value: rest-api
anchors:
  - coordinate: POST /api/sql-queries/execute-query/{id}
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 5195277d47d0cbb4
    conditions: module:VirtoCommerce.SqlQueries=3.1012.0-pr-40-2d84; platform=3.1116.0
    defect: suspected
    at: 2026-12-17T19:54:45.501Z
    by: session:51f4ebd5
---
With no body, "null" or "[]" the endpoint returned 500 "System.NullReferenceException ... at VirtoCommerce.SqlQueries.Web.Controllers.Api.SqlQueriesController.ExecuteQueryById" with the stack trace in the response, for configured, unconfigured and legacy connection names alike (so the 400 connection check is never reached). With {} or {"parameters":[]} it validated and ran normally. execute/{id}/{format} accepts "[]" without error.
