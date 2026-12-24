---
id: KB-7D877EBE
subject: /account/orders Start-only date filter sends an open-ended createddate range with no upper bound, and End-only sends none for the lower
plane: experiential
question: What GetOrders filter does /account/orders send when only the Start date is applied in the Filters popover?
status: active
appliesTo:
  - axis: feature
    value: orders-date-filter
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/orders
  - coordinate: Query.orders
evidence:
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: theme=2.61.0-alpha.2605; platform=3.1090.0; browser=firefox-utc+2
    at: 2026-10-28T10:54:22.189Z
    by: session:7e8ea7fb
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    conditions: theme=2.64.0-alpha.2728; browser=firefox; browser-tz=UTC+3
    at: 2026-12-10T10:15:50.259Z
    by: session:94834e38
    bodyHash: 69a44ba25370
    note: "2026-12-10 UTC+3: Start-only 12/10/2026 -> createddate:[\"2026-12-09T21:00:00.000Z\" TO], chip 'Start: 12/10/2026' only; End-only 12/01/2026 -> createddate:[TO \"2026-12-01T20:59:59.999Z\"], chip 'End: 12/1/2026' only; Start=End 12/10/2026 -> both local-day bounds."
  - method: observation
    deployment: vcst_qa
    build: 8d1ef76060792825
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764
    at: 2026-12-24T06:53:49.429Z
    by: session:f6ace894
    bodyHash: 69a44ba25370
    note: "Theme 2.66 at UTC+3: Start-only sent createddate:[\"2026-11-25T21:00:00.000Z\" TO], End-only createddate:[TO \"2026-12-09T20:59:59.999Z\"]."
---
On vcst_qa (theme 2.61.0-alpha.2605, browser UTC+2) applying only Start 10/13/2026 (End empty) on /account/orders fired GetOrders with filter createddate:["2026-10-12T22:00:00.000Z" TO] (open lower bound, nothing after TO). Start==End 10/13/2026 sent createddate:["2026-10-12T22:00:00.000Z" TO "2026-10-13T21:59:59.999Z"], i.e. local-day inclusive bounds converted to UTC. Chips shown: 'Start: 10/13/2026' only.
