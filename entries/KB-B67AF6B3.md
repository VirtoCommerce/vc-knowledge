---
id: KB-B67AF6B3
subject: Under a login-on-behalf token, requestMfaChangeCode and updateMfaUserMode answer GraphQL Forbidden "Access denied." inside HTTP 200, while mfaSettings still answers canChangeUserMode true
plane: experiential
question: What do Mutation.requestMfaChangeCode and Mutation.updateMfaUserMode answer when sent with an impersonation (login on behalf) token?
questions:
  - text: Can an operator acting on behalf of a customer change the customer's MFA mode through xAPI?
  - text: Which error does the MFA change mutation give under impersonation?
  - text: Does mfaSettings report canChangeUserMode false for an operator's on-behalf session?
status: active
appliesTo:
  - axis: feature
    value: mfa-store-modes
  - axis: surface
    value: graphql
anchors:
  - coordinate: Mutation.requestMfaChangeCode
  - coordinate: Mutation.updateMfaUserMode
  - coordinate: /account/security
evidence:
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; role=Organization maintainer
    at: 2026-12-03T12:58:20.104Z
    by: session:16a1ae8b
    who: Lenajava1
---
2026-12-03, CustomerChoice B2B store. An organization maintainer used Company members > Actions > Login on behalf on an org employee (mode Off, lockout on). With the resulting session token (sub = target, vc_operator_user_id = operator) sent to the storefront's /graphql: Query.mfaSettings answers 200 with canChangeUserMode true, isLockoutEnabled true; Mutation.requestMfaChangeCode {storeId} and Mutation.updateMfaUserMode {storeId, enabled, twoFactorToken, code} both answer HTTP 200 with errors[{message "Access denied.", extensions.code "Forbidden"}] and data null — refused before any MFA errorCode or email. The settings do not reflect the refusal; /account/security hides the switch itself and shows "You can't change it while you act on behalf of the customer.". The same token sent straight to the platform host's /graphql answered Unauthorized (its iss is the storefront host).
