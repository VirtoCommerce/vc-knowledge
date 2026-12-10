---
id: KB-EAAA5702
subject: POST /api/otp/request refuses a Manager user that has no contact (memberId) with user_cannot_login_in_store, whatever its StoreId; a Manager with a contact gets the code
plane: experiential
question: Can a back-office Manager with no contact request a one-time sign-in code on the storefront?
questions:
  - text: Why does the storefront OTP form say Access denied. You cannot sign in to the current store for a Manager
  - text: Does OTP sign-in need the user to have a contact
  - text: OTP request user_cannot_login_in_store for a user without a member
concepts:
  - id: otp
  - id: sign-in
status: active
appliesTo:
  - axis: surface
    value: rest
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: POST /api/otp/request
  - coordinate: /sign-in
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 8eeb0bdf435cc63e
    conditions: platform=3.1109.0; theme=2.64.0-pr-2741-7d21-7d2118f1; store=B2B-store; userType=Manager
    at: 2026-12-09T16:37:00.607Z
    by: session:246b3c5a
---
On vcptcore_qa1, POST /api/otp/request {storeId: B2B-store, email} was sent for four Manager users. No contact + StoreId empty: 200 {succeeded:false, error.code user_cannot_login_in_store, "Access denied. You cannot sign in to the current store"}. No contact + StoreId B2B-store (fresh AGENT-TEST user, and a Google-created user after its StoreId was set to B2B-store): the same refusal. Contact + StoreId B2B-store: 200 {succeeded:true} with a masked email. The storefront /sign-in Continue shows the same alert. The password grant (grant_type=password, storeId B2B-store) for a contactless Manager answered 200 on the same stand the same day, so the two sign-in paths treat a contactless Manager differently. Setting the user's StoreId alone does not unlock OTP.
