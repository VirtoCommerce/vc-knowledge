---
id: KB-EDC7B845
subject: Concurrent wrong passwords at POST /connect/token grant_type=password are each checked and logged InvalidPassword but raise accessFailedCount by about one per burst, so the 5-failure lockout engages only after ~90 wrong passwords
plane: experiential
question: Does POST /connect/token grant_type=password count every wrong password toward the account lockout when the wrong passwords arrive concurrently?
questions:
  - text: Can parallel wrong-password requests bypass the 5-attempt account lockout?
  - text: Why is accessFailedCount 1 after 20 parallel wrong passwords?
  - text: How many wrong passwords can be checked before lockout when they are sent in parallel?
  - text: Is AccessFailedCount updated atomically on the token endpoint?
status: active
appliesTo:
  - axis: feature
    value: account-lockout
  - axis: grant
    value: password
  - axis: kind
    value: concurrency
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /connect/token
  - coordinate: GET /api/platform/security/users/id/{id}
  - coordinate: POST /api/platform/security/sign-in-log/search
evidence:
  - method: observation
    deployment: vcst_qa
    build: 08dd1fa0d541f512
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; setting:IdentityOptions.Lockout.MaxFailedAccessAttempts=5 (platform default); user:lockoutEnabled=true; instances=2
    defect: suspected
    at: 2026-12-02T15:29:31.910Z
    by: session:72c740d5
    who: Lenajava1
---
REST only, disposable lockoutEnabled Customer accounts on an own store, fresh account per experiment, accessFailedCount read by GET /api/platform/security/users/id/{id} and confirmed by sequential lockout probes. Sequential control: wrong passwords 1-4 answered 400 login_failed with accessFailedCount 1,2,3,4; the 5th answered user_is_temporary_locked_out and set lockoutEnd (+15 min). 20 concurrent wrong passwords (3 bursts on 3 accounts): 20x 400 invalid_grant/login_failed, sign-in log 20 InvalidPassword rows, accessFailedCount 1, lockoutEnd null. Repeating 20-wide bursts on one account: count 0->1->2->3->4 after bursts 1-4 (80 InvalidPassword rows, no lock); burst 5 locked it after 12 more InvalidPassword (8 answered user_is_temporary_locked_out) - 92 wrong passwords checked before the lockout instead of 5. Five wrong passwords launched 50 ms apart: 5 InvalidPassword, count 1; 150 ms apart: count 4; 400 ms apart: locked at the 5th. No exception or trace in App Insights. Source (vc-platform 3.1101.0): the grant reads the user through the cached FindByNameAsync clone and CustomUserManager.UpdateUserAsync patches that clone's AccessFailedCount/LockoutEnd onto a freshly reloaded row, so a stale copy overwrites a newer count (or collides with ConcurrencyFailure).
