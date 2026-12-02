---
id: KB-99B3ABA4
subject: When the password grant refuses a user for the storefront's store, POST /connect/token answers 400 invalid_grant with code user_cannot_login_in_store and the Sign In page shows "Access denied. You cannot sign in to the current store"
plane: experiential
question: What does POST /connect/token return, and what does the storefront Sign In page show, when a customer user is not allowed to sign in to the store the storefront serves?
questions:
  - text: What does user_cannot_login_in_store mean on the storefront sign-in?
  - text: Why does storefront sign-in show Access denied. You cannot sign in to the current store?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: POST /connect/token
  - coordinate: /sign-in
evidence:
  - method: observation
    deployment: vcst_qa
    build: 9dbcab04cad418db
    conditions: theme=2.64.0-pr-2678-d528-d528257d; storeId=store-acme
    at: 2026-12-02T11:43:44.380Z
    by: session:482bb049
    who: Lenajava1
---
On vcst_qa (theme 2.64.0-pr-2678-d528-d528257d), the storefront's GraphQL calls carried storeId store-acme. Signing in on /sign-in?returnUrl=/company/info with a B2B organization user (correct password, fixture account documented for the B2B store) sent POST /connect/token grant_type=password, which answered 400 with error=invalid_grant, code=user_cannot_login_in_store, errorDescription "Access denied. You cannot sign in to the current store", accessToken null, lockoutSecondsRemaining null. The page stayed on Sign In and rendered that description in an alert above the form. Repeated twice with the same result. The user's own store binding was not inspected in Admin, so the claim is the response mapping, not the cause.
