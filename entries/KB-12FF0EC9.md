---
id: KB-12FF0EC9
subject: The orders page scrolls sideways by 4px at 375px width because of the status filter chips
plane: experiential
question: "/account/orders page at 375px phone width: is there horizontal sideways scroll from the orders filter chips?"
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: mobile
anchors:
  - coordinate: /account/orders
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: platform=3.1120.0; theme=3.6.0-pr-62-39bb-39bb7b46
    defect: suspected
    at: 2026-12-28T11:41:25.056Z
    by: session:16049610
    who: ivan-kalachikov
---
At a 375px viewport /account/orders measures 379px wide, so the page can be moved sideways by 4px. The chips row uses a negative side margin of 16px (-mx-4 in orders-filter-chips.vue) while the page gutter is 12px.
