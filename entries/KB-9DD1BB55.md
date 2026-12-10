---
id: KB-9DD1BB55
subject: vc-frontend 2.63.0 shows catalog and cart line prices WITHOUT tax (tax only as a separate Order summary row) and shows no tier/volume table on the PDP
plane: experiential
question: Does the vc-frontend storefront show product and cart line prices with or without tax, and does the PDP show tier prices?
questions:
  - text: Are storefront PDP prices tax-inclusive?
  - text: Where does the shopper see tax on the cart page?
  - text: Does the PDP render a volume pricing table for tier prices?
  - text: Does the cart show a notice when a tier price kicks in?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend
anchors:
  - coordinate: /cart
  - coordinate: Query.product
  - coordinate: Query.cart
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 60e8119339f19e7c
    conditions: theme=2.63.0; store=B2B-store; tax=FixedRate 21%
    at: 2026-12-01T21:07:33.654Z
    by: session:eeaf30f6
    who: kutasinaelena
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    at: 2026-12-09T22:36:31.793Z
    by: session:94834e38
    bodyHash: a1c4df479265
    note: "B2B-store, signed-in org member: the tier fixture PDP (QA-TIER-001) renders only a single Price row and a quantity stepper, no tier/volume table."
---
B2B-store, signed-in buyer, USD, store with a FixedRate 21% tax. PDP shows sale price excl. tax with the list price crossed out and a -N% badge (product A: $12.55 / $6.52; promo product B: $49.95 / $44.96, -10%). The PDP product query (Query.product) does not request tierPrices and no tier table is rendered; the tier applies only in the cart (qty 5 -> unit $6.37, line $31.85) with no notice. /cart lines show unit and line totals excl. tax; a promotion discount is shown as the crossed-out list line total under the discounted line total (B x2: $89.91 over $99.90) while 'Price per item' stays at the list $49.95. Order summary: Subtotal (list-based, pre-discount), Discount, Tax (+ separate row), Shipping, Total.
