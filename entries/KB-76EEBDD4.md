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
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: platform=3.1106.0; module:VirtoCommerce.Customer=3.1035.0; admin=vc-shell 2.13.0
    at: 2026-12-01T12:05:37.141Z
    by: session:25a33e28
    bodyHash: ab2d00c620b3
    defect: suspected
    who: kutasinaelena
    note: "Re-observed 3/3 per value on a fresh Contact Integer property. More: JSON 2.5 -> stored 2 (round half to even, Convert.ToInt32); string \"3.5\" -> null like \"abc\"; 2147483648 -> HTTP 500 {\"message\":\"Value was either too large or too small for an Int32.\"}, value unchanged. Source at vc-platform 3.1106.0: DynamicPropertyObjectValueEntity.SetValue uses value.ToNullable<int>() (Convert.ChangeType for numbers; string overload swallows the parse exception and returns null). The Admin part (typed '.' dropped, so 3.5 -> 35; pasted 3.5 -> 3) matches the documented VcInput type=integer behaviour ('blocks decimal points and non-digit keys; emits truncated integers'), so the suspected defect is the REST/platform conversion, not the Admin input."
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: platform=3.1106.0; module:VirtoCommerce.Customer=3.1035.0; module:VirtoCommerce.AdminShell=3.1101.0
    at: 2026-12-01T13:04:39.448Z
    by: session:25a33e28
    bodyHash: ab2d00c620b3
    who: kutasinaelena
    note: "REG-2026-12-01-1246 PLAT-070 re-observed: value with valueType Integer 3.5 -> 204 stored 4, 'abc' -> 204 stored null; Admin typed 3.5 -> 35 saved. Variant: a value sent WITHOUT valueType (property valueType as GET returns it, 'Undefined') -> 3.5 = HTTP 500 \"Unable to cast object of type 'System.Double' to type 'System.String'\", and 'abc' = 204 with 'abc' read back on the Integer property. Admin shows a null Integer value as 0."
---
Created a Contact Integer dynamic property in the vc-shell Admin and a disposable contact. Admin contact > Dynamic properties: the Integer input ignores letters, but typing '3.5' (from empty) shows '35' with no validation message; Save sends PUT /api/members -> 204 and GET returns 35. REST PUT /api/members with values 42 / 3.5 / 'abc' -> 204 every time; stored 42 / 4 (rounded) / null (the previous value is wiped). No 400 is returned for a non-integer value.
