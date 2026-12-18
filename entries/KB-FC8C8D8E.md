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
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.66.0-pr-2780-8da7f2bf; store=B2B-store; browser=firefox-151
    at: 2026-12-18T14:52:25.786Z
    by: session:ca2dd75d
    bodyHash: 9ae4673d4f74
    defect: suspected
    who: ivan-kalachikov
    note: "Re-observed on Firefox 151, desktop 1920: Seat click moved Total $350.00 -> $365.00 (price fetched by mutation CreateConfiguredLineItem); Total and every ancestor up to <main> carry no aria-live/role/aria-atomic; MutationObservers on all live regions (notifications-host aria-live=polite, hidden global loader role=status) recorded 0 mutations and no live region was inserted. Mobile 375: the sticky .floating-bar shows 'Price:' ($365.00 -> $364.00 after Pedals); its only live region is an <output> holding the 'Ready · all required options set' status, the price sits OUTSIDE that <output>, and the output did not mutate, so the mobile price change is not announced either."
---
Bike-Flat configurable PDP, desktop, signed-in buyer, theme 2.66.0-pr-2780: clicking the Seat option changed Total from $350.00 to $365.00. The Total element and six ancestors carry no aria-live, role or aria-atomic. The only live regions on the page are the global Notifications section (aria-live=polite) and an empty role=status div. A MutationObserver on the document recorded 0 live-region content changes during the price change, so a screen reader is not told the new price. Option radios themselves are keyboard-operable (Space/Enter select, arrow keys move within the roving-tabindex radiogroup) and set aria-checked.
