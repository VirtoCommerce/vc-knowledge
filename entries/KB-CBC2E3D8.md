---
id: KB-CBC2E3D8
subject: Query.configurationItems without cartId or cartName only finds carts with no organization, so a line in an org-scoped default cart reads back empty
plane: experiential
question: Which cart does Query.configurationItems read when no cartId or cartName is passed?
questions:
  - text: Why does configurationItems return an empty list for a line that addConfigurationItem just updated?
  - text: Does configurationItems need cartId for a B2B user's default cart?
status: active
appliesTo:
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.configurationItems
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 5d3b40b05442331e
    conditions: platform=3.1107.0; module:VirtoCommerce.XCart=3.1049.0-pr-157-f22c; role=B2B organization buyer
    at: 2026-12-02T14:58:45.431Z
    by: session:eeaf30f6
    who: kutasinaelena
---
Signed in as a B2B organization buyer (xAPI, B2B-store), a configured line was added to the buyer's `default` cart, which carries the buyer's organizationId. Query.configurationItems(storeId, currencyCode USD, lineItemId, userId) without cartId/cartName returned configurationItems [] (also with cultureName, also after 8 s). The same read with cartId:<cart id> or cartName:"default" returned both configuration items. A line in a newly created named cart (no organization) read back fine without cartId. Source: when no cartId is given, XCart CartAggregateRepository.GetCartAsync(ICartRequest) builds the search criteria with OrganizationIdIsEmpty = string.IsNullOrEmpty(request.OrganizationId) and Name = request.CartName, so only organization-less carts match. Pass cartId (or cartName plus organization context) to read an org-scoped cart. The behaviour is the same on a build without and with the VCST-6824 XCart PR (#157 does not touch this code).
