---
id: KB-EDA2CC1B
subject: Site Builder grouped page PUT refuses a permalink conflict
plane: experiential
question: What does PUT /api/site-builder-pages/grouped do when a published page is moved onto another published page's permalink?
status: active
appliesTo:
  - axis: surface
    value: rest-api
anchors:
  - coordinate: /api/site-builder-pages/grouped
evidence:
  - method: observation
    deployment: vcst_dev
    build: df954775c1ce388a
    conditions: SiteBuilder=3.1004.0-pr-16-faff
    at: 2026-12-08T20:54:39.765Z
    by: session:7b1d4a90
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: df954775c1ce388a
    conditions: SiteBuilder=3.1004.0-pr-16-faff
    at: 2026-12-08T20:55:08.760Z
    by: session:7b1d4a90
    who: ivan-kalachikov
    bodyHash: d41d903b7be2
---
On the #16 build (unreleased PR): 409 with a plain-text message naming the conflicting page (no structured list); nothing is saved; ?dryRun=true gives the same 409; moving a page into the conflict by changing its language is refused too; a draft-only page is not checked (200). Swagger does not list 409.
