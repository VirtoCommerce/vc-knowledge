---
id: KB-F5DF440E
subject: scheduleresend of a delivered (status Sent) password-reset message is refused with 409 "has expired or been deleted" and creates no journal row
plane: experiential
question: What does POST /api/notifications/scheduleresend answer for the id of a just-delivered (status Sent) ResetPasswordEmailNotification message?
questions:
  - text: Can an admin resend a password reset email that was already delivered?
  - text: Does resending a Sent notification create a new journal row on the content-isolation build?
status: active
appliesTo:
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /api/notifications/scheduleresend
  - coordinate: POST /api/platform/security/users/{id}/requestpasswordreset
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 780f328603e5e970
    conditions: module:VirtoCommerce.Notifications=3.1022.0-pr-212-b77b; platform=3.1107.0; smtp=delivers (rows reach Sent)
    at: 2026-12-02T16:20:13.841Z
    by: session:0b912df1
    who: Lenajava1
    note: "distinct: KB-F8E5F779 is a mixed batch with a time-expired id and KB-38591616 is the accepted (200) resend; this is a single id refused because the message was DELIVERED seconds earlier, inside the 60 min window - content is deleted on delivery, not only at retention end."
  - method: observation
    deployment: vcptcore_qa1
    build: 780f328603e5e970
    conditions: platform=3.1108.0-pr-3191-97ad; module:VirtoCommerce.Notifications=3.1022.0-pr-212-b77b; smtp=delivers (rows reach Sent)
    at: 2026-12-02T16:31:58.098Z
    by: session:0b912df1
    bodyHash: c8dd9be1aae1
    who: Lenajava1
    note: "REG-2026-12-02-1727: fresh reset row Sent in 0.17 s; scheduleresend [id] 409 with the same text naming the id; recipient journal count 1 before and 1 after. A redacted reset row from 2026-11-27 (status Error, older than 60 min) resent alone also answered 409 with the same text and created no row."
---
On Notifications 3.1022.0-pr-212-b77b, a password reset was requested for a fresh platform user (POST /api/platform/security/users/{user}/requestpasswordreset); its journal row reached status Sent in under a second. POST /api/notifications/scheduleresend with [that row id], a few seconds later, answered 409 with the JSON string "Content of messages <id> has expired or been deleted. Trigger the original action again, for example request a new password reset." The journal count for that recipient stayed 1 before and after. The content of a delivered message is deleted on delivery, so it cannot be resent even inside the 60 min sensitive window.
