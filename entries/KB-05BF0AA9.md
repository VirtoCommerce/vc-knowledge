---
id: KB-05BF0AA9
subject: changeCartConfiguredItem rejects an unknown sectionId through validationErrors (CONFIGURATION_SECTION_NOT_FOUND + CONFIGURATION_SECTION_REQUIRED), but an unknown option productId throws an unhandled INVALID_OPERATION in errors[] with data null; the line is unchanged in both cases
plane: experiential
question: What does changeCartConfiguredItem return for an unknown sectionId, an unknown option productId, or an empty configurationSections list on a configured line with required sections?
questions:
  - text: "Does changeCartConfiguredItem with configurationSections: [] clear a configured line's required sections?"
  - text: Is an invalid sectionId in changeCartConfiguredItem reported in GraphQL errors or in cart validationErrors?
  - text: Why does changeCartConfiguredItem return Product with id not found as an exception?
status: active
appliesTo:
  - axis: surface
    value: xapi
anchors:
  - coordinate: Mutation.changeCartConfiguredItem
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.65.0-pr-2780; role=personal buyer (no organization)
    at: 2026-12-17T17:20:39.267Z
    by: session:ca2dd75d
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.66.0-pr-2780-8da7f2bf; module:VirtoCommerce.XCart=3.1052.0-pr-162
    at: 2026-12-18T12:43:06.006Z
    by: session:ca2dd75d
    bodyHash: 47eceba114c7
    who: ivan-kalachikov
    note: "Minimal command (storeId, userId, lineItemId, configurationSections: []) on a laptop line with two required sections: HTTP 200, errors[] empty, validationErrors [CONFIGURATION_SECTION_REQUIRED], both configurationItems kept in the response and in a follow-up cart query."
  - method: observation
    deployment: vcst_qa
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764; role=personal buyer (no organization)
    at: 2026-12-24T04:01:52.140Z
    by: session:f6ace894
    bodyHash: 47eceba114c7
    note: "Configurable hat line (required Color section), explicit cartId+currencyCode USD: (1) sectionId 0000 + productId any-id -> HTTP 200, errors[0] INVALID_OPERATION with System.InvalidOperationException stack trace; (2) sectionId 0000 + real option product -> validationErrors CONFIGURATION_SECTION_REQUIRED + CONFIGURATION_SECTION_NOT_FOUND; (3) [] -> CONFIGURATION_SECTION_REQUIRED. Line unchanged in all three. Without cartId/currencyCode the configuration mutations resolved the buyer's EUR default cart instead of the USD cart where the line lives (CONFIGURED_LINE_ITEM_NOT_FOUND)."
---
Personal buyer, configured line of a configurable laptop with two required Product sections (RAM, Storage) in the default cart. (1) changeCartConfiguredItem with configurationSections [{sectionId: 00000000-0000-0000-0000-000000000000, type: Product, option: {productId: "any-id", quantity: 1}}]: HTTP 200, data.changeCartConfiguredItem null, errors[0].extensions.code INVALID_OPERATION, details = System.InvalidOperationException "Product with id any-id not found" thrown from XCart CreateConfiguredLineItemHandler (unhandled, stack trace in the response). (2) Same sectionId 0000… with a real option productId of the laptop: HTTP 200, no errors, validationErrors [CONFIGURATION_SECTION_REQUIRED "Required sections are missing", CONFIGURATION_SECTION_NOT_FOUND "Configuration section with ID … not found"]. (3) configurationSections []: HTTP 200, no errors, validationErrors [CONFIGURATION_SECTION_REQUIRED]. In all three the line keeps both original configurationItems (follow-up cart query and the storefront /cart Components list agree). So the section check reports through validationErrors, while an unknown option product escapes as an unhandled exception — unlike addItem, which reports an unknown product as CART_PRODUCT_UNAVAILABLE. Note: the old selection `errors { code description }` on CartType no longer exists (400 FIELDS_ON_CORRECT_TYPE), and ConfigurationSectionInput takes `option`, not `value`.
