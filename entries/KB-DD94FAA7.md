---
id: KB-DD94FAA7
subject: B2B-store's published theme publication 20 on vcst_dev carries no palette and no styles in any culture's themeSnapshot content, so the storefront shows the pinned paprika colours and Inter/Geologica fonts
plane: experiential
question: Does the B2B-store published theme on vcst_dev publish a palette or style tokens to the storefront?
status: active
appliesTo:
  - axis: store
    value: b2b-store
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.themeSnapshot
  - coordinate: GET /api/site-builder/theme/status
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store
    at: 2026-12-14T11:17:05.989Z
    by: session:c66a22dd
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store
    at: 2026-12-14T12:22:05.801Z
    by: session:c66a22dd
    bodyHash: 4a38154fa180
    who: ivan-kalachikov
    note: Signed-in ThemeSnapshot (domain + permalink /) still answers publication 20 with header.content [], no palette/styles; storefront --color-primary-500 #e5451c, Inter/Geologica.
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: theme=3.5.0-pr-55-e04d-e04d5986; platform=3.1112.0; store=B2B-store; auth=guest
    at: 2026-12-14T14:11:36.434Z
    by: session:c66a22dd
    bodyHash: 4a38154fa180
    who: ivan-kalachikov
    note: "2026-12-14 14:09Z, guest, Query.themeSnapshot (domain + permalink catalog): publication 20, en-US, content keys without palette/styles; storefront --color-primary-500 #e5451c, body Inter, no #vc-theme-styles."
---
2026-12-14, anonymous Query.themeSnapshot(storeId B2B-store) for en-US, de-DE and fr-FR: publication 20 (published 2026-12-11), content keys assetsBaseUrl, brand ({}), catalogHash, cultureName, footer (content []), format, header (content []), menus, publication, publishedDate, rules, templates, theme - no palette, no palette_dark, no styles. GET /api/site-builder/theme/status: publication 20, no drafts. The storefront rendered --color-primary-500 #e5451c (bundled paprika), body Inter, headings Geologica. A test that needs a published palette/styles on this store must publish one first.
