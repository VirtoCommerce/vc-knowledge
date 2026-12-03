---
id: KB-93AEFE60
subject: On /account/impersonate an already signed-in non-admin operator whose Login on behalf is store-scoped gets "This account is not allowed to log in on behalf of a customer" from the storefront itself — no token call is made
plane: experiential
question: Why does an operator who is already signed in on the storefront (passkey, external provider or password) see "This account is not allowed to log in on behalf of a customer" on /account/impersonate although its scoped Login on behalf grant is valid?
questions:
  - text: Does Sign in with Passkey work on the login-on-behalf Security Verification form?
  - text: Does the storefront accept a store-scoped platform:security:loginOnBehalf permission in me.permissions?
  - text: Why is login on behalf refused only after the operator signs in on the storefront?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/impersonate/{id}
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    conditions: platform=3.1108.0-pr-3191-97ad; module:VirtoCommerce.Store=3.1017.0-pr-201-d1ff; theme=2.63.0; role=loginOnBehalf scoped StoreSelectedScope B2B-store; userType=Manager
    defect: suspected
    at: 2026-12-03T08:03:50.584Z
    by: session:74428e8d
    who: kutasinaelena
---
On vcptcore_qa1 with vc-platform#3191 + vc-module-store#201 and theme 2.63.0, a Manager operator whose role holds platform:security:loginOnBehalf scoped to store B2B-store (StoreSelectedScope) is allowed by the server: POST /connect/token grant_type=impersonate returns 200 for a Customer of B2B-store and 403 for a Customer of another store, from a password grant with or without a refresh. me.permissions carries the permission in its scoped form "platform:security:loginOnBehalf|[{...StoreSelectedScope B2B-store...}]". When the same operator is already signed in on the storefront (signed in with a passkey from the Security Verification form, or with a password beforehand) and opens /account/impersonate/{customerId}, the page shows the alert "This account is not allowed to log in on behalf of a customer." for the in-scope customer too. In source (vc-frontend 2.63.0, pages/account/impersonate.vue:123) the signed-in path is canSkipVerification = isAuthenticated && (operator || checkPermissions(PlatformPermissions.CanImpersonate)); checkPermissions (useUser.ts:127-131) returns true for isAdministrator, otherwise requires an exact match of the plain permission name in me.permissions, which the scoped string does not satisfy. So only the anonymous email+password form path reaches the server for a non-admin scoped operator; an administrator passes the client gate. Identity providers return the operator to this page signed in, so they take the same refused path (read in source, not tried live).
