---
id: KB-5E4A68EA
subject: "Abandoned-cart reminder: the cron is a global (platform) setting; Enable and HoursUntilCartAbandoned are applied per store"
plane: experiential
question: Where are the abandoned cart reminder settings (enable, cron, hours) configured, globally or per store?
questions:
  - text: Is there a store-level cron for the abandoned cart reminder email?
  - text: Why does the global Cart settings group show only the abandoned-cart cron expression?
  - text: How do I turn on abandoned cart notifications for one store?
status: active
appliesTo:
  - axis: surface
    value: rest
anchors:
  - coordinate: GET /api/stores/{id}
  - coordinate: GET /api/platform/settings
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    at: 2026-12-04T13:09:50.821Z
    by: session:e9846b85
    who: kutasinaelena
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    at: 2026-12-10T12:00:46.788Z
    by: session:94834e38
    bodyHash: f6fdce3ecdef
    note: "Platform 3.1111.0 / Cart 3.1019.0 AngularJS admin #!/workspace/settings: group Cart > Abandoned Cart Reminder shows only the cron; B2B-store carries Enable + HoursUntilCartAbandoned, no cron."
---
Admin (Vue Admin Shell) Settings > Settings > Cart | Abandoned Cart Reminder shows only Cart.AbandonedCartReminder.CronExpression (value '0 2 * * *', default '0 9 * * *'); no Enable switch is rendered there. GET /api/stores/B2B-store carries Cart.AbandonedCartReminder.Enable=true (default false) and Cart.AbandonedCartReminder.HoursUntilCartAbandoned=40 (default 120) and no cron setting. The journal shows AbandonedCartEmailNotification rows created daily at ~02:02 UTC, matching the global cron. So: schedule is global; on/off and the abandonment threshold are per store.
