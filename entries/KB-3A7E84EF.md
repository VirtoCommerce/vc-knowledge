---
id: KB-3A7E84EF
subject: Turning MFA off in /account/security requires the emailed change code; a wrong code shows "That code didn't work." and leaves the user mode Enabled
plane: experiential
question: Turning MFA off in /account/security (requestMfaChangeCode, updateMfaUserMode) — is an emailed change code required, and what happens with a wrong code?
questions:
  - text: What does the storefront show when the MFA change code is wrong?
  - text: Can a customer switch MFA off without the emailed code?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: surface
    value: xapi
anchors:
  - coordinate: /account/security
  - coordinate: Mutation.requestMfaChangeCode
  - coordinate: Mutation.updateMfaUserMode
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    conditions: module:VirtoCommerce.MFA=3.1008.0-pr-16-631a; store=B2B-store; setting:MultiFactorAuthentication.StoreMode=CustomerChoice
    at: 2026-12-04T08:56:33.553Z
    by: session:791e67d1
    who: kutasinaelena
---
vcptcore 2026-12-04, MFA 3.1008.0-pr-16, B2B-store CustomerChoice. A user whose mode was Enabled opened /account/security (widget 'On'), clicked 'Turn off', and a code field appeared; an email arrived (MfaSignInEmailNotification, subject 'Your sign-in code'). Entering 000000 showed "That code didn't work." and GET /api/mfa/modes/users/{id} still read Enabled. Entering the emailed code switched the widget to 'Off — Signing in needs only your password.' and the mode to Off; the next password sign-in asked for no code.
