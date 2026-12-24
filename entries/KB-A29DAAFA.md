---
id: KB-A29DAAFA
subject: BackgroundJobs 3.1053 lists each same-named job handler as its own row named by full type; enqueue by the shared short name returns 404
plane: experiential
question: Does GET /api/background-jobs/registered list every module's LogEntityChangesJobHandler, and how is a shared short name resolved by POST /api/background-jobs/enqueue?
status: active
appliesTo:
  - axis: surface
    value: rest-api
anchors:
  - coordinate: /api/background-jobs/registered
  - coordinate: /api/background-jobs/enqueue
evidence:
  - method: observation
    deployment: vcptcore_qa1
    at: 2026-10-13T19:26:50.936Z
    by: session:3a76f237
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_qa1
    build: b060cfa3ad2ce28e
    at: 2026-11-30T10:41:24.935Z
    by: session:8377b258
    bodyHash: 330edc78b4b0
    who: kutasinaelena
    note: "2026-11-30: registered list has 83 rows, 10 LogEntityChangesJobHandler rows (Quote added) each named by full type, triggerable=false; short-name enqueue 404, full-name enqueue 400 internal, also with a forged {id} payload."
  - method: observation
    deployment: vcptcore_qa1
    build: 869268ddd5848d41
    conditions: module:VirtoCommerce.BackgroundJobs=3.1056.0-pr-10-7715; platform=3.1114.0-pr-3175-9ad6; engine=Hangfire
    at: 2026-12-14T08:36:38.627Z
    by: session:d0b5f8d6
    bodyHash: 330edc78b4b0
    note: "2026-12-14 on backgroundjobs 3.1056.0-pr-10: 83 rows, 83 distinct (handlerType,payloadType) pairs and names; 10 LogEntityChangesJobHandler rows named by full type, triggerable=false; short-name enqueue 404 (also with forged {id} payload); full-name enqueue 400 internal."
  - method: observation
    deployment: vcptcore_qa1
    build: 22a5a28e6db6e7aa
    conditions: module:VirtoCommerce.BackgroundJobs=3.1056.0-pr-10-280e; platform=3.1114.0
    at: 2026-12-15T16:58:53.004Z
    by: session:d0b5f8d6
    bodyHash: 330edc78b4b0
    note: 2026-12-15, 83 rows, 10 LogEntityChangesJobHandler rows by full type; short name 404; full type name 400 internal, also with forged {id} payload.
---
On BackgroundJobs 3.1053.0-pr-7-3bcd (Hangfire engine), GET /api/background-jobs/registered returned 65 rows where 3.1052.0 returned 57: the single LogEntityChangesJobHandler row became 9 rows, one per installed module (Catalog, CatalogPersonalization, Content, Customer, DynamicAssociations, Inventory, Marketing, Pricing, Store), each with name equal to its full handler type name and triggerable=false; unique names kept their short name and flags. POST /api/background-jobs/enqueue with {name:'LogEntityChangesJobHandler'} returned 404 'No registered background job named ...'; with a full type name it returned 400 'is internal and cannot be triggered on demand' (lower-cased full name resolved the same way). The Hangfire dashboard shows the handler name (e.g. IndexChangesJobHandler) and 'Recurring: <id>' as job names. GET /api/background-jobs/recurring returned lastRunUtc=null for every item while /hangfire/recurring showed recent last executions.
