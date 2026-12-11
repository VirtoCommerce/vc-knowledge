---
id: KB-F5A49BF0
subject: "Admin SPA code screen: an expired code shows \"That code has expired. Request a new one.\" and keeps the screen with Resend; the 3rd wrong code shows \"Too many incorrect codes. Wait a few minutes and sign in again.\" and removes the code field"
plane: experiential
question: What does the Admin SPA #!/sign-in-code screen show for an expired MFA code and after the third wrong code?
questions:
  - text: How does the Backoffice sign-in code screen handle code_expired?
  - text: What does the Admin sign-in show when the MFA wrong-code limit is reached?
  - text: Does the Backoffice show the remaining wait after too many wrong codes?
status: active
appliesTo:
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 4a09281f85dc46ab
    conditions: platform=3.1112.0; module:VirtoCommerce.MFA=3.1011.0-pr-19-863a; setting:MultiFactorAuthentication.Enabled=true
    at: 2026-12-11T14:43:00.798Z
    by: session:a0c4027f
    who: Dan-BV
---
Global MultiFactorAuthentication.Enabled=true, a Manager with lockout enabled and a confirmed email. Password → #!/sign-in-code "Enter the sign-in code", "We sent a code to <masked email>.", Resend after 30 s. A code entered 5:16 after sending: alert "That code has expired. Request a new one.", still on the code screen with "Resend code" and "Back to sign in"; accessFailedCount stays 0. Wrong codes 1 and 2: "That code didn't work. Check it and try again." The 3rd: "Too many incorrect codes. Wait a few minutes and sign in again." — the code field and Sign in button disappear, only "Back to sign in" stays; the exact seconds are not shown. Signing in again during the wait goes straight to the same message with no new code.
