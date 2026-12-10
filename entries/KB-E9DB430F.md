---
id: KB-E9DB430F
subject: A back-office Manager user with no contact lands on /403 after storefront password sign-in
plane: experiential
question: What happens on the storefront when a back-office Manager user (not administrator, no contact, no store) signs in with email and password, and which GraphQL operation returns Forbidden?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /403
evidence:
  - method: observation
    deployment: vcst_qa
    build: b8308ad4ca291530
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; module:VirtoCommerce.ProfileExperienceApiModule=3.1031.0; userType=Manager; memberId=null; storeId=null
    at: 2026-12-09T14:36:03.767Z
    by: session:246b3c5a
---
A platform user of type Manager, isAdministrator false, no roles, memberId null and storeId null can sign in on the storefront with email + password, but the first page load after sign-in and every fresh load of / end on /403 Access denied. The header Ship to selector issues GetCurrentUserAddresses (query currentCustomerAddresses), which answers errors[0].extensions.code Forbidden (Access denied., thrown by ProfileExperienceApi ProfileSchema.CheckAuthAsync); the storefront routes that Forbidden to /403 and the console logs one ApolloError: Access denied. GetSearchHistory (searchHistory) also answers Forbidden on the same load. Observed identically 2026-12-09 on vcst (platform 3.1111.0, theme 2.64.0-alpha.2728, ProfileExperienceApi 3.1031.0) and vcptcore_qa1 (platform 3.1109.0, theme 2.64.0-pr-2741, ProfileExperienceApi 3.1031.0-pr-168), so it does not come from vc-frontend PR 2741; both platform builds contain vc-platform PR 3191.
