---
id: KB-FC8C8D8E
subject: On a configurable PDP the Total price container has no aria-live/aria-atomic; a price change after an option click produces no live-region mutation
plane: experiential
question: Is the configurable product PDP price change announced to screen readers (aria-live) when an option tile is selected?
status: active
appliesTo:
  - axis: product-type
    value: configurable
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /products-with-options/cfg-parents/agent-test-cfg-032
  - coordinate: Query.productConfiguration
evidence:
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.66.0-pr-2780-8da7-8da7f2bf; store=B2B-store; role=customer
    defect: suspected
    at: 2026-12-18T14:28:55.629Z
    by: session:ca2dd75d
    who: ivan-kalachikov
---
Bike-Flat configurable PDP, desktop, signed-in buyer, theme 2.66.0-pr-2780: clicking the Seat option changed Total from $350.00 to $365.00. The Total element and six ancestors carry no aria-live, role or aria-atomic. The only live regions on the page are the global Notifications section (aria-live=polite) and an empty role=status div. A MutationObserver on the document recorded 0 live-region content changes during the price change, so a screen reader is not told the new price. Option radios themselves are keyboard-operable (Space/Enter select, arrow keys move within the roving-tabindex radiogroup) and set aria-checked.
