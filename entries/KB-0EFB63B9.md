---
id: KB-0EFB63B9
subject: /cart Recently browsed shows a 0.00 price for products that have no price in the selected currency
plane: experiential
question: What does the /cart Recently browsed carousel show for a product with no price in the selected currency?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=3.6.0-pr-62-39bb-39bb7b46; store=B2B-store; role=customer without organization
    defect: suspected
    at: 2026-12-28T11:36:36.755Z
    by: session:16049610
    who: ivan-kalachikov
---
Signed in with currency EUR, the /cart 'Recently browsed' carousel listed products that have no EUR price with '€0.00' (one as 'From €0.00' with a Customize link); their quantity steppers were disabled. In USD the same cards show normal prices.
