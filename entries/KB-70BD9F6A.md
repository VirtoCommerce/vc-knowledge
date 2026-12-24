---
id: KB-70BD9F6A
subject: A PropertiesUpdateBulkAction posted to /api/bulk/actions stores a DateTime product property as the same UTC instant that was sent, within about 2 s
plane: experiential
question: What value does POST /api/bulk/actions with PropertiesUpdateBulkAction store for a DateTime product property sent as a UTC ISO string, and when is it visible?
status: active
appliesTo:
  - axis: surface
    value: rest-api
anchors:
  - coordinate: POST /api/bulk/actions
  - coordinate: GET /api/catalog/products/{id}
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: fb7b9a9262e9a43a
    conditions: platform=3.1120.0; module:VirtoCommerce.Catalog=3.1059.0; module:VirtoCommerce.BackgroundJobs=3.1056.0; module:VirtoCommerce.BulkActionsModule=3.1007.0
    at: 2026-12-23T21:15:10.365Z
    by: session:142c8b3e
---
Posted POST /api/bulk/actions with actionName PropertiesUpdateBulkAction, contextTypeName PropertiesUpdateBulkActionContext, dataQuery.listEntries = two products (type "product"), and properties = the full catalog property object (valueType DateTime) whose values[0].value was an ISO string with a Z designator. The response is a BulkActionPushNotification with a jobId; the update runs as a background job. Read back with GET /api/catalog/products/{id}?respGroup=ItemInfo,ItemProperties, the value was visible within about 2 s on both products. Three consecutive runs ("2026-11-20T10:00:00.000Z", "2026-11-20T23:30:00.000Z", "2026-11-21T01:15:00.1234567Z") were each stored and returned as the same instant with a Z (fractional seconds kept to 7 digits, no day roll-over). GET /api/platform/jobs/{jobId} returned an empty body for these jobs, so poll the product read-back, not the job, to know when the write has landed. The stand host is a Linux container (likely UTC), so this does not by itself show host-offset behaviour; the string-to-UTC parsing is catalog 3.1059.0's fix of VCST-6984.
