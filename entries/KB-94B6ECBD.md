---
id: KB-94B6ECBD
subject: On /account/security the two-factor widget shows a switch only in a CustomerChoice store for a user nobody else requires it of; every other state is read-only with its own reason line
plane: experiential
question: What does the two-factor authentication widget on /account/security show in each store mode and for each reason MFA is required?
questions:
  - text: When does a storefront customer see Turn on / Turn off for two-factor authentication on Account Security?
  - text: What text does Account Security show when the administrator set the user's MFA mode to Required?
  - text: What does Account Security show in an AdminManaged store?
  - text: What does a member of an organization that requires MFA see on Account Security?
  - text: What does Account Security show for an impersonated (Login on behalf) session?
  - text: What does Account Security show to a customer whose email is not confirmed?
status: active
appliesTo:
  - axis: feature
    value: mfa-store-modes
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/security
  - coordinate: Query.mfaSettings
  - coordinate: Mutation.requestMfaChangeCode
  - coordinate: Mutation.updateMfaUserMode
evidence:
  - method: observation
    deployment: vcst_qa
    build: ad2ed2b97c10a544
    conditions: platform=3.1094.0; module:VirtoCommerce.MFA=3.1002.0-pr-3-1a0f; theme=2.62.0-pr-2622-caac-caac275a; setting:MultiFactorAuthentication.Enabled=false
    at: 2026-11-04T14:24:24.712Z
    by: session:7f21950d
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: ad2ed2b97c10a544
    conditions: setting:MultiFactorAuthentication.Enabled=false; setting:MultiFactorAuthentication.StoreMode=CustomerChoice
    at: 2026-11-04T17:50:33.117Z
    by: session:7f21950d
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Re-observed 2026-11-04 in a CustomerChoice window on the B2B store with disposable accounts: user Off -> Turn on with code -> On/Turn off -> Turn off with code -> Off; admin Required -> administrator text, locked hint, no button, lifts on admin Off after reload; organization Enabled by a maintainer in Company > Info -> member sees \"Your company requires it\" with no switch and no company widget; login on behalf -> operator hint, no button, page sends only GetMfaSettings (no change mutation); unconfirmed email -> Turn on disabled with the confirm-email text; unconfirmed + admin Enabled -> empty destination in the status line and Turn off answers \"We can't send a sign-in code to this account. Please contact your administrator.\" with no code sent and the mode still Enabled."
  - method: observation
    deployment: vcst_qa
    build: ad2ed2b97c10a544
    conditions: module:VirtoCommerce.MFA=3.1002.0-pr-3; theme=2.62.0-pr-2622; setting:MultiFactorAuthentication.StoreMode=AdminManaged; setting:MultiFactorAuthentication.Enabled=false
    at: 2026-11-04T17:54:50.208Z
    by: session:7f21950d
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "AdminManaged re-observed 2026-11-04: user mode Off -> \"Off\" / \"Signing in needs only your password.\" + \"The store administrator manages two-factor authentication.\", no button; after the admin set the user Required (PUT /api/mfa/modes/users/{id}) and reload -> \"On\" / \"The administrator turned it on for your account: we send a code to <masked> every time you sign in.\" + the same store-administrator hint, no button (no separate \"Set by the administrator\" line in this store mode)."
  - method: observation
    deployment: vcst_qa
    build: ad2ed2b97c10a544
    conditions: platform=3.1094.0; module:VirtoCommerce.MFA=3.1002.0-pr-3-1a0f; theme=2.62.0-pr-2622-caac; setting:MultiFactorAuthentication.Enabled=false; setting:MultiFactorAuthentication.StoreMode=CustomerChoice
    at: 2026-11-04T18:41:01.016Z
    by: session:7f21950d
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Re-observed 2026-11-04 18:34-18:38Z, B2B store window, disposable run i13i42ml. Unconfirmed-email customer, mode Off: \"Off\" / \"Signing in needs only your password.\", Turn on disabled, \"Confirm your email to turn on two-factor authentication.\". Admin PUT /api/mfa/modes/users/{id} Enabled, reload in the same session: mfaSettings isProviderAvailable false, destination null; widget \"On\" / \"You turned it on: we send a code to  every time you sign in.\" (empty destination) and an enabled Turn off; 3 clicks each sent requestMfaChangeCode -> mfa_provider_not_available, alert \"We can't send a sign-in code to this account. Please contact your administrator.\", button stays enabled. Confirmed-email control with the same admin-set Enabled: masked destination shown, same \"You turned it on\" text."
  - method: observation
    deployment: vcst_qa
    build: ad2ed2b97c10a544
    conditions: platform=3.1094.0; module:VirtoCommerce.MFA=3.1002.0-pr-3-1a0f; theme=2.62.0-pr-2622-caac-caac275a; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; setting:MultiFactorAuthentication.Enabled=false
    at: 2026-11-04T20:04:14.728Z
    by: session:7f21950d
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Documentation capture 2026-11-04, confirmed-email customer: Off with Turn on -> inline code step -> On / \"You turned it on: we send a code to <masked> every time you sign in.\" with Turn off; the next password sign-in shows \"Enter the sign-in code\"."
  - method: observation
    deployment: local
    build: 34214ec43feee00d
    conditions: platform=3.1097.0; module:VirtoCommerce.MFA=3.1003.0-pr-6-2da2; theme=2.62.0-pr-2648-f69c-f69c2e9c; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; setting:MultiFactorAuthentication.Enabled=false
    at: 2026-11-12T12:13:37.079Z
    by: session:af366868
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Regression REG-2026-11-12-1252 MFASF-015/023: CustomerChoice, user Off -> Turn on with emailed code -> On / \"You turned it on\" + Turn off; next password sign-in asked \"Enter the sign-in code\"; Turn off with code -> Off; last sign-in one step. Admin Required user -> \"The administrator turned it on for your account\" + \"Set by the administrator: you can't turn it off.\", no button."
  - method: observation
    deployment: vcst_qa
    build: b0d1ac6487d06555
    conditions: theme=vc-frontend-next-3.3.0-pr-23-7be3; browser=firefox
    at: 2026-11-16T12:47:38.183Z
    by: session:4cdfee7c
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "2026-11-16, vc-frontend-next PR build 3.3.0-pr-23-7be3, personal buyer with mode Off in the B2B store (StoreMode presumably CustomerChoice, not read): Security page shows \"Two-factor authentication\" with \"Off\" / \"Signing in needs only your password.\" and a \"Turn on\" button. Only the CustomerChoice/Off row was observed."
  - method: observation
    deployment: vcst_qa
    build: fcea7ce160c179b6
    conditions: theme=vc-frontend-next-3.3.0-pr-23-7be3; module:VirtoCommerce.MFA=3.1002.0; setting:MultiFactorAuthentication.Enabled=false; store=B2B-store
    at: 2026-11-16T12:56:58.291Z
    by: session:4cdfee7c
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Re-observed 2026-11-16 on the Next theme build: CustomerChoice user Off -> Off/\"Signing in needs only your password.\"/Turn on; admin user Required -> \"The administrator turned it on...\" + \"Set by the administrator: you can't turn it off.\", no button; AdminManaged -> status + \"The store administrator manages two-factor authentication.\", no button; on behalf -> \"You can't change it while you act on behalf of the customer.\", no button, page sent only GetMfaSettings; org Required (PUT /api/mfa/modes/organizations/{id}) -> \"Your company requires it...\" + \"Your company turned it on for all its members, so you can't change it here.\", no button."
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; store=B2B-store
    at: 2026-12-03T12:54:49.141Z
    by: session:16a1ae8b
    bodyHash: d2a244ca6840
    who: Lenajava1
    contradicts: true
    contested: theme 2.64.0-pr-2692-0ff0-0ff0bd28 vs vc-frontend-next-3.3.0-pr-23-7be3; theme 2.64.0-pr-2692-0ff0-0ff0bd28 vs 2.62.0; virtocommerce.customer 3.1034.0 vs 3.1033.0; virtocommerce.fileexperienceapi 3.1010.0 vs 3.1008.0; virtocommerce.marketingexperienceapi 3.1006.0 vs 3.1004.0; …
    note: "Only the unconfirmed-email clause no longer holds (2026-12-03, MFA 3.1008.0-pr-13 + theme 2.64.0-pr-2692): an unconfirmed-email customer, mode Off, sees \"Off\" / \"Signing in needs only your password.\" with an ENABLED \"Turn on\" and no \"Confirm your email...\" text; Turn on opens the code step, the emailed code turns MFA on (\"On\" / \"You turned it on: we send a code to <masked> every time you sign in.\" + Turn off, toast \"Two-factor authentication is on.\") and the account is emailConfirmed=true afterwards. The theme no longer ships the confirm-email text at all (key removed in PR 2692; the provider alert now reads \"We can't send a code to this account. Contact your administrator.\"). The CustomerChoice confirmed-customer Off row (Off / Signing in needs only your password. / Turn on) was re-observed as stated."
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; browser=firefox
    at: 2026-12-03T12:56:18.178Z
    by: session:16a1ae8b
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Re-observed 2026-12-03 (live answers, no rewriting) on theme 2.64.0-pr-2692: CustomerChoice user Off -> Off / \"Signing in needs only your password.\" + Turn on; admin Required -> \"The administrator turned it on for your account...\" + \"Set by the administrator: you can't turn it off.\", no button; organization Enabled -> \"Your company requires it...\" + \"Your company turned it on for all its members, so you can't change it here.\", no button; login on behalf -> \"You can't change it while you act on behalf of the customer.\", no button; Company > Info maintainer, company Off -> Turn on."
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice
    at: 2026-12-03T12:57:50.375Z
    by: session:16a1ae8b
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Re-observed 2026-12-03 on theme 2.64.0-pr-2692-0ff0-0ff0bd28 + MFA 3.1008.0-pr-13-2fa0, CustomerChoice B2B store (live answers, no simulation): user Off -> Off / \"Signing in needs only your password.\" + Turn on; admin Required -> administrator text + \"Set by the administrator: you can't turn it off.\", no button; organization Required -> \"Your company requires it...\" + \"Your company turned it on for all its members, so you can't change it here.\", no button; login on behalf -> \"You can't change it while you act on behalf of the customer.\", no button. Company widget for the maintainer with org Required: \"Required for all company members by the administrator.\" + the locked hint, no button."
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=AdminManaged; store=B2B-store
    at: 2026-12-03T14:16:21.582Z
    by: session:16a1ae8b
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "AdminManaged clause re-observed 2026-12-03 (REG-2026-12-03-1513 MFASF-016): user Off -> \"Off\" / \"Signing in needs only your password.\" + \"The store administrator manages two-factor authentication.\", no button; admin PUT user Required, reload -> \"On\" / \"The administrator turned it on for your account: we send a code to <masked> every time you sign in.\" + the same store-administrator hint, no button, no \"Set by the administrator\" line. No lockout_disabled or provider_not_available text shown."
  - method: observation
    deployment: vcst_qa
    build: 15700ade2a07e493
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice
    at: 2026-12-03T15:49:50.657Z
    by: session:16a1ae8b
    bodyHash: d2a244ca6840
    who: Lenajava1
    note: "Re-observed 2026-12-03 in the CustomerChoice window, live answers: user Off -> Off / Signing in needs only your password. + Turn on; admin Enabled set after sign-in -> On / You turned it on: we send a code to <masked> every time you sign in. + Turn off; admin Required -> administrator text + Set by the administrator: you can't turn it off., no button; organization Required (member) -> Your company requires it: ... + Your company turned it on for all its members, so you can't change it here., no button; maintainer company widget, company Off -> Turn on."
