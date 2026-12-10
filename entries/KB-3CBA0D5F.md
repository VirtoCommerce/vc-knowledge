---
id: KB-3CBA0D5F
subject: With the VCST-6132 fix, POST /connect/token grant_type=otp_email falls back to the buyer's remaining organization exactly like the password grant when the sent organization_id is removed, locked, Invited, Rejected or Deleted; refresh_token to a blocked org still fails
plane: experiential
question: After the VCST-6132 fix, which organization does an otp_email sign-in land in when the last-used organization_id is no longer usable?
questions:
  - text: Does code sign-in fall back to another organization when the buyer is locked in the last-used organization?
  - text: connect/token otp_email organization_id blocked membership fallback after vc-module-customer PR 321
  - text: Can a refresh_token organization switch fall back to another organization?
concepts:
  - id: otp
  - id: organization
  - id: sign-in
status: active
appliesTo:
  - axis: feature
    value: otp-sign-in
  - axis: surface
    value: rest
  - axis: ticket
    value: vcst-6132
anchors:
  - coordinate: POST /connect/token
  - coordinate: POST /api/otp/request
  - coordinate: POST /api/customer/organization-memberships/{id}/lock
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: b18a795959ce0db8
    conditions: module:VirtoCommerce.Customer=3.1030.0-pr-321-c54f; store=B2B-store
    at: 2026-10-16T11:57:23.952Z
    by: session:93dd4302
    who: kutasinaelena
    note: "distinct: KB-ED213173 is the pre-fix behaviour on Customer 3.1029.0 (otp_email fails); this is the post-fix behaviour on the PR #321 build (otp_email falls back), across all five blocked states plus refresh_token."
  - method: observation
    deployment: vcptcore_qa1
    build: 5b60cc99a102c4af
    conditions: module:VirtoCommerce.Customer=3.1030.0-pr-321-c54f; platform=3.1084.0-pr-3140; store=B2B-store
    at: 2026-10-19T22:11:25.273Z
    by: session:1b3fc42e
    bodyHash: 9e8fee29dd1b
    who: kutasinaelena
    note: "Re-observed 2026-10-19 with a fresh disposable buyer (A,B). otp_email org=A: removed/Invited/Rejected/Deleted/locked in A -> 200 claim B; both locked -> 200 no organization_id claim; both Rejected/Invited/Deleted -> 400 invalid_grant with exactly one errors[] entry (user_is_rejected_in_organization / user_invitation_pending_in_organization / user_is_removed_from_organization), identical on password. A removed + B Rejected and A locked + B Rejected -> 200 no claim on both grants. refresh_token to A gives user_is_locked_in_organization / invalid_organization_id only when the refresh token was issued AFTER the membership change: a membership write terminates the user's sessions, so a refresh token from before it fails with code-less invalid_grant 'no longer valid' (see KB-D1D30720)."
  - method: observation
    deployment: vcptcore_qa1
    build: 44afaf683e598288
    conditions: platform=3.1084.0-pr-3140; theme=2.61.0-pr-2575; module:VirtoCommerce.Customer=3.1030.0-pr-321-c54f; store=B2B-store
    at: 2026-10-19T22:26:28.126Z
    by: session:1b3fc42e
    bodyHash: 9e8fee29dd1b
    who: kutasinaelena
    note: "Re-observed through the storefront /sign-in code flow (the request carried organization_id=A): removed / locked / Invited / Rejected / Deleted A -> 200 claim B; both locked -> 200 no claim; both Rejected -> 400 user_is_rejected_in_organization with one errors[] entry; A removed + B Rejected -> 200 no claim."
  - method: observation
    deployment: vcptcore_qa1
    build: 44afaf683e598288
    conditions: module:VirtoCommerce.Customer=3.1030.0-pr-321-c54f; store=B2B-store
    at: 2026-10-19T22:34:45.523Z
    by: session:1b3fc42e
    bodyHash: 9e8fee29dd1b
    who: kutasinaelena
    note: "Password grant re-observed 2026-10-20 with seeded multi-org persona: explicit organization_id=A with A Invited -> 200 claim B; A Invited + permanently locked -> 200 claim B; single-membership buyer with its only org temp-locked (future lockoutEnd), explicit org=A -> 200 with NO organization_id claim (not 400 user_is_locked_in_organization). Global /locked stays false."
  - method: observation
    deployment: vcptcore_qa1
    build: 44afaf683e598288
    conditions: module:VirtoCommerce.Customer=3.1030.0-pr-321-c54f; module:VirtoCommerce.OTP=3.1000.0; store=B2B-store
    at: 2026-10-19T22:39:01.277Z
    by: session:1b3fc42e
    bodyHash: 9e8fee29dd1b
    who: kutasinaelena
    note: "Re-observed 2026-10-20 (suite 105 OTP-042..051, fresh disposable buyer per case): Deleted in A -> 200 claim B and currentOrganizationId persisted to B; all Invited / all Deleted -> 400 invalid_grant with one errors[] entry (user_invitation_pending_in_organization / user_is_removed_from_organization); A removed or locked + B Rejected -> 200 no claim on both otp_email and password; impersonate to a locked A -> 400 user_is_locked_in_organization (no fallback); wrong code with locked A -> 400 invalid_code, no org write; globally locked account -> global lockout code, not a fallback."
  - method: observation
    deployment: vcptcore_qa1
    build: a065342a82b3d4c1
    conditions: module:VirtoCommerce.Customer=3.1030.0-pr-321-c54f; store=B2B-store
    at: 2026-10-20T10:40:23.476Z
    by: session:1b3fc42e
    bodyHash: 9e8fee29dd1b
    who: kutasinaelena
    note: "Re-observed on the password grant with refresh tokens minted AFTER the membership change: single-org temp-locked -> password 200 no organization_id claim, refresh_token to that org 400 invalid_grant errors[]=[user_is_locked_in_organization]; multi-org A Invited -> password org=A 200 claim B, refresh_token org=A 400 errors[]=[user_invitation_pending_in_organization]; A Invited + permanently locked -> password org=A 200 claim B, implicit 200 claim B, refresh_token org=A 400 errors[]=[user_is_locked_in_organization] only (lock beats status). Global /locked false throughout."
  - method: observation
    deployment: vcptcore_qa1
    build: 23abf91a5a093637
    conditions: theme=2.61.0-pr-2564-2fa8; store=B2B-store
    at: 2026-10-20T17:46:47.719Z
    by: session:1b3fc42e
    bodyHash: 9e8fee29dd1b
    who: kutasinaelena
    note: "Storefront UI path 2026-10-20: org admin blocked the member via /company/members (LockOrganizationContact, errors[] empty). Member password sign-in -> 200 organization_id claim = the other (unlocked) org, header shows it, account-menu Organizations listbox shows the blocked org as a disabled option with a lock icon. refresh_token (minted after the block) with organization_id=blocked org -> 400 error=invalid_grant, code and errors[0].code=user_is_locked_in_organization, errorDescription \"Your access to organization '<id>' has been blocked. Please contact your organization administrator.\" (response field is camelCase errorDescription, not error_description)."
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    at: 2026-10-28T10:04:12.529Z
    by: session:7e8ea7fb
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    note: "Re-observed on vcst_qa (platform build with Customer module of the PR #321 line): otp_email falls back to remaining org for locked/removed/Invited/Rejected/Deleted last-used org (storefront UI, 6 scenarios); refresh_token minted AFTER the change to a locked org -> 400 errors[]=[user_is_locked_in_organization], after removal -> invalid_organization_id; a refresh token minted BEFORE any membership write (lock/unlock/removal) is revoked: 400 invalid_grant 'The specified refresh token is no longer valid' with no org code."
  - method: observation
    deployment: vcptcore_regression
    build: 9648699210e92bd7
    conditions: platform=3.1076.13; module:VirtoCommerce.Customer=3.1029.1; store=B2B-store
    at: 2026-11-10T07:14:48.712Z
    by: session:cb5a6bb9
    bodyHash: 9e8fee29dd1b
    who: Aleksandra-Mitricheva
    note: "Password grant on Customer 3.1029.1: multi-org buyer, organization_id=A with A Invited / locked / Invited+locked -> 200 claim B; single-org temp-locked -> 200 no org claim; refresh_token minted after the change to A -> 400 user_invitation_pending_in_organization / user_is_locked_in_organization (lock beats status); single-org Invited/Rejected/Deleted explicit -> 400 with the matching code. A bogus or foreign organization_id also -> 200 with a different org's claim."
  - method: observation
    deployment: vcst_qa
    build: a1bd5cbdd8350608
    conditions: platform=3.1097.0; module:VirtoCommerce.Customer=3.1033.0; theme=2.62.0-alpha.2647; store=B2B-store
    at: 2026-11-12T13:26:55.475Z
    by: session:9c36bcd2
    bodyHash: 9e8fee29dd1b
    note: "Password grant, buyer Approved in org A and Rejected in org B after declining the storefront invite: organization_id=B -> 200 with organization_id claim A; storefront re-sign-in lands in A, account-menu listbox shows only A."
  - method: observation
    deployment: vcst_qa
    build: 2ff67d68f7987d9e
    conditions: module:VirtoCommerce.Customer=3.1033.0; module:VirtoCommerce.OTP=3.1002.0-pr-4-83d4; store=B2B-store
    at: 2026-11-18T15:32:34.464Z
    by: session:6da8340c
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    note: "REG-2026-11-18-1510 suite 105 OTP-042..051 on Customer 3.1033.0: A Deleted -> otp_email 200 claim B and currentOrganizationId persisted to B; all Invited / all Deleted -> 400 with one errors[] entry (user_invitation_pending_in_organization / user_is_removed_from_organization); A removed or locked + B Rejected -> 200 with no organization_id claim on both otp_email and password; A locked as current org -> 200 claim B and current written to B, both locked -> 200 no claim, current unchanged; wrong code with locked A -> 400 invalid_code, no org write; globally locked account -> 400 user_is_locked_out only."
  - method: observation
    deployment: vcst_qa
    build: 2b7c46e6924efca5
    conditions: platform=3.1099.0; module:VirtoCommerce.Customer=3.1033.0; store=B2B-store
    at: 2026-11-23T13:13:06.070Z
    by: session:7ce2b8e4
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    note: "2026-11-23: a refresh token minted before POST /api/customer/organization-memberships/{id}/lock returned 400 invalid_grant ID2018 'no longer valid' with no org code, both for the locked org and for an unlocked org of the same buyer. The password grant with organization_id = the locked org returned 200 and fell back to another org."
  - method: observation
    deployment: vcst_qa
    build: 7f9888707d648724
    conditions: platform=3.1099.0; module:VirtoCommerce.Customer=3.1033.0; store=B2B-store
    at: 2026-11-24T09:15:46.063Z
    by: session:7ce2b8e4
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    note: "2026-11-24 vcst REST: a refresh token minted before the lock gets 400 invalid_grant ID2018 with no errors[] and no code, for the locked org and the unlocked org (4 of 4 runs); a refresh token minted after the lock gets 400 errors[]=[user_is_locked_in_organization] (4 of 4). Contact PUT removing org B: pre-removal refresh gets a code-less 400, post-removal refresh to B gets invalid_organization_id (1 of 1). otp_email sign-in can be driven from REST via POST /api/otp/request plus the journal code."
  - method: observation
    deployment: vcst_qa
    build: 7f9888707d648724
    conditions: platform=3.1099.0; module:VirtoCommerce.Customer=3.1033.0; store=B2B-store
    at: 2026-11-24T09:28:13.488Z
    by: session:7ce2b8e4
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    note: "REG-2026-11-24-1024 CUST-173 (REST): two refresh tokens minted before POST /api/customer/organization-memberships/{id}/lock both got 400 invalid_grant ID2018 'no longer valid', no errors[] and no code, for the locked org and for the unlocked org; password grant after the lock 200 with organization_id claim = unlocked org; refresh token minted after the lock to the locked org got 400 invalid_grant with exactly one errors[] entry user_is_locked_in_organization."
  - method: observation
    deployment: vcst_qa
    build: 7f9888707d648724
    conditions: platform=3.1099.0; module:VirtoCommerce.Customer=3.1033.0; module:VirtoCommerce.OTP=3.1002.0-pr-4-83d4; theme=2.63.0-pr-2667-0444-0444048a; store=B2B-store
    at: 2026-11-24T09:31:16.261Z
    by: session:7ce2b8e4
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    note: "2026-11-24 suite 104 OTP-039, fresh disposable buyer in A and B: refresh token minted after locking B, refresh_token with organization_id=B -> 400 invalid_grant, errors[]=[user_is_locked_in_organization], no access_token; after removing B via contact PUT, a refresh token minted after the removal to B -> 400 invalid_grant errors[]=[invalid_organization_id], no access_token. Storefront UI: with B locked mid-session the header Organizations listbox lists B as a disabled option (GetOrganizations isLockedForCurrentUser=true); keyboard ArrowDown does not move focus onto the disabled option, Enter leaves the header on A and sends no /connect/token. The storefront otp_email request on a fresh session and after sign-out carried no organization_id."
  - method: observation
    deployment: vcst_qa
    build: 6feb83b80e6f1f12
    conditions: theme=2.63.0-alpha.2681; store=B2B-store
    at: 2026-11-26T07:55:29.924Z
    by: session:779b94fc
    bodyHash: 9e8fee29dd1b
    who: kutasinaelena
    note: "2026-11-26 storefront: refresh token minted before POST /api/customer/organization-memberships/{id}/lock -> refresh_token switch to the locked org answered 400 invalid_grant ID2018 'no longer valid', code-less."
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: platform=3.1109.0; module:VirtoCommerce.Customer=3.1037.0; theme=2.64.0-pr-2701-be3f-be3fba7d; store=B2B-store; setting:Authorization:EnablePersistentStorageTokenValidation=true
    at: 2026-12-08T19:51:16.348Z
    by: session:ef677d4e
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    contradicts: true
    contested: platform 3.1109.0 vs 3.1090.0; virtocommerce.customer 3.1037.0 vs 3.1031.0; virtocommerce.otp 3.1003.0 vs 3.1001.0
    note: "Disputes only the 'unlock' in the 2026-10-28 note ('a refresh token minted BEFORE any membership write (lock/unlock/removal) is revoked'). An unlock does not end the buyer's sessions. REG-2026-12-08-1911 B2C-ORG-048 (storefront): buyer in two orgs signed in AFTER one membership was locked, so its tokens predate the unlock; the membership was then unlocked out of band (POST /api/customer/organization-memberships/{id}/unlock), wait 65 s, fresh page load in the SAME session: no redirect to Sign In, no re-login, every /graphql 200, no 401/403; GetOrganizations returns isLockedForCurrentUser=false for both orgs and the header Organizations listbox has no disabled option. Source agrees: vc-module-customer RevokeTokenOrganizationMembershipChangedEventHandler calls TerminateAllUserSessions only for a membership Deleted, Modified to IsCurrentlyLocked, or Modified into a blocking status; an unlock (IsLocked true->false, status unchanged) matches none. The lock and removal legs of the entry, and its otp_email/password fallback claim, are not disputed. The 10-28 observation likely saw the revocation caused by the preceding lock."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store
    at: 2026-12-09T22:42:51.639Z
    by: session:f2cbfdc9
    bodyHash: 9e8fee29dd1b
    who: Lenajava1
    note: "Lock leg only: a refresh token minted before POST /api/customer/organization-memberships/{id}/lock got 400 invalid_grant ID2018 'no longer valid', code-less, on the storefront switch to the locked org."
  - method: observation
    deployment: vcptcore_qa1
    build: 18395f69047b73f5
    at: 2026-12-07T20:53:04.624Z
    by: session:8700d066
    bodyHash: 9e8fee29dd1b
---
On vcptcore_qa1 running VirtoCommerce.Customer 3.1030.0-pr-321-c54f (PR build of vc-module-customer#321), a disposable buyer with memberships in org A and org B signed in with organization_id=A on every call. For the otp_email grant (fresh code per scenario from POST /api/otp/request) and the password grant, results were identical. Both active: 200 with claim A. Removed from A: 200 with claim B. Locked in A: 200 with claim B. Membership Invited, Rejected or Deleted in A: 200 with claim B. Locked in both: 200 with no organization_id claim. Rejected in both: 400 invalid_grant, code user_is_rejected_in_organization. grant_type=refresh_token with organization_id=A while locked in A: 400 invalid_grant, code user_is_locked_in_organization, so an explicit switch still gets no fallback. Before the fix (3.1029.0) the removed-from-A otp_email case returned 400 invalid_grant; see KB-ED213173.
