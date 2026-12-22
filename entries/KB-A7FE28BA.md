---
id: KB-A7FE28BA
subject: Order search on /account/orders finds orders by a product's name or SKU, puts the matching product first in the row and highlights a name match but not a SKU match
plane: experiential
question: Can /account/orders be searched by product name or SKU, and how is the match shown?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/orders
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=2.66.0-alpha.2762; module:VirtoCommerce.XOrder=3.1022.0
    at: 2026-12-22T19:59:59.120Z
    by: session:02c797e9
    who: ivan-kalachikov
---
On theme 2.66.0-alpha.2762 searching "paper cups" returned the three orders holding "Paper Coffee Cups, 12 oz, 50 pack"; each row read "Contains Paper Coffee Cups…" with the words Paper and Cups marked and that product's photo first, under the heading '3 orders for "paper cups"'. Searching the product's SKU returned the same three orders with the product first, but nothing marked. The status chips narrowed to the statuses of the found orders.
