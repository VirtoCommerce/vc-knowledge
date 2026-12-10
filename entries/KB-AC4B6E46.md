---
id: KB-AC4B6E46
subject: With Stores.EmailVerificationRequired=false, a self-registered storefront user signs in before confirming the email, and its contact is Approved, not Locked
plane: experiential
question: Can a newly self-registered storefront user sign in before confirming the email when the store's email verification is enabled but not required?
questions:
  - text: What contact status does /sign-up give a new personal user when email verification is not required?
  - text: Is unverified-email sign-in blocked when Stores.EmailVerificationEnabled is true but EmailVerificationRequired is false?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /sign-up
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcst_qa
    build: 3b66ce25e7926ad6
    conditions: platform=3.1097.0; theme=2.62.0-alpha.2647; store=B2B-store; setting:Stores.EmailVerificationEnabled=true; setting:Stores.EmailVerificationRequired=false
    at: 2026-11-11T21:55:35.226Z
    by: session:7e403256
    who: kutasinaelena
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: platform=3.1101.0; theme=2.63.0-alpha.2681
    at: 2026-11-25T23:58:47.485Z
    by: session:779b94fc
    bodyHash: 9756e759f882
    who: kutasinaelena
    note: Personal and Company sign-up land on /successful-registration unauthenticated; password sign-in with the new credentials worked immediately and the header showed the user (and org) name.
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: platform=3.1101.0; theme=2.63.0-alpha.2681; store=B2B-store
    at: 2026-11-26T00:20:01.273Z
    by: session:779b94fc
    bodyHash: 9756e759f882
    who: kutasinaelena
    note: "2026-11-26 (REG-2026-11-26-0300-W1): personal sign-up landed on /successful-registration 'check your mailbox'; password sign-in with the new credentials right away returned /connect/token 200 and showed the user in the header."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; setting:Stores.EmailVerificationEnabled=true; setting:Stores.EmailVerificationRequired=false
    at: 2026-12-09T17:59:02.452Z
    by: session:f8a33924
    bodyHash: 9756e759f882
    who: Lenajava1
    note: "2026-12-09 AUTH-002: personal sign-up -> /successful-registration; password sign-in at once -> /connect/token 200, name in header."
  - method: observation
    deployment: vcptcore_stable
    build: 141e86395e4125fc
    conditions: platform=3.1039.24; module:VirtoCommerce.ProfileExperienceApiModule=3.1009.7; store=B2B-store
    at: 2026-12-10T12:56:22.009Z
    by: session:6cb0e3fd
    bodyHash: 9756e759f882
    who: Dan-BV
    note: "2026-12-10: personal sign-up -> /successful-registration 'check your mailbox'; password sign-in at once -> /connect/token 200, header shows name. Store setting not read on this stand."
---
B2B-store with Stores.EmailVerificationEnabled=true and Stores.EmailVerificationRequired=false (read via GET /api/stores/B2B-store). A personal account registered on /sign-up lands on /successful-registration ('Registration completed ... check your mailbox to verify'). The security user reads back emailConfirmed=false, status Approved; its contact status is Approved (not Locked). Without confirming the email, signing in on /sign-in (password form) succeeds: POST /connect/token 200 and the header shows the user's name. So the verification mail is sent but sign-in is not gated on it.
