---
id: KB-D023E5AD
subject: "Sign-in cart merge: a line whose product is in both carts keeps the account line's selected state; guest-only lines keep their own; all-unselected on both sides stays unselected"
plane: experiential
question: After the sign-in merge, which selectedForCheckout state do the guest and account lines have?
concepts:
  - id: cart
  - id: cart-line-item
status: active
appliesTo:
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
  - axis: topic
    value: line-selection-state
anchors:
  - coordinate: /cart
  - coordinate: Mutation.mergeCart
  - coordinate: XPurchase.IsSelectedForCheckout
evidence:
  - method: observation
    deployment: vcst_qa
    build: a4c1e489d2208b6b
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; module:VirtoCommerce.XCart=3.1050.0-pr-152-7908; store=B2B-store; setting:XPurchase.IsSelectedForCheckout=true; actor=disposable personal customer; browser=firefox
    at: 2026-12-09T15:50:41.961Z
    by: session:6411e93b
    who: Lenajava1
    note: "distinct: Those entries cover gift-line separation and over-stock quantity after a merge; this one is about the per-line selected-for-checkout (checkbox) state after the merge, which none of them states."
---
Store setting Default selected for checkout on (new lines arrive selected). Disposable personal customer: account cart Alpha selected, ASUS unselected, Animal selected; guest cart Beta unselected, ASUS selected, Animal unselected. After sign-in (Mutation.mergeCart) a fresh /cart showed Beta unselected (guest-only keeps guest state), Alpha selected (account-only), ASUS qty 2 unselected and Animal qty 2 selected (product in both carts: quantities summed and the ACCOUNT line's state wins, whichever way it points); Subtotal counted only selected lines. A second run with every line unselected on both sides merged to quantities 3/3 (2+1), all unselected, Subtotal $0.00, Place order disabled; nothing was re-selected. Source: VirtoCommerce.XCart 3.1050.0 CartAggregate.MergeLineItemsFromCartAsync -> InnerAddLineItemAndReturnAsync: an existing line (same product and currency, not configured) only gets its quantity summed via InnerChangeItemQuantityAsync, a new line is added with its persisted SelectedForCheckout; the store setting XPurchase.IsSelectedForCheckout (default true) is applied only when a line is created by an add.
