---
id: KB-CF916C2C
subject: Switching the storefront header currency re-prices the whole cart; a mixed-currency cart ("Products in {code}" group on /cart) is only reachable via xAPI addItem with itemCurrencyCode
plane: experiential
question: How do I get a cart line in another currency so /cart shows a "Products in EUR" group?
questions:
  - text: Does changing currency in the storefront header convert existing cart lines?
  - text: Can a USD cart hold an EUR line item?
  - text: How to test the other-currency group on the cart page
status: active
appliesTo:
  - axis: currency
    value: usd
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
  - axis: user
    value: anonymous
anchors:
  - coordinate: /cart
  - coordinate: Mutation.addItem
evidence:
  - method: observation
    deployment: vcst_qa
    build: 01d892bf697c7bac
    conditions: theme=2.62.0-pr-2640-a053-a053ca3c; store=B2B-store
    at: 2026-11-09T11:49:41.226Z
    by: session:a835884e
    who: Aleksandra-Mitricheva
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: platform=3.1101.0; theme=2.63.0-alpha.2681; store=B2B-store; browser=edge
    at: 2026-11-26T01:20:58.834Z
    by: session:779b94fc
    bodyHash: 4688e37c2b74
    who: kutasinaelena
    note: "Signed-in personal customer, theme 2.63.0-alpha.2681: USD cart switched to EUR re-priced every line in place (single vendor group, no 'Products in EUR' group): AGENT-TEST-MultiCurrency-Fixture $24.99 -> EUR22.49; lines with no EUR price (Dos Equis, Desperados, ALCE0128) showed EUR0.00, stepper disabled, 'The product is no longer available for purchase', excluded from subtotal."
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; store=B2B-store; browser=chromium; role=signed-in B2B buyer
    at: 2026-12-08T16:24:07.670Z
    by: session:ef677d4e
    bodyHash: 4688e37c2b74
    who: Lenajava1
    note: "2026-12-08 via the new Preferences pill (unmerged PR build), signed in: USD cart with QA-MULTICUR-001 + 7PLSH835 -> EUR re-priced every line in place (QA-MULTICUR-001 $24.99 -> EUR22.49; 7PLSH835 has no EUR price -> EUR0.00 'no longer available'), one ChangeCartCurrency then a full page reload."
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; browser=chrome; role=signed-in personal buyer
    at: 2026-12-08T17:36:34.542Z
    by: session:ef677d4e
    bodyHash: 4688e37c2b74
    who: Lenajava1
    note: "Chrome, personal buyer, Preferences pill on /cart: one ChangeCartCurrency then a page reload; QA-MULTICUR-001 $24.99 -> EUR22.49, a USD-only line EUR0.00 'no longer available'; USD pick restores. The shipping address selection is also cleared by the EUR pick."
---
Anonymous, B2B-store, theme 2.62.0. With a USD cart, switching the header currency to EUR re-prices every line in EUR (no separate group); adding a product while in EUR and switching back to USD turns it into a USD line too, so the UI alone never produces a mixed-currency cart. Sending xAPI Mutation.addItem on the same anonymous USD cart (storeId, userId, currencyCode USD) with itemCurrencyCode "EUR" creates a line whose LineItemType.currencyCode is EUR while cart.currency stays USD; /cart then renders it in a separate "Products in EUR" section after the vendor groups, with its own select-all and an EUR subtotal. The product's own min/max quantity still applies (Epson WorkForce WF-3640 needed qty 11; qty 1 returned PRODUCT_MIN_MAX_QTY and no line).
