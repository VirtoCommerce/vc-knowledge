---
id: KB-38EBF91E
subject: xAPI cart itemsQuantity is the sum of the cart's line item quantities; itemsCount is the stored line items count
plane: experiential
question: "xAPI cart (GetFullCart / GetShortCart): does itemsQuantity equal the sum of lineItems quantity, and itemsCount the number of line items?"
status: active
appliesTo:
  - axis: surface
    value: xapi-graphql
anchors:
  - coordinate: Query.cart
  - coordinate: CartType.itemsQuantity
  - coordinate: CartType.itemsCount
evidence:
  - method: source
    deployment: vc-module-x-cart@master
    at: 2026-12-09T09:08:18.380Z
    by: session:29f44f89
---
In vc-module-x-cart master, CartType resolves `itemsQuantity` as `context.Source.LineItems.Sum(x => x.Quantity)` (description "Quantity of items") and `itemsCount` as `context.Source.Cart.LineItemsCount` (description "Item count"). So in one cart answer, itemsQuantity must equal the sum of lineItems[].quantity over the aggregate's line items; itemsCount is the persisted LineItemsCount, not computed from the list in the answer. A load-test detector can therefore treat itemsQuantity ≠ Σ quantity (with the full lineItems list selected) as a contradiction.
