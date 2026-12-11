---
id: KB-CBC0CBE9
subject: A role permission scope saved over REST without a type is stored as type "PermissionScope"; both admins' scope editors read it as "all" and an unchanged OK/Apply + Save drops it
plane: experiential
question: PUT /api/platform/security/roles platform:security:update:role assignedScope without type — what is it stored as, and how do the admin scope editors treat it?
questions:
  - text: What happens to a permission scope with no type when the role is opened in the admin scope editor and saved?
  - text: Does the admin UI keep an untyped assigned scope on a role permission?
concepts:
  - id: permission
  - id: platform-role
status: active
appliesTo:
  - axis: surface
    value: admin-ui
  - axis: surface
    value: rest
anchors:
  - coordinate: PUT /api/platform/security/roles
  - coordinate: /security/role
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 3e84a7c3cf4a4481
    conditions: module:VirtoCommerce.AdminShell=3.1106.0-pr-28-cc50; module:VirtoCommerce.AdminAngularJs=3.1104.0-pr-14-309f; platform=3.1111.0
    defect: suspected
    at: 2026-12-11T06:52:25.300Z
    by: session:ab601772
    who: Dan-BV
---
PUT /api/platform/security/roles with platform:security:update:role and an assignedScope that has no "type" (scope = a role name, label set) answers 200; the stored scope comes back with type "PermissionScope". Classic role details shows "Assigned scopes: 1", Admin Shell's Scopes column shows the label. The scope editor of both admins (classic Scopes blade, Admin Shell picker) shows it as empty: "All (not limited)" / "All roles", "All account types". Pressing OK (classic) or Apply (Admin Shell) without any change, then Save, writes assignedScopes [] — the limit is removed with no warning. Whether the server enforces a "PermissionScope"-typed scope was not tested.
