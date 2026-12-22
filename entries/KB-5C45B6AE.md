---
id: KB-5C45B6AE
subject: Query.orders keyword matches line item product name and SKU, by word prefix, with the words allowed to be on different lines of one order
plane: experiential
question: Which order fields does the Query.orders keyword search match, and must all words be on one line?
status: active
appliesTo:
  - axis: module
    value: xorder
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.orders
  - coordinate: Query.organizationOrders
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: module:VirtoCommerce.XOrder=3.1022.0-pr-63-1a1f; module:VirtoCommerce.Orders=3.1028.0-alpha.1499; search=ElasticSearch8
    at: 2026-12-22T10:02:58.609Z
    by: session:5a92815b
    who: ivan-kalachikov
---
The keyword in the filter of Query.orders and Query.organizationOrders found orders by order number, customer name, company, purchase order number, payment number, line product name, line SKU and line comment. Every word must be in the order, but words may be on different lines. A word matches from its start (prefix), not from the middle. matchedLineItemIds returns the lines that hold all words, or, when no line does, the lines that hold any of them; it is empty without a keyword.
