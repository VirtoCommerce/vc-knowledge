---
id: KB-CF565BC9
subject: In a login-on-behalf session Query.mfaSettings answers canChangeUserMode true for the target (CustomerChoice store, lockout on); only the storefront widget hides the switch for the operator
plane: experiential
question: Does Query.mfaSettings report canChangeUserMode false in an impersonated (login on behalf) storefront session?
questions:
  - text: Is impersonation reflected in the mfaSettings canChange flags?
  - text: "Who hides the MFA switch from an operator acting on behalf of a customer: the server or the widget?"
  - text: What does GetMfaSettings return while an organization maintainer is logged in on behalf of a member?
status: active
appliesTo:
  - axis: feature
    value: mfa-self-service
  - axis: session
    value: login-on-behalf
  - axis: surface
    value: graphql
anchors:
  - coordinate: Query.mfaSettings
  - coordinate: /account/security
evidence:
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice
    at: 2026-12-03T12:56:33.545Z
    by: session:16a1ae8b
    who: Lenajava1
    note: "distinct: KB-621637B5 is about a Disabled store and an ordinary session; this is the impersonated (login on behalf) session in a CustomerChoice store, where the flags stay true for the operator."
---
2026-12-03, CustomerChoice B2B store: an organization maintainer used Company members > Actions > Login on behalf on a member (lockout enabled, mode Off) and opened /account/security. The page's GetMfaSettings answered storeMode CustomerChoice, isRequired false, requiredBy None, userMode Off, canChangeUserMode true, isLockoutEnabled true, isProviderAvailable true. The widget showed "Off" / "Signing in needs only your password." with "You can't change it while you act on behalf of the customer." and no Turn on button. So the server's canChange flags describe the target's account and do not account for the impersonation; the operator restriction on the read side lives in the storefront (the change mutations are refused server-side per BL-AUTH-024, not re-checked here).
