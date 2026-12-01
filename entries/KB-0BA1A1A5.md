---
id: KB-0BA1A1A5
subject: POST /api/catalog/properties/validate-property-name checks only name uniqueness/type collisions, never the property-name format rule
plane: experiential
question: Does validate-property-name reject a property name with spaces or special characters?
questions:
  - text: Which property name rules does validate-property-name enforce?
  - text: Why does validate-property-name return isValid true for an invalid property name?
  - text: Where is the catalog property name regex enforced?
status: active
appliesTo:
  - axis: module
    value: catalog
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /api/catalog/properties/validate-property-name
  - coordinate: POST /api/catalog/properties
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: platform=3.1106.0; module:VirtoCommerce.Catalog=3.1055.0-alpha.2598
    at: 2026-12-01T11:45:16.392Z
    by: session:25a33e28
    who: kutasinaelena
    note: "distinct: KB-906E96A3 records the symptom (500 on save, isValid:true); this records the designed scope of validate-property-name (uniqueness only, by design) and where the format rule is enforced, which tells a reader the isValid:true is not itself the defect."
---
In vc-module-catalog (dev @ eed1f4455) the validate-property-name endpoint runs CategoryPropertyNameValidator, which has three rules only: global-property-name-type (same name, different value type across catalogs), duplicated-property (same name in the catalog/category) and inherited-duplicated-property. The format rule (regex ^\b[0-9a-z]+(_[0-9a-z]+)*\b$, case-insensitive, max 128) lives only in PropertyValidator and is applied by PropertyService.ValidateAndThrow on POST /api/catalog/properties. So validate-property-name returns isValid:true for names like 'Test @#!%', and the format is only enforced on save (as a 500 through ApiErrorWrappingMiddleware). The legacy Angular blade checked the regex client-side (propertyValidators.js) before calling validate-property-name. Live: on vcptcore (Catalog 3.1055.0-alpha.2598) validate-property-name answered isValid:true for three invalid names.
