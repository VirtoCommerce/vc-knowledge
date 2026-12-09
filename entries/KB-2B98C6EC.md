---
id: KB-2B98C6EC
subject: Mutation.setCartItemSubscription refusing a line whose product is in the cart more than once returns only extensions.code SUBSCRIPTION_ERROR (no reason code), and the storefront PDP shows the generic "Something went wrong. Please try again."
plane: experiential
question: What does the storefront show when Subscribe & Save is refused because the product is in the cart more than once?
questions:
  - text: Does setCartItemSubscription send PRODUCT_IN_CART_MORE_THAN_ONCE in its error extensions?
  - text: Why does the PDP say Something went wrong when subscribing a configured line?
  - text: Is the subscription refusal reason translated on the storefront?
concepts:
  - id: cart-line-item
  - id: product-page
status: active
appliesTo:
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: Mutation.setCartItemSubscription
  - coordinate: /product/{id}
evidence:
  - method: observation
    deployment: vcst_qa
    build: 713adc0ce6ad0a86
    conditions: theme=2.64.0-pr-2602-fce2-fce25b02; module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-3aaa; module:VirtoCommerce.XCart=3.1050.0-pr-152-7908; store=B2B-store
    defect: VCST-6986
    at: 2026-12-09T12:05:44.903Z
    by: session:9f4d4cb4
    who: Lenajava1
    note: "distinct: KB-0AE0AA44 is about whether configurable/variation products can be subscribed at all; this entry is about the refusal path (product in cart more than once): which error extensions the server sends and which message the PDP shows."
  - method: observation
    deployment: vcst_qa
    build: 713adc0ce6ad0a86
    conditions: theme=2.64.0-pr-2602-fce2-fce25b02; module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-3aaa; store=B2B-store
    at: 2026-12-09T12:29:16.294Z
    by: session:9f4d4cb4
    bodyHash: cde067146e3d
    who: Lenajava1
    note: "Reproduced 3/3 with a different setup: one line subscribed + one line one-time of the same configurable product, then a fresh PDP with the one-time line's configuration, Subscribe & Save, Add to cart. AddItem creates a separate third line, setCartItemSubscription on it is refused with the same message and extensions {code, codes, details} only, and the PDP shows \"Something went wrong. Please try again.\""
---
Cart with two one-time lines of the same configurable product (Off-Road Bike, different configurations). On the PDP opened for one of them (?lineItemId=), choosing Subscribe & Save immediately sends Mutation.setCartItemSubscription; the response is errors[0].message "This product is in your cart more than once. Subscribe to each of its lines, or remove the others, to subscribe to this one." with extensions keys code, codes, details only (code SUBSCRIPTION_ERROR) - no data.reason / reason. The PDP status shows "Something went wrong. Please try again." (German: "Etwas ist schiefgelaufen. Bitte versuchen Sie es erneut."), and the line stays one-time. Reproduced 4/4. The module source at the deployed commit puts the reason in ExecutionError.Data["reason"] and the storefront plugin reads extensions.data.reason, so the reason is lost between them on this stand; the plugin's fallback is the generic text, not the server message.
