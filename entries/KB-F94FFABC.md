---
id: KB-F94FFABC
subject: On vcptcore_qa1 /account/saved-credit-cards shows 'You have not saved any credit cards yet' while Query.skyflowCards fails with "Error trying to resolve field 'skyflowCards'" — a resolver error and a genuinely empty list render the same
plane: experiential
question: What does /account/saved-credit-cards show on vcptcore_qa1 when the skyflowCards query fails?
status: active
appliesTo:
  - axis: payment
    value: skyflow
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/saved-credit-cards
  - coordinate: Query.skyflowCards
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: fc29324087e24d0f
    conditions: theme=2.65.0-alpha.2732; module:VirtoCommerce.Skyflow=3.1008.0; store=New-super
    at: 2026-12-14T21:12:47.752Z
    by: session:48833500
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=3.6.0-pr-62-39bb-39bb7b46; platform=3.1120.0
    at: 2026-12-28T11:14:16.331Z
    by: session:16049610
    bodyHash: 6f6d93acabbb
    who: ivan-kalachikov
    note: "Same here: skyflowCards answers NULL_REFERENCE while SkyflowPaymentMethod is inactive in the store, and the page says No saved cards yet."
---
Signed in as an org buyer on the vcptcore_qa1 storefront (store New-super, theme 2.65.0-alpha.2732), opened /account/saved-credit-cards from the account sidebar (USER > Saved credit cards). The page heading SAVED CREDIT CARDS shows 'You have not saved any credit cards yet'; the console at the same time logs ApolloError: Error trying to resolve field 'skyflowCards' from fetchSkyflowCards. So the empty state does not distinguish 'no cards' from 'the Skyflow card query failed'; an empty list on this page is not evidence that the buyer has no Skyflow cards. SkyflowPaymentMethod is active on B2B-store but inactive on New-super per POST /api/payment/search; whether that or missing Skyflow config causes the resolver error was not established.
