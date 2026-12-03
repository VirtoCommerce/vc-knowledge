---
id: KB-985D3EED
subject: The storefront MFA widgets register only when the platform lists VirtoCommerce.MFA with a version that has the mfa xAPI schema (3.1000.2+ on the 3.1000 line, 3.1002.0+); the organization widget also needs xapi:my_organization:mfa:manage, which no stock organization role carries
plane: experiential
question: When does the storefront show the MFA widget on Account Security and Company info, and which role grants xapi:my_organization:mfa:manage?
status: active
appliesTo:
  - axis: feature
    value: mfa-store-modes
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /company/info
  - coordinate: /account/security
  - coordinate: Query.mfaSettings
evidence:
  - method: source
    deployment: vc-frontend@2.62.0-pr-2622-caac275a
    at: 2026-11-04T11:18:03.179Z
    by: session:325c07df
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: ad2ed2b97c10a544
    conditions: platform=3.1094.0; module:VirtoCommerce.MFA=3.1002.0-pr-3-1a0f; theme=2.62.0-pr-2622-caac-caac275a
    at: 2026-11-04T14:24:47.401Z
    by: session:7f21950d
    bodyHash: cdad43e60dfd
    who: Lenajava1
    note: "Observed live 2026-11-04 (store windows CustomerChoice / AdminManaged): a member whose run org role adds xapi:my_organization:mfa:manage (present in the storefront me permissions) sees the company widget on /company/info; a member without it sees none, also while impersonated."
  - method: observation
    deployment: vcst_qa
    build: b0d1ac6487d06555
    conditions: theme=vc-frontend-next-3.3.0-pr-23-7be3; store=B2B-store; setting:MultiFactorAuthentication.StoreMode=CustomerChoice
    at: 2026-11-16T11:14:34.131Z
    by: session:1ffdf951
    bodyHash: cdad43e60dfd
    who: Lenajava1
    note: "2026-11-16: B2B-store is now in CustomerChoice, so the user widget on /account/security renders (\"Off\", \"Turn on\"); switching the store to Disabled for a minute made Query.mfaSettings answer storeMode Disabled, canChangeUserMode false and the widget disappeared. The entry's \"no store in AdminManaged or CustomerChoice\" line is outdated for B2B-store."
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: platform=3.1101.0; module:VirtoCommerce.MFA=3.1008.0-pr-13-2fa0; theme=2.64.0-pr-2692-0ff0-0ff0bd28; setting:MultiFactorAuthentication.StoreMode=CustomerChoice; store=B2B-store
    at: 2026-12-03T12:54:36.921Z
    by: session:16a1ae8b
    bodyHash: cdad43e60dfd
    who: Lenajava1
    note: "2026-12-03, CustomerChoice B2B store: a member with the stock org-employee role opened /company/info and saw no company MFA widget, and the page sent no GetMfaSettings request; the maintainer of the same org whose run org role adds xapi:my_organization:mfa:manage saw the company widget (Off / Not required, Turn on). The organization part of the claim held; the 'no store in CustomerChoice' line is stale as already noted."
---
Source read of vc-frontend PR 2622 (client-app/modules/mfa/index.ts, constants.ts, components/mfa-settings-widget.vue) and vc-module-mfa PR 3: init() returns without registering anything unless useModules() lists VirtoCommerce.MFA with a version that hasMfaSchema (SCHEMA_RELEASES 3.1000.2 and 3.1002.0; the 3.1001 line never got the schema); the module list needs setting XAPI.Security.ReturnModuleVersion. The user widget renders when storeMode is AdminManaged or CustomerChoice or isRequired is true; the organization widget renders only in those two store modes and only when the user holds xapi:my_organization:mfa:manage. The permission is registered by the MFA module (group XAPI) and the README says to add it to an organization role. Live 2026-11-04 on vcst_qa: the roles Organization maintainer, Organization manager, Organization employee and Purchasing agent do not contain it, and no store is in AdminManaged or CustomerChoice, so no storefront user can see the company widget.
