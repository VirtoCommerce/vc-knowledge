---
id: KB-22D9BE4B
subject: On vcst_dev with SiteBuilder 3.1004.0-alpha.16 and theme 2.64.0-alpha.2719 the designer preview reports 'This storefront does not support the new Site Builder designer' on every store, so Add section lists nothing and creating a template fails
plane: experiential
question: Why does the Site Builder designer say the storefront does not support the new designer, and what stops working then?
questions:
  - text: Why is the Add section list empty ('No sections match') in the designer?
  - text: Why does New template fail with 'The template couldn't be created'?
status: active
appliesTo:
  - axis: module
    value: sitebuilder
  - axis: surface
    value: admin-designer
anchors:
  - coordinate: /designer-preview
  - coordinate: /apps/admin-shell#/content/site-builder-designer/{pageId}
  - coordinate: GET /api/site-builder/template
evidence:
  - method: observation
    deployment: vcst_dev
    build: 0efa894ad7702c2d
    conditions: module:VirtoCommerce.SiteBuilder=3.1004.0-alpha.16; theme=2.64.0-alpha.2719; role=admin
    at: 2026-12-04T22:56:26.154Z
    by: session:38061124
    who: ivan-kalachikov
---
B2B-store, Clothing and Electronics, admin, 2026-12-04: the frame loads {storefront}/designer-preview?ep=...&protocol=2 (200; storefront serves 2.64.0-alpha.2719) and the designer then shows 'This storefront does not support the new Site Builder designer.' (module source: shown only when the storefront's loaded message carries a protocol other than 2). The frame logs a 404 for /modules/$(VirtoCommerce.SalesRep)/plugins/vc-frontend/mf-manifest.json (unresolved placeholder). Consequences: Add section shows 'No sections match'; New template > Create shows 'The template couldn't be created.' with 'Theme changes are saved once the storefront preview has loaded: it names the schemas they are checked against.' (GET /api/site-builder/template?...templates/page.json&draft=true 404). Page tree, Not found badges, Discard dialog and Version history still work.
