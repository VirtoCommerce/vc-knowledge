---
id: KB-6E33B2AF
subject: With VirtoCommerce.Store 3.1015.0 the permission platform:security:loginOnBehalf offers no StoreSelectedScope, so a store-scoped login-on-behalf role cannot be created
plane: experiential
question: Can platform:security:loginOnBehalf be scoped to a store (StoreSelectedScope) on a stand running VirtoCommerce.Store 3.1015.0?
status: active
appliesTo:
  - axis: surface
    value: platform-api
anchors:
  - coordinate: GET /api/platform/security/permissions
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    conditions: platform=3.1106.0; module:VirtoCommerce.Store=3.1015.0
    at: 2026-12-04T09:58:56.273Z
    by: session:791e67d1
    who: kutasinaelena
---
On vcptcore (platform 3.1106.0, VirtoCommerce.Store 3.1015.0) the MFA fixture creator read GET /api/platform/security/permissions and found no available scope type for platform:security:loginOnBehalf (availableScopes empty), so it refused to build the store-scoped impersonation-operator role that VCST-6608 requires. The store scope for login on behalf arrives with vc-module-store #201; a stand on a store build without it cannot host store-scoped impersonation fixtures.
