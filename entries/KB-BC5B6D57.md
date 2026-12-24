---
id: KB-BC5B6D57
subject: On the mfa grant a code submitted more than 5 min after it was sent answers code_expired (lockoutSecondsRemaining null) and costs no attempt; the third wrong code then answers code_attempts_exceeded with lockoutSecondsRemaining 598
plane: experiential
question: What does POST /connect/token grant_type=mfa answer for an expired sign-in code and for the wrong code that spends the last attempt?
questions:
  - text: Does an expired MFA code count toward the wrong code limit?
  - text: Which storefront message is shown for an expired MFA sign-in code?
  - text: Does code_attempts_exceeded carry lockoutSecondsRemaining on the last wrong code?
status: active
appliesTo:
  - axis: module
    value: virtocommerce.mfa
  - axis: surface
    value: rest-api
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: POST /connect/token
  - coordinate: /sign-in
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 8039dba9365477d9
    conditions: module:VirtoCommerce.MFA=3.1011.0-pr-19-863a; platform=3.1112.0; theme=2.65.0-alpha.2732; setting:MultiFactorAuthentication.Enabled=false; userStoreMode=AdminManaged; orgMfaMode=Required
    at: 2026-12-10T19:59:16.910Z
    by: session:4259f7cd
---
vcptcore_qa1, MFA 3.1011.0-pr-19-863a, global MFA off, an AdminManaged run store, a customer whose organization MFA mode is Required. The storefront /sign-in password step answered two_factor_required and sent a code (journal createdDate T). At T+6:01 the storefront sent grant_type=mfa, storeId=B2B-store with a 6-digit code: HTTP 400 invalid_grant, errors[0].code=code_expired, "The code has expired. Request a new one.", lockoutSecondsRemaining null. The storefront showed that text in an alert above the password form (the code step closed, back to email + password). Within the same 10-minute window, a new password grant and three wrong codes on its two-factor token answered invalid_code, invalid_code, then code_attempts_exceeded with lockoutSecondsRemaining 598; a fourth code answered the same. So the expired submission did not count as a wrong code, and the code that spends the last attempt already reports the limit and the wait.
