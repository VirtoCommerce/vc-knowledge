---
id: KB-76EEBDD4
subject: "An Integer member dynamic property is not validated: REST rounds 3.5 to 4 and stores null for 'abc' (both 204), and the vc-shell Admin input turns typed 3.5 into 35"
plane: experiential
question: What happens when a non-integer value is saved to an Integer dynamic property on a member (PUT /api/members, Admin contact widget)?
questions:
  - text: Does PUT /api/members reject a decimal value for an Integer dynamic property?
  - text: Is a text value for an Integer dynamic property rejected with 400?
  - text: Why did an Integer dynamic property value become 35 after typing 3.5 in Admin?
status: active
appliesTo:
  - axis: feature
    value: dynamic-properties
  - axis: surface
    value: admin-spa
  - axis: surface
    value: platform-rest
anchors:
  - coordinate: PUT /api/members
  - coordinate: /customers/customer-contact
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: platform=3.1106.0; module:VirtoCommerce.Customer=3.1035.0; admin=vc-shell 2.13.0
    defect: suspected
    at: 2026-12-01T11:10:30.218Z
    by: session:25a33e28
    who: kutasinaelena
    note: "distinct: About the Integer value type (decimal/text coercion, rounding, null wipe), not the ShortText 512-char length limit that KB-C804D647 covers."
---
Created a Contact Integer dynamic property in the vc-shell Admin and a disposable contact. Admin contact > Dynamic properties: the Integer input ignores letters, but typing '3.5' (from empty) shows '35' with no validation message; Save sends PUT /api/members -> 204 and GET returns 35. REST PUT /api/members with values 42 / 3.5 / 'abc' -> 204 every time; stored 42 / 4 (rounded) / null (the previous value is wiped). No 400 is returned for a non-integer value.
