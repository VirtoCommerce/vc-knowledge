---
id: KB-B7C15FAA
subject: MFA 3.1006.0 (PR 9) refuses self-service MFA changes for an account with lockout disabled with errorCode lockout_disabled, before sending a code, and reports canChange* false
plane: experiential
question: What do mfaSettings, requestMfaChangeCode and the update mutations do for a storefront account whose lockout is disabled?
questions:
  - text: Why does the MFA widget show no switch for an account with lockoutEnabled false?
  - text: Which errorCode does updateMfaUserMode return for a lockout-disabled user?
  - text: Does a lockout-disabled user get an MFA change code email?
status: active
appliesTo:
  - axis: feature
    value: mfa-store-modes
  - axis: surface
    value: graphql
anchors:
  - coordinate: Query.mfaSettings
  - coordinate: Mutation.requestMfaChangeCode
  - coordinate: Mutation.updateMfaUserMode
  - coordinate: Mutation.updateMfaOrganizationMode
evidence:
  - method: source
    deployment: vc-module-mfa@fad853d9
    at: 2026-12-03T12:58:20.179Z
    by: session:16a1ae8b
    who: Lenajava1
  - method: source
    deployment: vc-module-mfa@2fa0ef92
    at: 2026-12-03T14:26:58.092Z
    by: session:16a1ae8b
    bodyHash: 44d9551a9bcf
    who: Lenajava1
    note: "Unchanged at the PR-13 head 2fa0ef92 (deployed on vcst as 3.1008.0-pr-13-2fa0): MfaSelfService.cs:122 IsLockoutEnabled = user.LockoutEnabled; :125 CanChangeUserMode = isCustomerChoice && IsLockoutEnabled && UserMode != Required; :131 same for the organization; GetRefusalOutcome :169-184 SelfServiceNotAllowed > LockedByAdministrator > LockoutDisabled. MfaErrorDescriber.cs:27-30 lockout_disabled. Read from source only."
---
Read at vc-module-mfa@fad853d9 (PR 9), not observed live. MfaSelfService.GetSettingsCoreAsync sets IsLockoutEnabled = user.LockoutEnabled and CanChangeUserMode = isCustomerChoice && IsLockoutEnabled && UserMode != Required (organization: also canManageOrganization && OrganizationMode != Required). SendChangeCodeAsync, ChangeUserModeAsync and ChangeOrganizationModeAsync check the refusal first, before any code is sent or checked; GetRefusalOutcome answers SelfServiceNotAllowed outside CustomerChoice, LockedByAdministrator when the mode is Required, otherwise LockoutDisabled when lockout is off. MfaResponseFactory maps LockoutDisabled to errorCode "lockout_disabled", description "Two-factor sign-in is not available for accounts without lockout protection." Covered by MfaSelfServiceTests (send nothing, refuse before checking the code, Required wins as locked_by_administrator, missing permission wins as organization_not_allowed, non-CustomerChoice wins as self_service_not_allowed). MfaSettingsType exposes isLockoutEnabled.
