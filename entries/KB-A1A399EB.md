---
id: KB-A1A399EB
subject: Admin Shell #/my-notifications shows Status "Succeeded" for a failed or canceled JobProgressPushNotification
plane: experiential
question: What status pill does the Admin Shell My notifications screen show for a failed or canceled background job notification?
questions:
  - text: Why does a failed job show Succeeded on #/my-notifications
  - text: How does admin-shell map JobProgressPushNotification outcome to a status
  - text: Does the notifications status column read outcome or errorCount
status: active
appliesTo:
  - axis: surface
    value: admin-shell
anchors:
  - coordinate: /my-notifications
  - coordinate: POST /api/platform/pushnotifications
evidence:
  - method: observation
    deployment: vcptcore_qa1
    conditions: module:VirtoCommerce.AdminShell=pr-31@071ad02b; vc-shell-framework=2.17.0; role=administrator
    defect: suspected
    at: 2026-12-15T08:00:25.103Z
    by: session:cd3bfa71
---
On vcptcore_qa1 (admin-shell build from PR vc-module-admin-shell#31), POST /api/platform/pushnotifications returns JobProgressPushNotification rows with outcome Failed (plus an error string) or Canceled, finished set, and no errorCount/errors. The #/my-notifications Status column renders these as a green "Succeeded" pill while the same row's module template shows a red icon and "Failed". The client mapper notificationKind() only treats errorCount, errors[] or /error|fail/ in notifyType+title as failure and otherwise maps finished => success; it never reads outcome or error. 11 Failed and 10 Canceled job rows of 100 were mislabelled. Index/export/sample-data notifications signal failure through errorCount/errors and are labelled Failed correctly.
