---
id: KB-D8CC9C1F
subject: With the platform Redis configured (VirtoCommerce.MFA 3.1008.0-pr-13-2fa0) the xAPI change-code path shares the wrong-code cap with the sign-in step on fresh connections, and a second requestMfaChangeCode inside the interval answers a new ticket with resendSecondsRemaining 30 and sends no second email
plane: experiential
question: Do updateMfaUserMode wrong change codes and requestMfaChangeCode resend honour the shared MFA cap and interval without INGRESSCOOKIE after the Redis fix?
questions:
  - text: Is the change-code cap on updateMfaUserMode enforced without instance pinning on vcst after VCST-6506?
status: active
appliesTo:
  - axis: feature
    value: mfa-store-modes
  - axis: surface
    value: xapi
anchors:
  - coordinate: Mutation.updateMfaUserMode
  - coordinate: Mutation.requestMfaChangeCode
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcst_qa
    build: 08dd1fa0d541f512
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; setting:MultiFactorAuthentication.StoreMode=CustomerChoice (own AGENT-TEST-MFA store); setting:MultiFactorAuthentication.MaxCodeAttempts=3 (module default); setting:MultiFactorAuthentication.CodeResendInterval=30s (module default)
    at: 2026-12-02T14:44:52.725Z
    by: session:72c740d5
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; setting:MultiFactorAuthentication.StoreMode=CustomerChoice (own run store)
    at: 2026-12-03T13:27:03.614Z
    by: session:16a1ae8b
    bodyHash: e058232ddcc6
    who: Lenajava1
    note: "2026-12-03: a maintainer's second requestMfaChangeCode ~3 s after the first answered succeeded true, resendSecondsRemaining 27, and no new journal row within 90 s."
---
vcst 2026-12-02, CustomerChoice AGENT-TEST-MFA store, confirmed customers with a session minted while their mode was Off, no INGRESSCOOKIE (Node fetch, no cookie jar). Account 1: requestMfaChangeCode, then updateMfaUserMode(enabled true) with a wrong code three times -> errorCode invalid_code x3, then the RIGHT code -> succeeded false, errorCode code_attempts_exceeded, stored mode (GET /api/mfa/modes/users/{id}) still Off. Account 2 (mode Enabled by admin PUT): two wrong change codes (invalid_code) plus one wrong grant_type=mfa sign-in code (invalid_code), then the RIGHT sign-in code -> 400 code_attempts_exceeded, no access_token: one cap shared by both steps. Four accounts, two requestMfaChangeCode calls 0.2-0.3 s apart: both succeeded=true, two different twoFactorTokens, resendSecondsRemaining 30 on both answers, journal rows 1 each time.
