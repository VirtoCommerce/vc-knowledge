---
id: KB-782DA0DF
subject: With Stores.EmailVerificationRequired=true and EmailVerificationEnabled=true, an unverified user's password sign-in is denied with user_is_locked_out, so the storefront shows the generic 'You have been blocked' page instead of its email_verification_is_required message
plane: experiential
question: What happens when a self-registered user who has not confirmed the email signs in with a password on a store with email verification enabled and required?
questions:
  - text: Which error does POST /connect/token return for an unverified-email user when the store requires email verification?
  - text: Does the storefront show 'Email verification required' to an unverified user on a store with EmailVerificationRequired=true?
  - text: Does EmailVerificationRequired=true alone (EmailVerificationEnabled=false) block sign-in of an unverified user?
status: active
appliesTo:
  - axis: principal
    value: customer
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: POST /connect/token
  - coordinate: /sign-in
  - coordinate: /sign-up
evidence:
  - method: observation
    deployment: vcst_qa
    build: 6756566032af503e
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store; setting:Stores.EmailVerificationRequired=true; setting:Stores.EmailVerificationEnabled=true
    defect: suspected
    at: 2026-12-10T17:30:02.787Z
    by: session:ef1e96e3
    note: "distinct: KB-AC4B6E46 covers Required=false (unverified user signs in); this entry covers Required=true, where sign-in is denied and the wrong error code/message is shown."
---
On B2B-store with Stores.EmailVerificationRequired=true and Stores.EmailVerificationEnabled=true (set via GET/PUT /api/stores, restored to false afterwards), a personal account registered on /sign-up and never confirmed tried to sign in on /sign-in with its password. POST /connect/token returned HTTP 400 with error user_is_locked_out. The storefront rendered only the generic blocked text ('You have been blocked. You can not reach any information or create the order...'), with no 'Email verification required' message and no resend-verification option — although vc-frontend's locale has a dedicated sign_in_form.errors.email_verification_is_required string, which this path never reaches because the backend sends user_is_locked_out. The new contact's status reads back as Locked (/api/members). With Required=true but Enabled=false, the same unverified user signed in (token 200): Required alone does not gate sign-in.
