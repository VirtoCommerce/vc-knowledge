---
id: KB-E79FEA93
subject: "The AngularJS admin header bell never loads the stored notification history: after a reload it is empty until a live SignalR push arrives"
plane: experiential
question: "POST /api/platform/pushnotifications and /pushNotificationHub: does the AngularJS admin bell load stored notification history on page load?"
questions:
  - text: Why is the old admin bell empty after F5 although the history API has unread rows?
  - text: Which admin UI shows past push notifications after a reload?
  - text: Does the AngularJS bell badge count the stored unread notifications?
concepts:
  - id: notification
status: active
appliesTo:
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: POST /api/platform/pushnotifications
  - coordinate: /pushNotificationHub
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 869268ddd5848d41
    conditions: platform=3.1114.0-pr-3175-9ad6; module:VirtoCommerce.AdminAngularJs=3.1103.0
    at: 2026-12-13T23:01:08.391Z
    by: session:d0b5f8d6
---
With 4 unread rows in POST /api/platform/pushnotifications (newCount 4), a full reload of the AngularJS platform admin showed the header bell empty ("Nothing to see here") and no badge. No POST /api/platform/pushnotifications request fired on load; only items pushed live over /pushNotificationHub after the load appear. "View all notifications" opens the System events blade, which does call the API and lists all stored rows newest-first. Source agrees: vc-module-admin-angular-js pushNotifications/headerNotificationWidget.js is an in-memory list filled only by addNotification from the hub. The vc-shell Admin Shell (/apps/admin-shell/) bell does load the stored history: it showed a badge after a reload.
