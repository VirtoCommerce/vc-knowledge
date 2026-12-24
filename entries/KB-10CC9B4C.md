---
id: KB-10CC9B4C
subject: "Admin Shell #/my-notifications never shows a new IndexProgressPushNotification live: the SignalR frame arrives, but the vc-shell notification store drops that type, and the page reloads only when store.realtime grows"
plane: experiential
question: Does an index-build notification appear live on Admin Shell #/my-notifications without Refresh?
questions:
  - text: Why do job notifications appear live on My notifications but index notifications do not?
  - text: Is IndexProgressPushNotification pushed over SignalR pushNotificationHub?
  - text: Which notification types does the vc-shell notification store ignore?
status: active
appliesTo:
  - axis: surface
    value: admin-shell
anchors:
  - coordinate: /pushNotificationHub
  - coordinate: POST /api/search/indexes/index
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: fc29324087e24d0f
    conditions: platform=3.1114.0-pr-3175; module:VirtoCommerce.AdminShell=pr-31 build (bundle index68234); vc-shell=67b0465; role=Administrator
    defect: suspected
    at: 2026-12-15T09:09:53.693Z
    by: session:cd3bfa71
---
With #/my-notifications open on page 1 as admin, three POST /api/search/indexes/index builds (Member) each pushed Send + SendSystemEvents frames of IndexProgressPushNotification on wss pushNotificationHub within ~0.1 s, with and without the affinity cookie; the page did not change. A PruneExpiredTokensJob run (JobProgressPushNotification) reloaded page 1 at once and brought the three index rows in with it. vc-shell's store ingest() returns early for EXCLUDED_NOTIFICATION_TYPES = ["IndexProgressPushNotification"], and the page (PR vc-module-admin-shell#31 list.vue) reloads only on store.realtime.value.length changes, so index notifications appear only on Refresh or the next job push. A second push for an id already listed (job Running -> Succeeded) also does not refresh the row.
