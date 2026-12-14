---
id: KB-3B8D5DAF
subject: On vc-frontend-next 3.5.0 the header search dropdown has a fixed 860 px min-width anchored at the search input, so at 1024-1114 px viewports it runs past the right edge and the document scrolls horizontally
plane: experiential
question: Does the vc-frontend-next header search dropdown fit the viewport at 1024 px?
questions:
  - text: Why does the storefront page scroll horizontally when the header search is focused at 1024 px?
  - text: How wide is the search suggestions dropdown on the vc-frontend-next soft header?
concepts:
  - id: catalog
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
  - axis: viewport
    value: desktop
anchors:
  - coordinate: /loyalty-catalog
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store; role=guest; browser=firefox
    defect: suspected
    at: 2026-12-14T11:19:02.922Z
    by: session:c66a22dd
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: theme=3.5.0-pr-55-e04d-e04d5986; store=B2B-store; role=guest; browser=edge; route=/catalog
    at: 2026-12-14T14:16:12.540Z
    by: session:c66a22dd
    bodyHash: 681f37a5575a
    defect: suspected
    who: ivan-kalachikov
    note: "Re-observed on the redeployed build in Edge with query 'printer': dropdown 255-1115 (860 px) at 1024/1100/1180/1280; scrollWidth 1115 at 1024 and 1100, equal to innerWidth at 1180 and 1280. Rule in source: search-bar.vue '&__dropdown' min-w-[860px] max-w-[100vw]; same rule on vc-frontend-next dev and upstream vc-frontend 2.64.0 (introduced upstream in #2072), so not new in the 2.64.0 merge PR."
---
Guest, B2B-store, Firefox, theme 3.5.0-pr-55 (Next, soft design, desktop plate shown from 1024 px). Focusing the header search or typing any query (empty 'Start typing to search', 'printer' with results, a 100-character phrase with 'Nothing was found') opens .search-bar__dropdown with computed min-width 860px / max-width 1024px, position absolute, left edge at the input (x 255 unpinned, 214 pinned). At 1024 and 1100 px the dropdown spans 255-1115, document.documentElement.scrollWidth becomes 1115 and the right part of the panel is cut by the viewport edge; at 1280 and 1440 it fits. Breaks BL-UI-004 (no horizontal document scroll).
