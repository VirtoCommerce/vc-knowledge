---
id: KB-92C8AC3C
subject: "Turning on the global MultiFactorAuthentication.Enabled locks out a back-office admin whose account has lockout disabled: connect/token answers 400 lockout_disabled and the Admin asks for a code it cannot send"
plane: experiential
question: What happens to back-office sign-in when MultiFactorAuthentication.Enabled is set to true globally and the admin account has lockout disabled (POST /connect/token)?
status: active
appliesTo:
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /connect/token
  - coordinate: POST /api/platform/settings
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: bd5a2e1902d6d367
    conditions: platform=3.1107.0; module:VirtoCommerce.MFA=3.1007.0; setting:MultiFactorAuthentication.Enabled=true; adminLockoutEnabled=false
    at: 2026-11-30T14:42:58.531Z
    by: session:8377b258
    who: kutasinaelena
---
On VirtoCommerce.MFA 3.1007.0, setting the global MultiFactorAuthentication.Enabled to true (POST /api/platform/settings, 204) immediately applied to back-office accounts, not only to users with twoFactorEnabled. The admin account had lockout disabled, so POST /connect/token with the password grant answered 400 lockout_disabled ("Two-factor sign-in is not available for accounts without lockout protection"), and the Admin sign-in went to #!/sign-in-code with "This account can't sign in with a code. Contact your administrator." With no admin token the setting could not be reset through the API. Recovery per the MFA docs: set MultiFactorAuthentication__DisableEnforcement=true in the platform configuration and restart, sign in, set the setting back to false, then remove the switch.
