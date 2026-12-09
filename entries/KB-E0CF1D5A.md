---
id: KB-E0CF1D5A
subject: On a storefront category listing, a term-facet value's count equals the result total after that value is applied
plane: experiential
question: Does the count shown next to a facet value on a storefront category or search listing match the number of results after applying that value?
questions:
  - text: After clicking a Brand facet value with count N on a category page, does the heading show N results?
  - text: Do facet counts on /search agree with the filtered totalCount?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /search
  - coordinate: Query.products
evidence:
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728; store=B2B-store; filter=Show in stock (default on)
    at: 2026-12-09T20:05:13.260Z
    by: session:f2cbfdc9
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728; store=B2B-store; browser=chromium
    at: 2026-12-09T20:19:40.176Z
    by: session:f2cbfdc9
    bodyHash: ddce47ff567b
    who: Lenajava1
    note: "/printers signed-in personal buyer: Brand HP showed 6 -> 6 results; then Color White showed 2 -> 2 results (two facets AND-combined)."
---
Anonymous-free B2B buyer on vcst, default Show in stock filter on. /printers (20 results): Brand HP showed 6; clicking it set facets=BRAND:HP, the heading showed 6 results and 6 cards rendered. /search?q=kitchen (109): Brand alloet showed 7 -> 7 results. /search?q=laptop (129): Brand CHUWI 7 -> 7 results. /search?q=hoodie: Color Black 1 -> 1 result. So the facet count is computed under the same active filters (including in-stock) as the listing and equals the post-filter total.
