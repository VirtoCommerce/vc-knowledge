---
id: KB-3DCCDC7A
subject: With storefront MFA required, Login on behalf asks the operator for a sign-in code only on the signed-out /account/impersonate/{userId} form; a signed-in operator clicking OK in the Company members dialog is impersonated at once with no code
plane: experiential
question: With MFA required, does a storefront operator have to enter an emailed sign-in code before Login on behalf impersonates a member?
questions:
  - text: Does the Company members Login on behalf dialog show an MFA code step?
  - text: What does /account/impersonate/{userId} do when the operator is not signed in and MFA is on?
  - text: Does a wrong MFA code on the impersonation form still impersonate the target?
status: active
appliesTo:
  - axis: feature
    value: mfa
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /company/members
  - coordinate: /account/impersonate/{id}
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcst_qa
    build: 5bd367d41cd309ee
    conditions: platform=3.1090.0-pr-3133-8b4a; module:VirtoCommerce.MFA=3.1000.0-pr-1-e8c7; theme=2.61.0-pr-2570-8619; store=B2B-store; setting:MultiFactorAuthentication.StoreMode=Enabled; role=Organization maintainer
    at: 2026-10-23T19:24:48.749Z
    by: session:7ed484a4
    who: kutasinaelena
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: platform=3.1090.0; theme=2.61.0-alpha.2605; store=B2B-store
    at: 2026-10-28T09:45:54.258Z
    by: session:7e8ea7fb
    bodyHash: baa9a82d4f77
    who: Lenajava1
    note: "REG-2026-10-28-1013 (suite 082): confirm dialog on /company/members has only Cancel/OK (Cancel closes, no token POST); 'Back to <operator>' (account menu and mobile menu) restored the operator and landed on /company/members from /, /account/orders and /de/ pages (7 of 7 reverts). MFA code step not exercised (form flow signed in with password only, no code asked)."
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    at: 2026-10-28T11:06:18.036Z
    by: session:7e8ea7fb
    bodyHash: baa9a82d4f77
    who: Lenajava1
    note: "REG-2026-10-28-1013 suite 031 AUTH-028: same Cancel/OK dialog on /company/members; OK -> /account/impersonate/<id> -> / with 'John Mitchell logged in as Lisa Wang'; account-menu sign out ended the session."
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: platform=3.1101.0; theme=2.63.0-alpha.2681; store=B2B-store; role=Organization maintainer
    at: 2026-11-26T00:20:02.366Z
    by: session:779b94fc
    bodyHash: baa9a82d4f77
    who: kutasinaelena
    note: "2026-11-26 AUTH-028: signed-in org maintainer (password only) -> Actions -> Login on behalf -> dialog 'You are logging in on behalf of <email>. The session will be audited.' with Cancel/OK; OK -> /account/impersonate/{id} -> grant_type=impersonate 200 -> / with '<operator> logged in as <target>'; 'Back to <operator>' landed on /company/members."
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    conditions: platform=3.1108.0-pr-3191-97ad; theme=2.63.0; store=B2B-store; setting:MultiFactorAuthentication.StoreMode=Enabled; setting:MultiFactorAuthentication.Enabled=false; role=custom role with platform:security:loginOnBehalf scoped to B2B-store
    at: 2026-12-03T08:19:44.806Z
    by: session:74428e8d
    bodyHash: baa9a82d4f77
    who: kutasinaelena
    note: "Signed-out /account/impersonate/{id} form: password grant -> 400 two_factor_required, code step shown; wrong code -> grant_type=mfa 400 invalid_code, 'That code didn't work.', no impersonate request. Correct-code leg not re-observed (code unreadable from journal: body redacted)."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store; role=Organization maintainer (org membership only)
    at: 2026-12-09T17:59:18.090Z
    by: session:f8a33924
    bodyHash: baa9a82d4f77
    who: Lenajava1
    contradicts: true
    contested: platform 3.1111.0 vs 3.1101.0; theme 2.64.0-alpha.2728 vs 2.63.0-alpha.2681; role Organization maintainer (org membership only) vs Organization maintainer; platform 3.1111.0 vs 3.1101.0; virtocommerce.profileexperienceapimodule 3.1031.0 vs 3.1028.0; virtocommerce.xapi 3.1035.0 vs 3.1033.0; …
    note: "2026-12-09 vcst_qa platform 3.1111.0, signed-in org maintainer (password only, loginOnBehalf only via org-membership role): the Cancel/OK dialog still appears and Cancel sends no request, but OK -> /connect/token grant_type=impersonate 403 insufficient_access -> /403 'Access denied'; no impersonation banner. The OK-leg of this entry (impersonate 200) did not hold for this operator on this build."
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd (vc-frontend-next); platform=3.1112.0; store=B2B-store; role=Organization maintainer (org membership only)
    at: 2026-12-14T11:21:48.558Z
    by: session:c66a22dd
    bodyHash: baa9a82d4f77
    who: ivan-kalachikov
    contradicts: true
    contested: theme 3.5.0-pr-55-8ba8-8ba81ecd (vc-frontend-next) vs 2.63.0-alpha.2681; platform 3.1112.0 vs 3.1101.0; role Organization maintainer (org membership only) vs Organization maintainer; platform 3.1112.0 vs 3.1101.0; virtocommerce.profileexperienceapimodule 3.1032.0 vs 3.1028.0; …
    note: Signed-in org maintainer (password only; token role __customer, permission claim includes platform:security:loginOnBehalf via org role) on /company/members -> Actions -> Login on behalf -> Cancel/OK dialog -> OK -> /account/impersonate/{id} -> POST /connect/token answered 403, WWW-Authenticate insufficient_access (ID2095) -> storefront shows /403 'Access denied'; operator stays signed in as itself, no impersonation. Target was a member of the operator's own organization.
---
On vcst_qa 2026-10-23 (B2B-store StoreMode=Enabled), an org maintainer signed in with password + emailed code (amr=mfa). On /company/members, Actions -> Login on behalf opened a confirm dialog with only Cancel/OK and no code field. Cancel closed it and sent no request. OK went to /account/impersonate/{targetUserId} ("Security verification"), which immediately POSTed grant_type=impersonate (200) and landed on / with the "<operator> logged in as <target>" banner; the token carried vc_operator_user_id and no amr. "Back to <operator>" restored the operator and went to /company/members. Signed out, opening /account/impersonate/{targetUserId} showed a "Security verification" form (operator email + password, Verify and continue / Cancel). Submitting it answered two_factor_required and showed the same 6-cell code step with a Cancel link. A wrong code showed "That code didn't work." and sent no impersonate request. Cancel went to / still signed out. The right code sent grant_type=mfa (200) then grant_type=impersonate (200) and showed the impersonation banner.
