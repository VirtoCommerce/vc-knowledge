---
id: KB-F08EDA57
subject: On a PDP with customer reviews that carry images, the review thumbnails request /api/files/{id}_sm and get 404 while the review text renders
plane: experiential
question: Do customer-review image thumbnails load on the product page?
status: active
appliesTo:
  - axis: component
    value: customer-reviews
  - axis: page
    value: product-detail
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: GET /api/files/{id}
evidence:
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store; role=anonymous
    defect: suspected
    at: 2026-12-09T20:11:10.888Z
    by: session:f2cbfdc9
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728; store=B2B-store; role=signed-in personal buyer
    at: 2026-12-09T20:50:27.160Z
    by: session:f2cbfdc9
    bodyHash: b3931954e917
    who: Lenajava1
    note: "Re-seen signed in (personal buyer) on the Canon Imageclass MF232W PDP: 4 review thumbnails GET /api/files/{id}_sm -> 404; reviews text renders; no JS exception."
---
Guest on a simple product PDP that has customer reviews with attached images (B2B-store, USD): the reviews block rendered, but each review image thumbnail requested GET /api/files/{id}_sm and the server answered 404 (4 of 4 thumbnails), so the thumbnails show as broken images. No console exception, the GraphQL calls are 200. Whether the thumbnail size variant was never generated or the URL pattern is wrong was not determined.
