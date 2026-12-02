---
id: KB-EE31A6E8
subject: "On Notifications 3.1022.0-pr-212 the AngularJS Notification activity feed has no Search in body switch (filter panel: Status and Date only) and its Notification Info blade has no Preview command"
plane: experiential
question: What filters and commands does the AngularJS admin's Notification activity feed and its details blade show after the notification content-isolation change?
questions:
  - text: Does the old admin notification log still have a Search in body filter?
  - text: Does the AngularJS Notification Info blade still have a Preview command for the email body?
  - text: Does the AngularJS notification journal have a notification type filter?
status: active
appliesTo:
  - axis: admin
    value: angularjs
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: POST /api/notifications/journal
  - coordinate: POST /api/notifications/{id}/templates/{id}/rendercontent
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 780f328603e5e970
    conditions: platform=3.1108.0-pr-3191-97ad; module:VirtoCommerce.Notifications=3.1022.0-pr-212-b77b; module:VirtoCommerce.AdminAngularJs=3.1101.0
    at: 2026-12-02T16:36:55.635Z
    by: session:0b912df1
    who: Lenajava1
  - method: observation
    deployment: vcptcore_qa1
    build: 780f328603e5e970
    conditions: module:VirtoCommerce.Notifications=3.1022.0-pr-212-b77b; platform=3.1108.0-pr-3191-97ad; module:VirtoCommerce.AdminAngularJs=3.1101.0
    at: 2026-12-02T16:48:13.234Z
    by: session:0b912df1
    bodyHash: 58a99f7fb097
    who: Lenajava1
    note: "Re-observed in REG-2026-12-02-1741 (NOTIF-088): same toolbar and filter panel; Status=Error gave 40 Error-only rows of 67; Notification Info blade toolbar empty; template Preview tab (Email confirmation default) rendered via POST rendercontent 200."
---
AngularJS admin, More > Notifications > Notification activity feed. Toolbar: Refresh, Resend messages; a filter-options button and a 'Search keyword...' box. The filter panel holds only Status (All/Success/Processing/Error) and Date (Any time/Today/Yesterday/Last 24 hours [default]/Last 7 days/Last 30 days/Custom range) plus Clear filters - no Search in body switch and no notification type filter (the type is a grid column). Status=Error left only Error rows (40 of 67 in the last 24 h). Opening a row shows a blade titled with the subject, section 'Notification Info': Message ID, Created at, From, To, CC (when set), Sending attempt count, Subject; no Preview command, no body, and no type or status field. Source (vc-module-notification PR 212) removed only the search-in-body switch and the Preview command; the type filter and the type/status detail fields never existed in this admin. The template editor Preview tab (Notification list > type > Templates > template) still renders the template with its sample data.
