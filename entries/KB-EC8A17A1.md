---
id: KB-EC8A17A1
subject: A guest cart whose combined quantity with the account cart reaches a tier threshold merges into one line priced at the tier unit price for every unit
plane: experiential
question: When a guest cart and an account cart each hold a quantity of a tier-priced product below its tier threshold and the merged sum reaches it, what unit price and line total does /cart show?
concepts:
  - id: cart
status: active
appliesTo:
  - axis: feature
    value: tier-pricing
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
  - coordinate: Mutation.mergeCart
evidence:
  - method: observation
    deployment: vcst_qa
    build: a4c1e489d2208b6b
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; module:VirtoCommerce.XCart=3.1050.0-pr-152-7908; store=B2B-store
    at: 2026-12-09T15:11:37.501Z
    by: session:6411e93b
    who: Lenajava1
---
Personal customer, B2B-store, tier fixture (list price for 1-9 units, lower sale price from 10 units; the PDP shows only the list price). Account cart held 6 units (line unit price = list price, Total = 6 x list); signed out; as guest added 6 more; signed in (storefront sends Mutation.mergeCart). /cart then showed ONE line of 12 units at the tier unit price with the list price struck through beside it, line Total = 12 x tier price; ORDER SUMMARY Subtotal was 12 x list price with the saving as its Discount line, so Subtotal - Discount = the line Total. Not two lines, not 6 x list + 6 x tier.
