---
id: KB-E89D3AC4
subject: With PasswordLogin:Enabled=false, a non-administrator cannot sign in with a password through /connect/token or HTTP Basic, wrong Basic passwords are not counted, and administrators still sign in
plane: experiential
question: "With PasswordLogin:Enabled=false, can a non-administrator still sign in with a password through /connect/token or Authorization: Basic?"
questions:
  - text: What does the password grant return when password login is disabled?
  - text: Does HTTP Basic honour PasswordLogin:Enabled=false?
  - text: Do wrong Basic passwords lock a non-admin account when password login is disabled?
status: active
appliesTo:
  - axis: auth
    value: password
  - axis: surface
    value: platform-rest-api
anchors:
  - coordinate: POST /connect/token
  - coordinate: GET /api/platform/security/currentuser
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 5d3b40b05442331e
    conditions: platform=3.1107.0; setting:PasswordLogin:Enabled=false; role=non-administrator Manager
    at: 2026-12-02T13:29:57.038Z
    by: session:c39b5605
    who: kutasinaelena
---
The stand was redeployed with PasswordLogin__Enabled=false, and a fresh non-administrator Manager account was used. POST /connect/token grant_type=password with the correct password answered 400 invalid_grant, code password_login_disabled. GET /api/platform/security/currentuser with Authorization: Basic and the correct password answered 200 with an empty userName, so the user was not authenticated. Three wrong Basic passwords also returned an empty userName and left accessFailedCount at 0 with no lockoutEnd: the refusal happens before the password is checked, so nothing is counted. The built-in admin (isAdministrator) still authenticated through Basic and still received a password-grant token. After PasswordLogin__Enabled was set back to true, the same kind of account got a token again about 55 s after the merge.
