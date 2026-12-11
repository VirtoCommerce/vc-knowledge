---
id: KB-B54DE5FD
subject: "Admin Shell user blade narrows to the scope of platform:security:update:role: only allowed roles offered, account type read-only, no Administrator switch, and an out-of-scope user opens read-only with a reason banner"
plane: experiential
question: What does Admin Shell show a user with scoped platform:security:update:role on the user details blade?
questions:
  - text: Which roles can a scoped role manager pick in the Admin Shell user card?
  - text: Why is a user card read-only in Admin Shell for a support user?
  - text: Can a non-admin see the Administrator switch on another user in Admin Shell?
  - text: What does classic admin show a scoped role manager in Select roles to assign?
status: active
appliesTo:
  - axis: area
    value: platform-security
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: /apps/admin-shell#/security/user
  - coordinate: /apps/admin-shell#/security/role
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 86d0f9e19e017ca1
    conditions: platform=3.1110.0-pr-3197-b591; module:VirtoCommerce.AdminShell=3.1105.0-pr-27-deb2; module:VirtoCommerce.AdminAngularJs=3.1103.0-pr-12-0b4b; role=update:role scoped RoleScope x2 + AccountTypeScope:Customer
    at: 2026-12-08T15:49:55.503Z
    by: session:368e9888
    who: Dan-BV
  - method: observation
    deployment: vcptcore_qa
    build: 3e84a7c3cf4a4481
    conditions: module:VirtoCommerce.AdminShell=3.1106.0-pr-28-cc50; module:VirtoCommerce.AdminAngularJs=3.1104.0-pr-14-309f; platform=3.1111.0
    at: 2026-12-11T07:05:41.378Z
    by: session:ab601772
    bodyHash: ecac14b0067d
    who: Dan-BV
    contradicts: true
    contested: module:VirtoCommerce.AdminShell 3.1106.0-pr-28-cc50 vs 3.1105.0-pr-27-deb2; module:VirtoCommerce.AdminAngularJs 3.1104.0-pr-14-309f vs 3.1103.0-pr-12-0b4b; platform 3.1111.0 vs 3.1110.0-pr-3197-b591
    note: "With Admin Shell 3.1106.0-pr-28-cc50 (and classic AdminAngularJs 3.1104.0-pr-14-309f) the Administrator switch is NOT hidden from a user without platform:security:update:administrator: as t7205-support2 (unscoped update:role, no update:administrator) opening an administrator and a non-administrator account, the switch is shown disabled with its real state and a label tooltip \"Only a user with platform:security:update:administrator can change this.\" (classic: a \"?\" description). Click/keyboard do not toggle it; PUT /api/platform/security/users flipping isAdministrator returns 403. The rest of the entry (scoped roles offered, read-only banner for an out-of-scope user) still held. This is an intentional change (VCST-7272), not a regression."
---
PR build (platform 3.1110.0-pr-3197-b591, AdminShell 3.1105.0-pr-27-deb2, AdminAngularJs 3.1103.0-pr-12-0b4b), 2026-12-08. A non-admin whose role grants platform:security:access/read/create/update plus platform:security:update:role scoped by RoleScope (two roles) and AccountTypeScope (Customer) opened users in Admin Shell (#/security/user/<id>). For a Customer user holding only in-scope roles: the Roles dropdown offered only the two in-scope roles, Account type was read-only, no Administrator switch was shown, and Save showed a Saved toast and persisted. For a user holding a role outside the scope, or of an account type outside the scope, the whole blade was read-only with the banner "You cannot change this account: The platform:security:update:role permission does not allow managing a user with the role '<role>' and account type <type>." A role opened by this user (#/security/role/<name>) was read-only (Name, Description, Save disabled). Classic admin (#!/workspace/security) matched: Select roles to assign listed only in-scope roles, Account type disabled, no Is administrator checkbox. An administrator saw the Administrator switch and an editable Account type.
