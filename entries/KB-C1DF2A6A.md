---
id: KB-C1DF2A6A
subject: The old admin's Notification list shows raw notificationTypes.<Type>.displayName / .description keys for notification types whose owning module ships no locale entry
plane: experiential
question: Why does the back-office Notifications > Notification list show raw notificationTypes.<Type>.displayName keys for some notification types?
status: active
appliesTo:
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: GET /api/notifications
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: b060cfa3ad2ce28e
    conditions: platform=3.1107.0; module:VirtoCommerce.Notifications=3.1022.0-pr-212-b77b
    defect: suspected
    at: 2026-11-30T11:47:34.866Z
    by: session:8377b258
    who: kutasinaelena
---
In the AngularJS admin, Notifications > Notification list (47 types, 3 pages), the name and description of some types render as the raw localization keys notificationTypes.<Type>.displayName / notificationTypes.<Type>.description, e.g. DeliverySkippedEmailNotification, OtpSignInEmailNotification, the Renewal* types, SalesRepMessage, SubscriptionAnnualReminder — types registered by other modules. The Notifications module's own types are localized. The same raw key for DeliverySkippedEmailNotification was seen on the build before Notifications 3.1022.0-pr-212, so it is not caused by the content-isolation change. The Admin Shell shows readable names for the same types.
