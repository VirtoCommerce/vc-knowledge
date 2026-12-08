---
id: KB-B047DABC
subject: "builderPage on file pages: which ids are read"
plane: experiential
question: Which file page ids does Query.builderPage read on a store whose VirtoPages.Enable is unset?
status: active
appliesTo:
  - axis: surface
    value: graphql
anchors:
  - coordinate: Query.builderPage
evidence:
  - method: observation
    deployment: vcst_dev
    build: df954775c1ce388a
    conditions: SiteBuilder=3.1004.0-pr-16-faff; setting:VirtoPages.Enable=unset
    at: 2026-12-08T20:55:13.328Z
    by: session:7b1d4a90
    who: ivan-kalachikov
---
On the #16 build (unreleased PR): only files of the request's store in the pages or blogs folders; any id that is URL-encoded, uses .. traversal, a backslash, a colon, a trailing dot or space, or an empty segment returns empty; a -draft file is served only to a signed preview link or a caller with builder:read in the store. With VirtoPages.Enable=true no file is read at all. A malformed id returns empty, not a FORMAT error.
