---
id: KB-4E1FD1E8
subject: The impersonate OAuth grant gates on the operator's loginOnBehalf permission but applies NO guard on the target user (existence only) and mints the token from the target's identity, so impersonating an Administrator yields a token carrying the target's Administrator role
plane: experiential
question: Can a non-admin operator with loginOnBehalf impersonate an Administrator via the impersonate grant on /connect/token, and does the token carry admin rights?
questions:
  - text: Can a non-admin user with login-on-behalf rights log in as the administrator?
  - text: /connect/token grant_type=impersonate target Administrator guard AuthorizationController.Exchange
  - text: Does the impersonation token carry the target's Administrator role?
  - text: Is the Login on behalf button enabled on the Administrator user record for an Organization maintainer?
  - text: What does the impersonate grant check on the target user besides existence?
concepts:
  - id: impersonation
  - id: permission
  - id: access-token
status: active
appliesTo:
  - axis: grant
    value: impersonate
  - axis: target
    value: administrator
  - axis: surface
    value: admin-ui
  - axis: surface
    value: rest
anchors:
  - coordinate: /connect/token
  - coordinate: /account/impersonate/{userId}
  - coordinate: AuthorizationController.Exchange
evidence:
  - method: observation
    deployment: vcst_qa
    at: 2026-10-03T04:41:34.244Z
    by: session:51fcfb97
    who: kutasinaelena
    note: "how: source-analysis (vc-platform master) + regression-run UI observation; live admin-API check pending"
    build: 59983c56933fe571
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: platform=3.1090.0; surface=admin-ui
    at: 2026-10-28T09:39:35.498Z
    by: session:7e8ea7fb
    bodyHash: 3ae5a715e779
    who: Lenajava1
    note: "REG-2026-10-28-1013 / IMP-022: Admin SPA Security > Users > demo_admin (Account type Administrator) blade toolbar shows an enabled 'Login on behalf' button (UI only; token not minted this run)."
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: platform=3.1090.0; module:VirtoCommerce.Customer=3.1031.0; module:VirtoCommerce.Xapi=3.1028.0; theme=2.61.0-alpha.2605; store=B2B-store; role=Organization maintainer
    at: 2026-10-28T20:42:56.723Z
    by: session:ccf68ec7
    bodyHash: 3ae5a715e779
    defect: suspected
    who: Lenajava1
    note: "Live, storefront flow: non-admin Organization maintainer with loginOnBehalf opened /account/impersonate/{id} of an Administrator-type user (isAdministrator=true, role Store administrator); POST /connect/token grant_type=impersonate answered 200 and the new session's GetPageContext user returned isAdministrator: true with operator = the org maintainer. Reverted with 'Back to'. Closes the 'live check pending' gap: the session does carry administrator status."
  - method: source
    deployment: vc-platform@dev
    at: 2026-10-28T21:23:43.265Z
    by: session:ccf68ec7
    bodyHash: 3ae5a715e779
    defect: none
    who: Lenajava1
    note: "Behaviour is documented as intended: vc-platform docs/user-guide/login-on-behalf.md (PR #3117, VCST-5898) says an operator holding loginOnBehalf can sign in as any user, including an administrator; the activity is recorded for audit, not restricted. vc-docs security/login-on-behalf.md agrees. No AC restricts target account type; BL-AUTH-005/006 do not say admins are non-impersonable. VCST-6608 is being closed as by design. The mechanism in the claim is accurate; the defect reading is withdrawn."
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: platform=3.1090.0
    at: 2026-10-28T21:24:53.265Z
    by: session:042feeaa
    bodyHash: 3ae5a715e779
    defect: none
    who: Lenajava1
    note: "Defect marker withdrawn: the QA team judged this behaviour by design (team decision, no doc page cited). An operator with loginOnBehalf can impersonate an Administrator-type user and the session carries the target's rights; the claim is unchanged. BL-AUTH-005/006 and the IMP-022 expectation still say the opposite and need a separate sync."
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    conditions: platform=3.1108.0-pr-3191-97ad; module:VirtoCommerce.Store=3.1017.0-pr-201-d1ff; role=loginOnBehalf with StoreSelectedScope
    at: 2026-12-04T07:29:10.552Z
    by: session:74428e8d
    bodyHash: 3ae5a715e779
    who: kutasinaelena
    contradicts: true
    contested: platform 3.1108.0-pr-3191-97ad vs 3.1076.0; virtocommerce.fileexperienceapi 3.1010.0 vs 3.1004.0; virtocommerce.marketingexperienceapi 3.1006.0 vs 3.1004.0; virtocommerce.profileexperienceapimodule 3.1029.0 vs 3.1019.0; virtocommerce.xapi 3.1034.0-alpha.238-vcst-6824 vs 3.1024.0; …
    note: "On the VCST-6608 build the impersonate grant refuses an Administrator target: a Manager scoped to the target's store (StoreSelectedScope) POST /connect/token grant_type=impersonate user_id=<Administrator with StoreId in scope> answered 403 insufficient_access (ID2095) with no access_token, also from inside an impersonated session (checklist B2, B5 in the ticket run 2026-12-02). The claim 'no guard on the target' holds only for builds without vc-platform#3191."
---
On vcst (Platform 3.1076.0) regression run REG-2026-10-02-2022 (suite 082 / IMP-022): a storefront operator holding only platform:security:loginOnBehalf (role 'Organization maintainer', non-admin) opened the built-in Administrator user record in the Admin SPA, which showed an ENABLED 'Login on behalf' button, and successfully switched the storefront into the admin account's session (banner 'John Mitchell logged in as admin'; target userId 1eb2fa8ac6574541afdb525833dadb46). Source confirms the mechanism: vc-platform AuthorizationController.Exchange() impersonate-grant block (POST /connect/token grant_type=impersonate) authorizes the OPERATOR's SecurityLoginOnBehalf permission (skipped for nested impersonation) but validates the TARGET only for existence — no IsAdministrator / user-type / lock-state / privilege guard — and builds the token from the target (context.User = impersonatedUser.CloneTyped(); CreateTicketAsync(impersonatedUser,...)), so the issued token carries the target's roles incl. Administrator. Same class as the punchout escalation in KB-ACC12F26 (that sibling grant was live-observed to yield role=__administrator / currentuser isAdministrator:true). NOT yet live-verified on 3.1076.0: calling an admin-only platform API with the admin impersonation token to read isAdministrator first-hand (the read-only repro was blocked by the test harness this session). Candidate privilege-escalation bug; contradicts BL-AUTH-005/006 and IMP-022 oracle (admins must not be impersonable).
