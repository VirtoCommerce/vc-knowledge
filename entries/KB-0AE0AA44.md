---
id: KB-0AE0AA44
subject: For a variation parent and a configurable product with a subscription plan the PDP shows no Subscribe & Save; the variation-parent cart line offers it, the configured cart line does not, yet Mutation.setCartItemSubscription accepts the configured line and the order creates a subscription at the configured price
plane: experiential
question: Can a variation product or a configurable product be bought as a product subscription on the storefront?
questions:
  - text: Does the PDP show Subscribe & Save for products with variations?
  - text: Does setCartItemSubscription accept a configurable product line?
  - text: Does a product subscription keep the configuration of a configurable product?
status: active
appliesTo:
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /product/{id}
  - coordinate: /cart
  - coordinate: Mutation.setCartItemSubscription
  - coordinate: Query.subscriptionOffers
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: ccb4570264d7de66
    conditions: theme=2.63.0-pr-2602-399d; store=B2B-store
    at: 2026-11-16T16:25:23.405Z
    by: session:d9b8e380
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_qa1
    build: ccb4570264d7de66
    conditions: theme=2.63.0-pr-2602-399d; module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-595d; store=B2B-store
    at: 2026-11-16T18:44:39.598Z
    by: session:d9b8e380
    bodyHash: 50faae73789c
    who: kutasinaelena
    note: "Re-observed the UI half: the variation parent PDP and the configurable PDP show no purchase options, and the variation parent's /cart line shows an unticked 'Subscribe & Save Save 5%'. The API half was not re-run; the PR source agrees: the setCartItemSubscription handler checks only that an offer and the interval exist, with no check on product type."
  - method: observation
    deployment: vcptcore_qa1
    build: 959440e006132a35
    conditions: theme=2.63.0-pr-2602-57ad; module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-79cf; store=B2B-store
    at: 2026-11-17T12:19:54.370Z
    by: session:d9b8e380
    bodyHash: 50faae73789c
    who: kutasinaelena
    note: "Re-observed on theme 2.63.0-pr-2602-57ad: variation parent 122613 PDP has no purchase options, its /cart line offers unticked \"Subscribe & Save Save 5%\", Query.subscriptionOffers returns the plan; configurable PDP and cart line show none. API half not re-run. PO decision 2026-11-17: variation and configurable products are out of Phase 1, deferred to the next phase."
  - method: observation
    deployment: vcptcore_qa1
    build: 64572158414c7e91
    conditions: module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-a88d; theme=2.63.0-pr-2602-8ac5; store=B2B-store
    at: 2026-11-19T07:45:37.534Z
    by: session:d9b8e380
    bodyHash: 50faae73789c
    who: kutasinaelena
    note: "API half only, 2026-11-19: Mutation.setCartItemSubscription accepted a configured line (1 configurationItem, price 280 -> 266) and the variation-parent line 122613 (125 -> 118.75); the only variation 122613-1 could not be added (PRODUCT_FFC_QTY, available 0). UI half not re-checked here."
  - method: observation
    deployment: vcptcore_qa1
    build: 1dfb1b0bb5149a92
    conditions: module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-cb70; module:VirtoCommerce.XCart=3.1049.0-alpha.318-vcst-6507
    at: 2026-11-19T15:10:28.344Z
    by: session:d9b8e380
    bodyHash: 50faae73789c
    who: kutasinaelena
    note: "API half only, 2026-11-19 on pr-1-cb70: Mutation.setCartItemSubscription accepted configured lines (option $80 -> 266, option $40 -> 228, no option -> 190) and the variation parent 122613 (118.75); variation 122613-1 still not addable (PRODUCT_FFC_QTY). On this build ProductSubscription now exposes configuration / configurationHash (see KB-5C1846A3), so the body's last sentence no longer holds. UI half not re-checked here."
  - method: observation
    deployment: vcptcore_qa1
    build: 1dfb1b0bb5149a92
    conditions: theme=2.63.0-pr-2602-c8eb; module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-cb70; store=B2B-store
    at: 2026-11-19T15:19:50.319Z
    by: session:d9b8e380
    bodyHash: 50faae73789c
    who: kutasinaelena
    contradicts: true
    contested: theme 2.63.0-pr-2602-c8eb vs 2.63.0-pr-2602-399d; theme 2.63.0-pr-2602-c8eb-c8eb02fe vs 2.63.0-pr-2602-399d-399d5bf8; virtocommerce.cart 3.1015.0 vs 3.1014.0; virtocommerce.fileexperienceapi 3.1010.0 vs 3.1008.0; virtocommerce.marketingexperienceapi 3.1006.0 vs 3.1004.0; …
    note: "UI half changed on theme 2.63.0-pr-2602-c8eb: the configurable PDP now shows purchase options (One-time $200 / Subscribe & Save $190, tiles 1 month / 2 weeks) and the price follows the chosen option (Drop Bar 280/266, Standard 240/228, None 200/190); the one-time configured /cart line offers Subscribe (Purchase options modal) and a subscribed configured line shows 'Subscribed · Every …' + Change. PDP add sends AddItem with configurationSections, then SetCartItemSubscription with the new lineItemId. Variation parent not re-checked."
  - method: observation
    deployment: vcst_qa
    build: 713adc0ce6ad0a86
    conditions: theme=2.64.0-pr-2602-fce2-fce25b02; module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-3aaa; module:VirtoCommerce.XCart=3.1050.0-pr-152-7908; store=B2B-store
    at: 2026-12-09T12:05:36.090Z
    by: session:9f4d4cb4
    bodyHash: 50faae73789c
    who: Lenajava1
    contradicts: true
    contested: theme 2.64.0-pr-2602-fce2-fce25b02 vs 2.63.0-pr-2602-399d; theme 2.64.0-pr-2602-fce2-fce25b02 vs 2.63.0-pr-2602-399d-399d5bf8; virtocommerce.cart 3.1019.0 vs 3.1014.0; virtocommerce.fileexperienceapi 3.1010.0 vs 3.1008.0; virtocommerce.marketingexperienceapi 3.1006.0 vs 3.1004.0; …
    note: "UI half differs on theme 2.64.0-pr-2602-fce2 with ProductSubscription 3.1000.0-pr-1-3aaa (B2B-store, Percent 5 plan on a configurable product): the configurable PDP shows the Purchase options group (One-time purchase / Subscribe & Save with 2 weeks / 1 month tiles) and the cards carry no price, strike-through or badge; the Price row follows the configured options ($1,000 -> $1,155 -> $1,145) and does not change with the purchase mode. Subscribe & Save + Add to cart sends CreateConfiguredLineItem, AddItem, then SetCartItemSubscription; /cart shows 'Subscribed · Every 2 weeks' and $1,145.00 -> $1,087.75 (5%)."
---
Theme 2.63.0-pr-2602, a PERCENT 5 plan covering a variation parent, one of its variations and a configurable product; Query.subscriptionOffers returns an offer for all three. Variation parent PDP (variations list, 'Variations in cart'): no purchase options. After adding the parent row, its /cart line shows an unticked 'Subscribe & Save Save 5%'; ticking it applies a 'Subscription discount' line promotion ($125 -> $118.75) and the order created a subscription on the parent productId at referencePrice 118.75. Configurable PDP, before and after picking an option: no purchase options. Its /cart line has no Subscribe & Save control. Calling Mutation.setCartItemSubscription on that configured line succeeded; /cart then showed the consent block and a 5% discount on the configured price ($280 -> $266), and the order created an Active subscription on the configurable product with referencePrice 266. The ProductSubscription type exposes no configuration fields, so whether renewals keep the chosen option cannot be read from xAPI.
