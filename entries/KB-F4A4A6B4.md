---
id: KB-F4A4A6B4
subject: The storefront orders list cannot be sorted by status; only number, date and total are sortable
plane: experiential
question: "/account/orders page: can the orders table be sorted by clicking the Status column header?"
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/orders
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: platform=3.1120.0; theme=3.6.0-pr-62-39bb-39bb7b46
    at: 2026-12-28T11:41:24.543Z
    by: session:16049610
    who: ivan-kalachikov
---
On /account/orders of theme 3.6.0 (the merge of vc-frontend 2.65 and 2.66) the Status column header is not clickable. Order number, date and total can be sorted; statuses have their own filter chips above the list. In source, shared/account/components/orders.vue builds this column list, while the older orders-table.vue, no longer used on the page, still marks status sortable. The previous theme 3.5.0 used orders-table.vue and did sort by status.
