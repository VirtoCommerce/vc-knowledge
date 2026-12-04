---
id: KB-6B9DD4FF
subject: With MultiFactorAuthentication.EnableForNewUsers on in a CustomerChoice store, storefront company sign-up and a Backoffice Invite customers (no organization) both create the user with that StoreId and MFA mode Enabled; the invited account is created (mode Enabled) at invite time, before acceptance
plane: experiential
question: Which user-creation paths get MFA mode Enabled from MultiFactorAuthentication.EnableForNewUsers, and when is an invited user's mode set (GET /api/mfa/modes/users/{id})?
questions:
  - text: Does accepting a customer invitation create the user with a StoreId so EnableForNewUsers applies?
  - text: Is a user who signs up a company on the storefront challenged for an MFA code at the first password sign-in?
  - text: Does the MFA code sign-in work for a user whose email is not confirmed, and does it confirm the email?
status: active
appliesTo:
  - axis: surface
    value: rest
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: GET /api/mfa/modes/users/{id}
  - coordinate: /sign-up
  - coordinate: /confirm-invitation
  - coordinate: POST /api/members/customers/invite
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    conditions: module:VirtoCommerce.MFA=3.1008.0-pr-16-631a; store=B2B-store; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; setting:MultiFactorAuthentication.EnableForNewUsers=true; setting:Stores.EmailVerificationEnabled=true; setting:Stores.EmailVerificationRequired=false; theme=2.64.0-pr-2482-3745
    at: 2026-12-04T08:41:57.558Z
    by: session:791e67d1
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    at: 2026-12-04T08:56:32.354Z
    by: session:791e67d1
    bodyHash: 37453e7bc158
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    conditions: module:VirtoCommerce.MFA=3.1008.0-pr-16-631a; module:VirtoCommerce.Customer=3.1035.0; store=Clothing; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; setting:MultiFactorAuthentication.EnableForNewUsers=true
    at: 2026-12-04T10:30:01.315Z
    by: session:791e67d1
    bodyHash: 37453e7bc158
    who: kutasinaelena
    note: REST POST /api/members/customers/invite {storeId:Clothing, emails:[1], roleIds:[]} no organization -> 200 succeeded:true; the Customer user existed at once (storeId Clothing, emailConfirmed false), GET /api/mfa/modes/users/{id} = Enabled, unchanged 40 s later; invite not accepted.
---
vcptcore 2026-12-04, MFA 3.1008.0-pr-16, global MFA off, B2B-store StoreMode=CustomerChoice + EnableForNewUsers=true, Stores.EmailVerificationEnabled=true / Required=false. (1) Storefront /sign-up as Company account: user storeId=B2B-store, emailConfirmed=false, GET /api/mfa/modes/users/{id} -> Enabled. First password sign-in showed 'Enter the sign-in code' (MfaSignInEmailNotification in the journal); entering it signed in despite the unconfirmed email, and afterwards the user read emailConfirmed=true. (2) Backoffice Contacts > Invite customers, store B2B-store, no organization: the platform user exists immediately (storeId=B2B-store, status null, emailConfirmed=false) with mode Enabled, before the invitee accepts; after /confirm-invitation registration (emailConfirmed=true) the first password sign-in asked for a code and the code signed in. (3) After Account > Security Turn off (emailed code, mode Off), a storefront profile update and sign-out/sign-in left the mode Off and no code was asked.
