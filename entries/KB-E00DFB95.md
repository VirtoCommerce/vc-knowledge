---
id: KB-E00DFB95
subject: "Site Builder signed preview link: POST page-link rules"
plane: experiential
question: What does POST /api/site-builder/preview-auth/page-link require and return, and how long does the signed link work?
status: active
appliesTo:
  - axis: surface
    value: rest-api
anchors:
  - coordinate: /api/site-builder/preview-auth/page-link
evidence:
  - method: observation
    deployment: vcst_dev
    build: df954775c1ce388a
    conditions: SiteBuilder=3.1004.0-pr-16-faff
    at: 2026-12-08T20:54:38.945Z
    by: session:7b1d4a90
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: df954775c1ce388a
    conditions: SiteBuilder=3.1004.0-pr-16-faff
    at: 2026-12-08T20:55:07.864Z
    by: session:7b1d4a90
    who: ivan-kalachikov
    bodyHash: 445a7ef0b659
---
On the #16 build (unreleased PR): the caller needs builder:read in that store (per-store scoped; 403 without it, 401 anonymous); a missing body, storeId or pageId gives 400 and a page of another store 404; the answer is a 'preview.'-prefixed signed page id with expiresInSeconds 3600. Passed to builderPage it shows the draft for the same store only; a tampered, truncated or foreign-store id returns empty, and a link older than one hour returns empty.
