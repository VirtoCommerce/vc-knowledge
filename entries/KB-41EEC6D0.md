---
id: KB-41EEC6D0
subject: On the vc-frontend-next PR-29 build the storefront footer link grid is 3 columns from 640 to 1439 px and switches to 5 columns with a 76 px gap at 1440 px; no footer link is clipped at 1024-1439
plane: experiential
question: How does the storefront footer link grid (.app-footer__links) lay out between 1024 and 1440 px on vc-frontend-next after the footer-columns fix?
questions:
  - text: Are footer links still truncated at 1024 px on vc-frontend-next?
  - text: At which width does the vc-frontend-next footer switch to five columns?
  - text: Do footer column titles break mid-word at 1280 px on the Next storefront?
  - text: Do vc-frontend-next footer links have a title attribute?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
  - axis: viewport
    value: 1023-1920px
anchors:
  - coordinate: /catalog
evidence:
  - method: observation
    deployment: vcst_dev
    build: a6b2c9c108d36468
    conditions: platform=3.1101.0; theme=vc-frontend-next-3.4.0-pr-29-27f2-27f2d505; footer_link_blocks=4; user=guest
    at: 2026-12-01T08:49:08.704Z
    by: session:9561f47e
    who: ivan-kalachikov
    note: "distinct: KB-1414E0C7 records the pre-fix layout on the PR-28 build (5 columns from 1024 px, clipped links); this entry is the layout after the fix (PR-29 build: 3 columns up to 1439 px, 5 from 1440 px, nothing clipped) — a different build and a different behaviour, not a contradiction of the earlier observation."
---
Guest, home page and /catalog, B2B store with 4 footer link blocks (23 links). Measured in Chromium (getBoundingClientRect / computed style): 1023 px -> 3 tracks x 237.5 px, gap 24 px, links wrap; 1024 -> 3 x 201.7 px; 1279/1280 -> 3 x 286.7/287 px; 1439 -> 3 x 340 px; 1440 -> 5 x 153 px with a 76 px (4.75rem) column gap and 26 px row gap (--page-stack); 1920 -> 5 x 249 px. At every width 0 of 23 a.footer-link had scrollWidth > clientWidth and no column title broke inside a word; with 4 blocks the 4th sits alone on row 2 in column 1. Every a.footer-link carries title equal to its visible caption. Served CSS: `@media (min-width:1440px){.app-footer__links{grid-template-columns:repeat(5,minmax(0,1fr));gap:var(--page-stack,1.5rem) 4.75rem}}`; no lg (1024) 5-column rule. This replaces the pre-fix behaviour recorded on the PR-28 build (5 columns from 1024, clipped links).
