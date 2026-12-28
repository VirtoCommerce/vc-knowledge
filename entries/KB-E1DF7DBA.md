---
id: KB-E1DF7DBA
subject: Removing every line from /cart keeps the cart's shipment and its method; Clear cart removes the shipment and payment
plane: experiential
question: Does an emptied cart on /cart keep its shipment method for the next product, and does Clear cart reset it?
status: active
appliesTo:
  - axis: feature
    value: cart
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
  - coordinate: Mutation.clearCart
  - coordinate: Query.cart
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=3.6.0-pr-62-39bb; platform=3.1120.0; module:VirtoCommerce.XCart=3.1056.0-pr-168-553a
    at: 2026-12-28T12:12:33.219Z
    by: session:16049610
    who: ivan-kalachikov
---
A personal buyer's cart had a BuyOnlinePickupInStore shipment. After every line was removed with "Remove from cart", Query.cart returned no items but the same shipment (same id, same method) and the payment; a product added later opened /cart with that same delivery choice. After "Clear cart" and Yes, Query.cart returned no shipments and no payments, and the next product started with no delivery method selected.
