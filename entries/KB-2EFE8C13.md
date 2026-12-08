---
id: KB-2EFE8C13
subject: A non-admin security manager can issue an API key for, and reset the password of, a non-admin user whose roles exceed its own; only administrators are protected
plane: experiential
question: Can a non-admin call POST /api/platform/security/users/apikeys or POST /api/platform/security/users/{id}/resetpassword for a user with more permissions than itself?
status: active
appliesTo:
  - axis: area
    value: platform-security
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /api/platform/security/users/apikeys
  - coordinate: POST /api/platform/security/users/{id}/resetpassword
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 004ec34d8e8a71eb
    conditions: platform=3.1110.0-pr-3197-8a68; role=platform:security:access+read+update+create+update:role scoped
    defect: suspected
    at: 2026-12-07T13:33:48.395Z
    by: session:368e9888
    who: Dan-BV
    note: "distinct: About acting on a NON-admin user with more rights than the actor (key issue, password reset), not about setting isAdministrator as in KB-BCE409F8."
  - method: observation
    deployment: vcptcore_qa
    build: b01898c635b8c208
    conditions: platform=3.1110.0-pr-3197-75c5; role=platform:security:access+read+update+create+update:role scoped
    at: 2026-12-08T09:19:20.340Z
    by: session:368e9888
    bodyHash: 36a3a943544e
    who: Dan-BV
    contradicts: true
    contested: platform 3.1110.0-pr-3197-75c5 vs 3.1110.0-pr-3197-8a68; platform 3.1110.0-pr-3197-75c5 vs 3.1110.0-pr-3197-8a68
    note: Not reproduced on the next PR build (vc-platform PR #3197 @75c5ee5, not a release). A non-admin Support L1 user (scoped update:role) calling POST /api/platform/security/users/apikeys for a non-admin user whose roles exceed its own got 403 and no key was created; POST users/{id}/resetpassword and PUT users changing that user's email also answered 403 with a JSON reason. A user is now manageable only by an actor who could grant all of its roles.
---
PR build of vc-platform (PR #3197 @8a687cc, not a release; PR build behaviour, superseded by later commits of the same PR, e.g. f187460, which change this check). A non-admin with platform:security:update/create and scoped update:role ran POST /api/platform/security/users/apikeys for a non-admin user whose role holds update:role, update:administrator and update:accounttype (more than the actor): 200 with the key value; the key authenticated as that user and could add roles and set isAdministrator=true (200). Regenerate and deactivate of that key by the actor: 200; DELETE users/apikeys by the actor: 403 empty body. POST users/{id}/resetpassword for that user: 200, and the user then signed in with the actor-chosen password. For an administrator target: POST users/apikeys 403 with an empty body; resetpassword and lock 403 {errors:["Changing an administrator account requires the platform:security:update:administrator permission."]}.
