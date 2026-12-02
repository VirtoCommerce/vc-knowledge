---
id: KB-E886BAE6
subject: "addItem of a configurable product with an option product that is not in the section is not added: HTTP 200, no errors, itemsCount 0, validationErrors CONFIGURATION_SECTION_REQUIRED"
plane: experiential
question: What does addItem return when configurationSections names an option product that the configurable product's section does not offer?
questions:
  - text: Why does addItem of a configured product return an empty cart without errors?
  - text: How is a missing required configuration section reported by addItem?
status: active
appliesTo:
  - axis: surface
    value: xapi
anchors:
  - coordinate: Mutation.addItem
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 5d3b40b05442331e
    conditions: platform=3.1107.0; module:VirtoCommerce.XCart=3.1049.0-pr-157-f22c
    at: 2026-12-02T14:58:46.452Z
    by: session:eeaf30f6
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_qa1
    build: 5d3b40b05442331e
    conditions: platform=3.1107.0; module:VirtoCommerce.XCart=3.1049.0-pr-157-f22c
    at: 2026-12-02T15:43:51.686Z
    by: session:eeaf30f6
    bodyHash: 3b26370608a2
    who: kutasinaelena
    contradicts: true
    note: "Author's correction: the error code in this entry is wrong for the case it describes. Re-probed 2026-12-02 in a named test cart: addItem with a RAM-section option whose productId is a product NOT offered by that section (a same-named leftover product) returns HTTP 200, errors [], itemsCount 0, and validationErrors [CONFIGURATION_SECTION_PRODUCT_UNAVAILABLE \"Product with ID <id> does not belong to the section <sectionId>\"], not CONFIGURATION_SECTION_REQUIRED. CONFIGURATION_SECTION_REQUIRED (\"Required sections are missing\") comes only when a required section is omitted, or when configurationSections is empty. The original observation behind this entry was in fact a call with no sections, because my productConfiguration read had failed. The silent-no-op shape (200, no errors, no line, reason only in validationErrors) holds for both."
---
addItem for a configurable laptop with two required Product sections (RAM, Storage), where the RAM option's productId was a product that is not one of the section's options (a same-named leftover product), returned HTTP 200 with an empty GraphQL errors array, the cart with itemsCount 0 and items [], and validationErrors [{errorCode: CONFIGURATION_SECTION_REQUIRED, errorMessage: "Required sections are missing"}]. The invalid option is treated as the section not being filled. With option ids taken from productConfiguration the same call added one line. A client that does not select validationErrors sees a silent no-op.
