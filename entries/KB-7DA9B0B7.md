---
id: KB-7DA9B0B7
subject: platform REST APIs reject a store- or organization-scoped token with 401
plane: experiential
question: Why does /api/carts/{id} return 401 invalid_token with a token that works on /graphql?
questions:
  - text: Why does a platform REST cart call answer 401 invalid_token with a bearer token that storefront GraphQL happily accepts?
  - text: As QA, do I need a separate admin token when my test mixes storefront GraphQL calls with platform REST writes?
  - text: Is a 401 from the platform API with an organization-scoped token a missing permission or a token audience mismatch?
  - text: Which kind of access token can update cart line quantities through the platform REST endpoints?
  - text: Does requesting a token with a store id or organization id restrict it to the storefront API only?
concepts:
  - id: access-token
  - id: rest-api
status: active
appliesTo:
  - axis: surface
    value: rest
  - axis: surface
    value: xapi
anchors:
  - coordinate: /api/carts/{id}
  - coordinate: POST /connect/token
  - coordinate: /graphql
evidence:
  - method: observation
    deployment: vcst_qa
    at: 2026-09-25T11:16:31.344Z
    by: session:memimpor
    who: Lenajava1
    build: e7c4faf10f640e7c
    buildFrom: deploy-history
  - method: observation
    deployment: vcptcore_regression
    at: 2026-10-13T12:28:30.855Z
    by: session:624d35a1
    who: kutasinaelena
    contradicts: true
    note: Not every platform REST route rejects a storeId-scoped token with 401. A __customer password-grant token minted with storeId=B2B-store (aud resource_server) got 403 with WWW-Authenticate error=insufficient_access (ID2095) on GET /api/background-jobs/registered, i.e. the token was accepted and refused on permission, not on audience (Platform with BackgroundJobs 3.1052.0).
    build: ad2e031743ee94a0
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; store=B2B-store
    at: 2026-12-09T17:52:37.747Z
    by: session:f8a33924
    bodyHash: 8c3099142b7b
    who: Lenajava1
    contradicts: true
    contested: platform 3.1111.0 vs 3.1073.0-pr-3121-9965-vcst-4464-onx-mcp-auth-99655e69; virtocommerce.cart 3.1019.0 vs 3.1009.0; virtocommerce.fileexperienceapi 3.1010.0 vs 3.1004.0; virtocommerce.marketingexperienceapi 3.1006.0 vs 3.1004.0; virtocommerce.profileexperienceapimodule 3.1031.0 vs 3.1019.0; …
    note: "2026-12-09: a __customer password token minted on the platform host with storeId=B2B-store got 403 insufficient_access (ID2095) on GET /api/platform/settings, /api/platform/security/users and /api/platform/modules - accepted and refused on permission, not 401. The 401 seen here came only from a token minted on the storefront host: 401 invalid_token ID2088 'issuer ... not valid' on the same routes, an issuer mismatch rather than store scoping."
---
A token requested with storeId and/or organization_id is storefront-scoped: storefront GraphQL accepts it, but platform REST endpoints such as /api/carts/{id} reject it with 401 invalid_token - an audience problem, not a missing permission (which would be 403). An administrator token requested with no store and no organization context works: GET /api/carts returns 200 and a line-item quantity PUT returns 204. The same behaviour was seen on two deployments. A flow mixing storefront GraphQL and platform REST writes therefore needs two tokens.