---
Live, 2026-11-04, theme 2.62.0-pr-2622 + MFA 3.1002.0-pr-3, the storefront store switched through StoreMode values. CustomerChoice, user Off: status "Off" / "Signing in needs only your password." and a "Turn on" button; Turn on opens an inline code step ("To turn on two-factor authentication, enter the code we sent to <masked>", Code field auto-submits at 6 digits, Confirm, "Resend code in N s", Cancel); a wrong code shows the alert "That code didn't work."; Resend after the countdown shows "New code sent."; once confirmed the status reads "On" / "You turned it on: we send a code to <masked> every time you sign in." with a "Turn off" button (same code step to turn off). User Required by the admin: "On" / "The administrator turned it on for your account: …" plus "Set by the administrator: you can't turn it off." and no button. Organization requires it (member, own mode Off): "On" / "Your company requires it: …" plus "Your company turned it on for all its members, so you can't change it here." and no button. Login on behalf: status shown plus "You can't change it while you act on behalf of the customer." and no button. Unconfirmed email: "Turn on" is disabled with "Confirm your email to turn on two-factor authentication."; if the admin sets such a user to Enabled, the widget reads "On" with an empty destination ("we send a code to  every time…") and an enabled "Turn off" that answers "We can't send a sign-in code to this account. Please contact your administrator." (requestMfaChangeCode mfa_provider_not_available), and the password sign-in shows the same message (account cannot sign in). AdminManaged: status plus "The store administrator manages two-factor authentication." and no button (Off user and Required user alike). Store Enabled: "On" / "The store requires it: we send a code to <masked> every time you sign in." and no button.
