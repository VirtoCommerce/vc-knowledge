---
id: KB-F303BBA8
subject: "The /compare product list is kept across a storefront organization switch: the same entries are listed under the newly selected organization"
plane: experiential
question: Does the compare list on /compare persist after switching organization?
questions:
  - text: Is the product compare selection per organization or per browser?
  - text: What happens to compared products when a multi-org user switches organization?
status: active
appliesTo:
  - axis: feature
    value: product-compare
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /compare
  - coordinate: Query.products
evidence:
  - method: observation
    deployment: vcst_qa
    build: fcea7ce160c179b6
    conditions: theme=3.3.0-pr-23-7be3-7be3dfdd; browser=firefox
    at: 2026-11-16T13:20:03.773Z
    by: session:4cdfee7c
    who: Lenajava1
  - method: observation
    deployment: vcptcore_qa
    build: c2cbb357a76b771a
    conditions: platform=3.1099.0; theme=2.63.0-pr-2635-63a1; module:VirtoCommerce.ProductComparison=3.1000.0-pr-1-98d6; store=B2B-store
    at: 2026-11-19T06:43:09.982Z
    by: session:fcdb91ae
    bodyHash: a6bd54d43bae
    who: kutasinaelena
    contradicts: true
    contested: theme 2.63.0-pr-2635-63a1 vs 3.3.0-pr-23-7be3-7be3dfdd
    note: With the Product Comparison module installed, the compare list is kept on the server per user, store and organization (organization from the sign-in token). A contact in two organizations added 2 products in organization A; after switching to organization B, /compare, the header badge and Query.compareList were empty; after adding 1 product in B and switching back, A still held its 2 products and not B's. Clear all in A left B's list intact. The entry describes the pre-module, browser-stored list.
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f; store=B2B-store; browser=edge
    at: 2026-12-08T18:55:14.532Z
    by: session:ef677d4e
    bodyHash: a6bd54d43bae
    who: Lenajava1
    contradicts: true
    contested: theme 2.64.0-pr-2701-be3f vs 3.3.0-pr-23-7be3-7be3dfdd; browser edge vs firefox; virtocommerce.fileexperienceapi 3.1010.0 vs 3.1008.0; virtocommerce.marketingexperienceapi 3.1006.0 vs 3.1004.0; virtocommerce.profileexperienceapimodule 3.1030.0 vs 3.1024.0; virtocommerce.xapi 3.1035.0 vs 3.1031.0; …
    note: "Contact in two organizations, Edge, signed in by password. Under organization A added 2 products: /compare 2 columns, header badge 2, Query.compareList returned list id X with 2 items. Switched organization in the header Organizations panel (token organization_id changed): Query.compareList returned null, /compare showed '0 of 5 added' and the empty-state heading, no header badge. Added 1 product under B: its own list id Y (different from X). Back to A: exactly the 2 original products, same prices, badge 2, B's product absent. Clear all in A left B's list with its 1 product. The compare list is per organization of the token, not per browser profile."
---
Signed in as a contact belonging to two organizations (Firefox 1280px, theme 3.3.0-pr-23). Added two products to compare under organization A, opened /compare (2 columns), switched to organization B in the header organization switcher, reopened /compare: the same 2 entries were listed with their prices re-fetched (the products query bearer token carried the new organization_id claim; no organizationId variable is sent). Switching back to A showed the same list. The list is per browser profile, not per organization. The two products had equal prices in both organizations, so whether the price cells re-price per organization was not decidable from this data.
