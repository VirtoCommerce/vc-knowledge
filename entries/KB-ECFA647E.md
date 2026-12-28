---
id: KB-ECFA647E
subject: With the PickupLocation index disabled, cartPickupLocations and productPickupLocations return 0 without an error, while store-level pickupLocations lists the active location
plane: experiential
question: Why do Query.cartPickupLocations and Query.productPickupLocations return nothing for an active pickup location whose fulfillment center stocks the product?
concepts:
  - id: pickup
status: active
appliesTo:
  - axis: feature
    value: bopis
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.cartPickupLocations
  - coordinate: Query.productPickupLocations
  - coordinate: GET /api/shipping/pickup-locations/indexedSearchEnabled
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: module:VirtoCommerce.Shipping=3.1013.0; module:VirtoCommerce.XPickup=3.1010.0; setting:XPickup.Enabled=true
    at: 2026-12-28T11:28:32.632Z
    by: session:16049610
    who: ivan-kalachikov
    note: "distinct: KB-A91E80EC is about which locations stock the product; here the location's fulfillment center does stock it and the queries still return 0 because the PickupLocation index is disabled on the stand."
---
With XPickup.Enabled on and one active location bound to the only fulfillment center stocking the product (24 in stock), Query.pickupLocations returned 1, but Query.productPickupLocations and Query.cartPickupLocations returned totalCount 0 with no errors. GET /api/shipping/pickup-locations/indexedSearchEnabled returned false and GET /api/search/indexes had no PickupLocation type. The storefront cart shows the Pickup switch, then "There are no available pickup points for these products", and the product page shows no pickup block. In source (Shipping 3.1013.0) indexed search of locations depends on the app setting Search:PickupLocationFullTextSearchEnabled; turning it on was not tried here.
