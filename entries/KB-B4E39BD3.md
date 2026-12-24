---
id: KB-B4E39BD3
subject: "Admin Shell does not resync push notifications after a SignalR automatic reconnect: a job's final Failed sent during the gap never reaches the open job page, which stays Running until a reload"
plane: experiential
question: Why does the Admin Shell background job page stay Running after the job has already failed?
questions:
  - text: Does the Admin Shell reload missed push notifications after the pushNotificationHub reconnects?
  - text: Is a push sent while the SignalR connection is reconnecting lost in Admin Shell?
concepts:
  - id: notification
  - id: background-job
status: active
appliesTo:
  - axis: module
    value: background-jobs
  - axis: surface
    value: admin-shell
anchors:
  - coordinate: /pushNotificationHub
  - coordinate: POST /api/platform/pushnotifications
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 869268ddd5848d41
    conditions: platform=3.1114.0-pr-3175; module:VirtoCommerce.AdminShell=3.1105.0; module:VirtoCommerce.BackgroundJobs=3.1056.0-pr-10-7715; setting:BackgroundJobs:Provider=RabbitMQ; role=administrator
    defect: suspected
    at: 2026-12-14T12:39:56.704Z
    by: session:d0b5f8d6
---
2026-12-14, ADMIN, Admin Shell job page of SitemapDownloadJobHandler (bad store, fails 4/4). Without a network drop, the page showed Failed with the error within about 1 s of the push (2/2). With the browser offline 25 s and the connection surviving, the page showed Failed as soon as the held frames arrived. With the browser offline 45–70 s, the client timed out ("Server timeout elapsed") and reconnected. The page stayed "Running / Attempt 1 of 4" with Cancel visible for 3+ min after the server had stored Failed (2/2), and showed Failed only after a reload. After the reconnect the client sent no history request. The deployed vc-shell bundle builds the hub with withAutomaticReconnect() and registers onclose and Send/SendSystemEvents handlers, but no onreconnected. History is loaded only at app start (POST /api/platform/pushnotifications take 10). So a push sent during the gap is lost, and the server does not replay it.
