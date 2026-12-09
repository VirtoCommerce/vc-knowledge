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
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; module:VirtoCommerce.FileExperienceApi=3.1010.0; module:VirtoCommerce.CustomerReviews=3.1014.0; module:VirtoCommerce.ImageTools=3.1012.0; store=B2B-store; role=anonymous; setting:theme.image_thumbnails_enabled=true; setting:theme.image_thumbnails_original_fallback_enabled=true
    at: 2026-12-09T22:19:26.590Z
    by: session:f2cbfdc9
    bodyHash: b3931954e917
    defect: suspected
    who: Lenajava1
    note: "Re-seen by anonymous HTTP (no browser): 4 distinct review image files, GET /api/files/{id} 200 x12, GET /api/files/{id}_sm (and _md, _lg) 404 x36. Cause established: the storefront review card renders each image via VcImage size-suffix=\"sm\"; with thumbnails enabled it appends _sm to the extension-less /api/files/{id}, an id the file API (GET api/files/{id}, exact-id lookup) can never resolve, and no module generates size variants for uploaded files. Owning layer is the storefront (vc-frontend), not the backend. Not data drift: a real storefront upload (scope review-images) gets the same /api/files/{id} URL. Caveat on this entry's body: with image_thumbnails_original_fallback_enabled=true (deployed), VcImage falls back to the original after the 404, so the thumbnail likely shows the full-size image rather than a broken image — rendered state not verified in this pass."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store; role=anonymous; setting:theme.image_thumbnails_enabled=true; setting:theme.image_thumbnails_original_fallback_enabled=true
    at: 2026-12-09T22:53:53.459Z
    by: session:f2cbfdc9
    bodyHash: b3931954e917
    who: Lenajava1
    contradicts: true
    note: "Rendered state observed live (anonymous, MF232W PDP): the 4 review images each request GET /api/files/{id}_sm -> 404 and then GET /api/files/{id} -> 200; all 10 review img elements end on the original URL, complete=true, naturalWidth 546-1500 (none 0), each drawn as a real picture in a 70x70 tile. So the thumbnails do NOT show as broken images; the theme falls back to the original (full-size 35 KB-1.47 MB loaded into the small tile). The 404 on _sm and its cause stand; only the \"broken images\" part of the body does not hold."
---
Guest on a simple product PDP that has customer reviews with attached images (B2B-store, USD): the reviews block rendered, but each review image thumbnail requested GET /api/files/{id}_sm and the server answered 404 (4 of 4 thumbnails), so the thumbnails show as broken images. No console exception, the GraphQL calls are 200. Whether the thumbnail size variant was never generated or the URL pattern is wrong was not determined.
