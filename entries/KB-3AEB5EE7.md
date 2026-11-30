---
id: KB-3AEB5EE7
subject: "On vc-frontend-next 3.4.0-pr-28 /compare with one product reads '1 of 5 added in <category>', and Add to Compare on a product page flips to a pressed 'Remove from Compare' and sets the header to 'Compare: 1'"
plane: experiential
question: What does /compare show after a guest adds one product with Add to Compare on the product page?
questions:
  - text: What is the /compare counter text with one product?
  - text: What happens to the Add to Compare button on the product page after clicking it?
  - text: How is the compare list cleared on /compare?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
anchors:
  - coordinate: /compare
evidence:
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=3.4.0-pr-28-a2bc-a2bcadb3; module:VirtoCommerce.ProductComparison=3.1000.0; role=guest
    at: 2026-11-30T16:36:42.389Z
    by: session:64adc908
    who: Lenajava1
---
Guest, Chromium 1920, ProductComparison module 3.1000.0. Empty /compare reads '0 of 5 added' with 'Clear all' disabled. On a simple product page, 'Add to Compare' becomes 'Remove from Compare' [pressed], a toast says the product 'is added to compare list (items left - 4)' with a Compare link, and the header link becomes 'Compare: 1'. /compare then reads '1 of 5 added in <category name>' (the category tab of the product, e.g. a pressed tab button '<category> 1'), with one column for the product. 'Clear all' opens a dialog 'Clear all' ('All 1 product will be removed from comparison.', Cancel / OK); OK returns '0 of 5 added'. On the product page the guest's Wishlist button is disabled ('Wishlists are available only for authenticated users').
