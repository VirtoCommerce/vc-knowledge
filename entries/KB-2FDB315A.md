---
id: KB-2FDB315A
subject: A user with only platform:security:roles:create/update can add platform:security:update and update:administrator to its own role via PUT roles, then make itself administrator
plane: experiential
question: Does PUT /api/platform/security/roles check which permissions a role editor adds to a role?
questions:
  - text: Can a role editor escalate to administrator by editing its own role's permissions?
  - text: Can platform:security:roles:update grant update:administrator to any role?
status: active
appliesTo:
  - axis: surface
    value: rest
anchors:
  - coordinate: PUT /api/platform/security/roles
  - coordinate: PUT /api/platform/security/users
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: b01898c635b8c208
    conditions: platform=3.1110.0-pr-3197-75c5
    defect: VCST-7205
    at: 2026-12-08T08:08:19.820Z
    by: session:368e9888
    who: Dan-BV
    note: "distinct: The escalation path is editing a role's permissions through PUT roles with roles:update only, not setting isAdministrator with security:update (KB-BCE409F8) and not role scopes on create (KB-F581A916)."
---
PR build of vc-platform (PR #3197 @75c5ee5, not a release). A test user whose only role holds platform:security:roles:create + roles:update (plus access/read) sent PUT /api/platform/security/roles with its own role extended by platform:security:update and platform:security:update:administrator: 200. With a new token it then sent PUT /api/platform/security/users on itself with isAdministrator=true: 200, and GET currentuser returned isAdministrator=true. The same user also added update:administrator to another user's role: 200. UpdateRole checks only roles:update / roles:create; the 'at least as wide' rule applies to assigning roles, not to the permissions a role is given. Reverted on the stand.
