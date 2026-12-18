---
id: KB-59CFE5FB
subject: Query.productConfiguration returns each option product's category-scoped Product property values under options[].product.properties with propertyType PRODUCT
plane: experiential
question: Does Query.productConfiguration return option.product.properties for a configurable section's option products, and what binding must the values have?
questions:
  - text: How do I give configurable option products properties the storefront can read?
  - text: Which property type do option product properties have in productConfiguration?
status: active
appliesTo:
  - axis: principal
    value: anonymous
  - axis: product-type
    value: configurable
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.productConfiguration
  - coordinate: POST /api/catalog/properties
  - coordinate: POST /api/catalog/products
evidence:
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: platform=3.1112.0; module:VirtoCommerce.XCart=3.1052.0-pr-162-792c; store=B2B-store; role=anonymous
    at: 2026-12-18T12:23:19.786Z
    by: session:ca2dd75d
    who: ivan-kalachikov
---
Created three ShortText properties of type Product scoped to the option products' own category (POST /api/catalog/properties with catalogId + categoryId, hidden false), then bound one value per property on each of 20 option products by property id (POST /api/catalog/products, read back via GET ?respGroup=Full). Anonymous Query.productConfiguration (B2B-store, USD, en-US) returned every option with product.properties holding exactly those three name/value pairs, propertyType PRODUCT, hidden false; option products without values (a second section's options) returned no properties. The option products were not linked into the store's virtual catalog — only the configurable parent was — and still resolved with their properties.
