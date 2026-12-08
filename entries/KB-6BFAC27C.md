---
id: KB-6BFAC27C
subject: A stand on platform 3.1109.0 reports environmentName Production; with the MFA module uninstalled the administrator's Admin Shell password sign-in completes with no code step
plane: experiential
question: Why can the administrator not sign in to the Backoffice after the platform upgrade to 3.1108+/3.1109, and does it work without the MFA module?
questions:
  - text: Does the Backoffice ask the admin for an emailed code on a Production-mode stand
  - text: How does the admin sign in when MFA blocks the Backoffice
  - text: Which environment name does GET /api/platform/diagnostics/systeminfo report on vcptcore
status: active
appliesTo:
  - axis: feature
    value: mfa
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: /apps/admin-shell#/login
  - coordinate: POST /api/platform/security/login
  - coordinate: GET /api/platform/diagnostics/systeminfo
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 369f5bd8e4a2ca67
    conditions: platform=3.1109.0; environmentName=Production; module:VirtoCommerce.MFA=absent; module:VirtoCommerce.OTP=3.1003.0; module:VirtoCommerce.AdminShell=3.1104.0; role=platform administrator
    at: 2026-12-07T10:55:57.503Z
    by: session:4451f50d
    who: Lenajava1
---
vcptcore_qa 2026-12-07 ~10:54Z, after the stand was upgraded to platform 3.1109.0 (09:41Z) and the VirtoCommerce.MFA module was then removed from it (10:17Z, deploy note: MFA blocked test-account sign-in). GET /api/platform/diagnostics/systeminfo answers platformVersion 3.1109.0, environmentName Production, so the Production profile of 3.1108.0 applies (MFA default on when the module is installed). The stand root redirects to the Admin Shell /#/login. Signing in there as the platform administrator with a password: POST /api/platform/security/login 200, then POST /connect/token 200, landing on the dashboard with no code step. GET /api/platform/settings/MultiFactorAuthentication.Enabled answers 500 "Setting ... is not registered" and /api/mfa/* 404, so no MFA is enforced. The administrator account's currentuser has no email, so an emailed code could not reach it while MFA was installed. Swagger /docs/PlatformUI/swagger.json and /ui/graphiql still answer 200, so the stand overrides some Production defaults. OtpSignIn.Enabled (OTP 3.1003.0) reads value null, defaultValue true.
