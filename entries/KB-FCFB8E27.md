---
id: KB-FCFB8E27
subject: On Notifications 3.1026.0 a fresh MfaSignInEmailNotification journal row is redacted at once, so a test cannot read the MFA sign-in code from the journal
plane: experiential
question: How can a test read the emailed MFA sign-in code when the notification journal body is redacted?
questions:
  - text: Can readLatestMfaCode still find the MFA code in POST /api/notifications/journal after content isolation?
  - text: Is a MfaSignInEmailNotification body readable in the journal within the sensitive retention window?
status: active
appliesTo:
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /api/notifications/journal
  - coordinate: GET /api/notifications/journal/{id}
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 4a09281f85dc46ab
    conditions: platform=3.1112.0; module:VirtoCommerce.Notifications=3.1026.0; module:VirtoCommerce.MFA=3.1011.0-pr-19-863a
    at: 2026-12-11T13:07:43.337Z
    by: session:a0c4027f
    who: Dan-BV
---
On vcptcore_qa1 (platform 3.1112.0, Notifications 3.1026.0, MFA 3.1011.0-pr-19-863a, gateway SendGrid) a password grant for a disposable MFA customer answered two_factor_required; the MfaSignInEmailNotification row created seconds later had status Sent, isContentRedacted true and body "[REDACTED] content-ref:<id>". The Notifications API exposes no route to read the content by its ref (swagger paths: journal search/get, send, schedule, scheduleresend, templates), and the module README says content is encrypted and deleted after a successful send. So a sign-in code cannot be read from the journal at all on this build, not even inside Notifications.Content.SensitiveRetention (60 min); a test needs a recipient address that really receives mail.
