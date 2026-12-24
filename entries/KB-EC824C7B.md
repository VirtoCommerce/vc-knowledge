---
id: KB-EC824C7B
subject: GET /api/carts/{cartId}/availshippingrates returns FixedRate options with rate 10 and rateWithTax 0; POST /api/carts/availshippingrates with a minimal itemless cart body returns 500 NullReference
plane: experiential
question: What does the Cart REST available-shipping-rates endpoint return, and how does it react to a minimal cart body?
questions:
  - text: Is there a POST /api/cart/evaluate/shippingmethods endpoint?
  - text: Why is rateWithTax 0 on cart shipping rates?
  - text: Why does POST /api/carts/availshippingrates return 500 Object reference not set?
status: active
appliesTo:
  - axis: module
    value: cart
  - axis: surface
    value: rest-api
anchors:
  - coordinate: GET /api/carts/{id}/availshippingrates
  - coordinate: POST /api/carts/availshippingrates
evidence:
  - method: observation
    deployment: vcptcore_qa1
    conditions: platform=3.1114.0; module:VirtoCommerce.Cart=3.1020.0-alpha.845-vcst-6824; module:VirtoCommerce.Shipping=3.1013.0; role=admin
    at: 2026-12-17T14:49:00.056Z
    by: session:06dbb1a3
---
On vcptcore_qa1 B2B-store (USD) with an admin bearer token: POST /api/cart/evaluate/shippingmethods is 404 (no such route). GET /api/carts/{cartId}/availshippingrates on two existing carts returned 200 with BuyOnlinePickupInStore/Pickup rate 0 rateWithTax 0, FixedRate/Ground rate 10 rateWithTax 0, FixedRate/Air rate 10 rateWithTax 0 (store has no tax amounts on orders). POST /api/carts/availshippingrates with body {storeId, currency, languageCode, name, customerId, items:[]} returned 500 {message:'Object reference not set to an instance of an object.'}. Not compared against a release Cart build; whether rateWithTax=0 is by design is unverified.
