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
  - method: observation
    deployment: vcptcore_qa
    build: b01898c635b8c208
    conditions: platform=3.1110.0-pr-3197-75c5; module:VirtoCommerce.AdminShell=3.1105.0-pr-27-c5cb
    at: 2026-12-08T09:19:20.823Z
    by: session:368e9888
    bodyHash: c3424df31b01
    who: Dan-BV
    contradicts: true
    contested: platform 3.1110.0-pr-3197-75c5 vs 3.1110.0-pr-3197-8a68; module:VirtoCommerce.AdminShell 3.1105.0-pr-27-c5cb vs 3.1105.0-pr-27-0584; platform 3.1110.0-pr-3197-75c5 vs 3.1110.0-pr-3197-8a68
    note: "Not reproduced on the next PR build (vc-module-admin-shell PR #27 @c5cb63b, platform PR #3197 @75c5ee5; not releases). After PUT /api/platform/security/users is refused with 403, the Admin Shell user editor shows the reason and re-reads the user: the roles field shows the saved roles again (and the form turns read-only when the user may no longer be managed). After a 400 validation error the edits stay, and Reset restores the form but does not clear the error banner. Permission ids in the picker are now shown in full, except \"NativePaymentMethods:…\", which is still clipped."
---
Admin Shell from a PR build (vc-module-admin-shell PR #27, AdminShell 3.1105.0-pr-27-0584; platform PR #3197 build; not a release). When a user save (PUT /api/platform/security/users) is refused with 403, the user editor's roles field is left empty, not restored to the saved roles; it shows them again only after Reset. The permission id column (role list, permission picker) truncates long ids with no title (same mechanism as KB-27087D46).
