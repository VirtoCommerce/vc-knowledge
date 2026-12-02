---
id: KB-6F6C2AE9
subject: In a concurrent burst of wrong codes at POST /connect/token grant_type=mfa, the account lockout counts only the InvalidCode attempts; checked codes logged FailedAttemptNotRecorded are not counted, so 7 codes were checked across 3 code-limit periods while accessFailedCount reached only 4
plane: experiential
question: How many of the wrong MFA codes checked in a concurrent burst are counted toward the account lockout (accessFailedCount)?
questions:
  - text: Does FailedAttemptNotRecorded raise accessFailedCount?
  - text: Can parallel wrong MFA codes delay the account lockout?
  - text: Are sequential wrong MFA codes counted exactly toward the lockout?
  - text: How many wrong MFA codes can be checked before lockout with parallel bursts?
status: active
appliesTo:
  - axis: feature
    value: account-lockout
  - axis: grant
    value: mfa
  - axis: kind
    value: concurrency
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /connect/token
  - coordinate: POST /api/platform/security/sign-in-log/search
  - coordinate: GET /api/platform/security/users/id/{id}
evidence:
  - method: observation
    deployment: vcst_qa
    build: 08dd1fa0d541f512
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; setting:MultiFactorAuthentication.MaxCodeAttempts=3; setting:IdentityOptions.Lockout.MaxFailedAccessAttempts=5; user:lockoutEnabled=true
    defect: suspected
    at: 2026-12-02T15:43:46.587Z
    by: session:72c740d5
    who: Lenajava1
---
REST only, own store StoreMode=Enabled, fresh lockoutEnabled Customer accounts, accessFailedCount read by GET /api/platform/security/users/id/{id} and confirmed by sequential wrong-password lockout probes (lockout at 5 failures, wrong codes and wrong passwords share the counter). Sequential: 3 wrong codes on one ticket gave invalid_code x3 and count 1,2,3; the 4th gave code_attempts_exceeded (count stays 3); 2 more wrong passwords locked it. Three wrong codes launched 50, 150 or 400 ms apart were all counted (count 3). 20 concurrent wrong codes (3 bursts): sign-in log 1 InvalidCode + 1 or 2 FailedAttemptNotRecorded, count 1, and the probe locked after 4 more wrong passwords. Every checked code that was not counted carried a FailedAttemptNotRecorded row (no silent loss seen on this path). One account, a burst per code-limit period (10 min): period 1 and 2 each 1 InvalidCode + 1 FailedAttemptNotRecorded, period 3 2 InvalidCode + 1 FailedAttemptNotRecorded; count 1, 2, 4, lockoutEnd null after 7 checked codes; one more wrong password locked it.
