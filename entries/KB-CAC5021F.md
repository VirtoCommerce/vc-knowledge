---
id: KB-CAC5021F
subject: "Admin Shell user editor: after a refused save the roles field stays empty until Reset"
plane: experiential
question: In Admin Shell, what does the user's roles field show after PUT /api/platform/security/users is refused?
status: active
appliesTo:
  - axis: component
    value: admin-shell-security
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: PUT /api/platform/security/users
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 004ec34d8e8a71eb
    conditions: platform=3.1110.0-pr-3197-8a68; module:VirtoCommerce.AdminShell=3.1105.0-pr-27-0584
    at: 2026-12-07T13:33:59.821Z
    by: session:368e9888
    who: Dan-BV
    note: "distinct: An Admin Shell UI state after a refused save, not a REST authorization rule (KB-BCE409F8)."
---
Admin Shell from a PR build (vc-module-admin-shell PR #27, AdminShell 3.1105.0-pr-27-0584; platform PR #3197 build; not a release). When a user save (PUT /api/platform/security/users) is refused with 403, the user editor's roles field is left empty, not restored to the saved roles; it shows them again only after Reset. The permission id column (role list, permission picker) truncates long ids with no title (same mechanism as KB-27087D46).
