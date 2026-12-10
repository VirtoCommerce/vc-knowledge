---
id: KB-0EABB292
subject: On /cart each line's 'In stock' chip renders an inline svg with id="icon", so the page holds duplicate ids (one per cart line)
plane: experiential
question: Are element ids unique on the storefront /cart page?
questions:
  - text: Does the cart page have duplicate id attributes?
  - text: Why does the unique-id check fail on /cart?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    conditions: theme=2.64.0-alpha.2728
    defect: suspected
    at: 2026-12-09T23:09:47.254Z
    by: session:94834e38
---
With two or more lines in the cart, each line's 'In stock' VcChip contains span.vc-icon with an inline <svg id="icon">. The id repeats once per line, so the check that every id on /cart is unique fails. The checkbox accessible names (VCST-6374) are correct. Seen as an anonymous shopper with 2-3 lines, USD and EUR groups.
