---
id: KB-5D6CFF92
subject: "The back-office password reset email of a Manager does not depend on the account's StoreId: sent the same with StoreId set or empty"
plane: experiential
question: Does a Manager's StoreId change the back-office reset-password email (POST /api/platform/security/users/{loginOrEmail}/requestpasswordreset)?
questions:
  - text: What breaks if StoreId is cleared on back-office Manager accounts?
  - text: Which template and sender does requestpasswordreset use for a Manager without a store?
  - text: Why did requestpasswordreset return 200 but send no email?
status: active
appliesTo:
  - axis: actor
    value: back-office-non-admin
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /api/platform/security/users/{id}/requestpasswordreset
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    conditions: platform=3.1108.0-pr-3191-97ad; userType=Manager
    at: 2026-12-03T10:38:15.065Z
    by: session:74428e8d
---
On vcptcore_qa1 (platform 3.1108.0-pr-3191-97ad) POST /api/platform/security/users/{loginOrEmail}/requestpasswordreset for a non-admin Manager sent ResetPasswordEmailNotification (status Sent, same sender, empty tenant = the global template, subject "Reset password link") both with StoreId=B2B-store and with StoreId cleared; both emails were delivered. In source (SecurityController, requestpasswordreset) the StoreId is not read: the reset link is built from the request host, and a Customer-role user gets nothing. A second request inside RepeatedResetPasswordTimeLimit returns 200 with {nextRequestAt} and sends nothing — a missing email right after a first request is that throttle, not the store.
