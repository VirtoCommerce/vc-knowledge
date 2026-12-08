---
id: KB-6B51CF3B
subject: The product-subscription storefront plugin still renders the period as a VcSelect dropdown in its compact layout (variation rows on the product page); the card picker is used in the full layout and in the purchase-options dialog
plane: experiential
question: Where does the product-subscription storefront plugin use the card picker for the delivery interval, and where a select?
status: active
appliesTo:
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /product/{id}
  - coordinate: Mutation.setCartItemSubscription
evidence:
  - method: source
    deployment: VirtoCommerce.ProductSubscription@3.1000.0-pr-1-e68a
    at: 2026-12-08T15:05:09.868Z
    by: session:1f7200b7
    who: Lenajava1
---
Read at vc-module-product-subscription e68ac41 (contains the merge of PR #4 that moved the picker to VcVariantPicker type=card): components/purchase-options.vue renders SubscriptionFrequencyPicker (cards) in its full layout, and a VcSelect (select dropdown, test-id purchase-option-frequency-<productId>) in its compact layout, which index.ts registers on the product page as variationPurchaseOptions for each row of a variations table or list. The cart line's Subscribe/Change and the account subscription details' Change frequency both open purchase-options-modal.vue, which uses SubscriptionFrequencyPicker. The selected value in all of them is the interval key UNIT:COUNT (for example MONTH:1); the visible label comes from intervals_short in the plugin's locales ("1 month", "1 Monat", "1 mês").
