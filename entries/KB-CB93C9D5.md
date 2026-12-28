---
id: KB-CB93C9D5
subject: Switching storefront currency lists only products priced in it on /catalog and shows that price list's value
plane: experiential
question: What happens to the /catalog list and PDP price after switching the header currency to one where few products have a price?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: Query.products
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=3.6.0-pr-62-39bb-39bb7b46; store=B2B-store
    at: 2026-12-28T11:36:36.596Z
    by: session:16049610
    who: ivan-kalachikov
---
Switching USD to EUR on /catalog sent SearchProducts with currencyCode EUR and the filter price.EUR:(0 TO), so only the one EUR-priced product stayed listed (1 result instead of 223). It showed 13.00 EUR on the card and PDP while its USD price is 11.00 USD, i.e. the EUR price-list value, not a conversion. The PDP quantity stepper added it to a EUR cart.
