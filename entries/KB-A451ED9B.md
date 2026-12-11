---
id: KB-A451ED9B
subject: Store-level MultiFactorAuthentication.StoreMode=Enabled alone (global off) makes the admin's REST password grant answer lockout_disabled when the admin has lockout disabled, while the Admin SPA cookie sign-in still works
plane: experiential
question: Does enabling MFA on one store (not globally) affect the back-office admin's POST /connect/token password grant?
questions:
  - text: Can a store MFA mode lock the admin out of the REST API?
  - text: Is the Admin SPA sign-in affected by a store StoreMode=Enabled?
status: active
appliesTo:
  - axis: surface
    value: admin-ui
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /connect/token
  - coordinate: PUT /api/stores
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 4a09281f85dc46ab
    conditions: platform=3.1112.0; module:VirtoCommerce.MFA=3.1011.0-pr-19-863a; setting:MultiFactorAuthentication.Enabled=false; setting:MultiFactorAuthentication.StoreMode=Enabled; adminLockoutEnabled=false
    at: 2026-12-11T14:16:13.892Z
    by: session:a0c4027f
    who: Dan-BV
    note: "distinct: KB-92C8AC3C is the GLOBAL setting and locks the Admin SPA too; this is a single STORE's StoreMode with global off, which breaks only the REST password grant and leaves the Admin SPA sign-in working — the recovery path differs."
---
With global MultiFactorAuthentication.Enabled=false, setting MultiFactorAuthentication.StoreMode=Enabled on the stand's storefront store made POST /connect/token grant_type=password (no storeId) for the admin account (lockout disabled) answer 400 lockout_disabled. The Admin SPA login form still signed the admin in, and the setting was reset there (Stores > store > Settings > Multi-factor authentication > Reset to default value > OK > Save), after which the password grant worked again. A refresh token minted before the change kept working (refresh grant) throughout the window.
