---
id: KB-0F46FB6C
subject: When Query.mfaSettings answers isLockoutEnabled false (canChange* false), the /account/security widget replaces the switch with "Two-factor authentication isn't available for your account, so you can't change it here. Contact your administrator." but still promises a sign-in code when the mode is On, Required or set by the company
plane: experiential
question: What does the storefront two-factor widget show for an account whose mfaSettings has isLockoutEnabled false, and does the status line still say a code is sent?
concepts:
  - id: sign-in
status: active
appliesTo:
  - axis: feature
    value: mfa-store-modes
  - axis: store-mode
    value: customer-choice
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: Query.mfaSettings
  - coordinate: /account/security
  - coordinate: /company/info
evidence:
  - method: observation
    deployment: vcst_qa
    build: 15700ade2a07e493
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; simulated=GetMfaSettings response rewritten in the browser
    defect: suspected
    at: 2026-12-03T15:50:23.647Z
    by: session:16a1ae8b
    who: Lenajava1
    note: "distinct: KB-94B6ECBD records the live widget per store mode and requirement; this entry is the widget's rendering for a rewritten isLockoutEnabled false answer (new field, VCST-6985) and the false sign-in-code promise it keeps, which no existing entry covers."
  - method: observation
    deployment: vcst_qa
    build: 15700ade2a07e493
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; store=B2B-store; simulated=GetMfaSettings response rewritten in the browser
    at: 2026-12-03T16:00:18.659Z
    by: session:16a1ae8b
    bodyHash: 90f81b561bbd
    who: Lenajava1
    note: "Reproduced in regression REG-2026-12-03-1651 suite 111 on fresh fixtures: Enabled, admin Required and organization Required all keep the 'we send a code ... every time you sign in' status line under isLockoutEnabled false; Off and company widget show the lockout sentence with no switch; null keeps Turn on."
---
vcst 2026-12-03, CustomerChoice B2B store, theme 2.64.0-pr-2692, MFA 3.1008.0-pr-13. The stand cannot hold a lockout-disabled account, so the GetMfaSettings response of a live lockout-enabled account was rewritten in the browser (page.route on POST /graphql, route.fetch, Object.assign of isLockoutEnabled false, canChangeUserMode false, canChangeOrganizationMode false, route.fulfill with the same response); every other field stayed live. Own mode Off: switch gone, status "Off" / "Signing in needs only your password." plus the lockout sentence. Own mode Enabled by the administrator after sign-in: status "On" / "You turned it on: we send a code to <masked> every time you sign in." plus the lockout sentence and no Turn off (the status line still promises a code to an account the module refuses at the password step, README lockout_disabled). Admin Required or organization Required: the rewritten widget is identical to the live one ("The administrator turned it on for your account: we send a code ..." + "Set by the administrator: you can't turn it off." / "Your company requires it: we send a code ..." + "Your company turned it on for all its members, so you can't change it here."), no lockout sentence, so the locked hint outranks the lockout hint. isLockoutEnabled null with canChange* live: the Turn on button is shown and no lockout sentence (only false hides the switch). Company > Info for a maintainer with the rewrite: the widget "Two-factor authentication for the company" keeps "Not required: each member decides for themselves." and shows the same lockout sentence with no Turn on. This proves the widget's rendering for that answer only, not what the server does.
