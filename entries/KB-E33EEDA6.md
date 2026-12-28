---
id: KB-E33EEDA6
subject: On vc-frontend-next 3.5.0 at 1440 a search with zero results re-sends SearchProducts in an endless loop (first=20 and first=16 alternating, ~7 per second) and USD never leaves the skeleton state
plane: experiential
question: What happens on /search when the query returns no products on vc-frontend-next at desktop width?
questions:
  - text: Does a zero-result search show an empty state on vc-frontend-next?
  - text: Why does /search keep sending SearchProducts requests?
  - text: Does the catalog page size 16/20 oscillate when there are no results?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
  - axis: viewport
    value: desktop
anchors:
  - coordinate: /search
  - coordinate: Query.products
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd (vc-frontend-next); platform=3.1112.0; store=B2B-store; viewport=1440x900
    defect: suspected
    at: 2026-12-14T11:22:14.125Z
    by: session:c66a22dd
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: theme=3.5.0-pr-55-e04d-e04d5986; store=B2B-store; role=guest; browser=firefox; viewport=1440x900,1280x900,1920x1080,375x812
    at: 2026-12-14T14:06:20.928Z
    by: session:c66a22dd
    bodyHash: 14c71282c471
    defect: suspected
    who: ivan-kalachikov
    note: "Held on the redeployed build, as guest in Firefox: /search?q=zzqxnotfound at 1440 sent 40 SearchProducts in 8 s (first 20/16), at 1280 30 in 8 s (first 18/16); at 1920 and 375 zero repeats and the empty state stays. Mechanism measured: in the empty search-only state isSidebarVisible is false (the 280px rail disappears), so the listing is 1312px wide (1440) vs 1006px while loading, 1152 vs 846 at 1280 - the column count, hence the row-aligned page size, flips with fetchingProducts and each flip refetches. A zero result reached by a filter (category /printers with Purchased before on) keeps the rail and does not loop. Present on vc-frontend-next dev since commit 28e19e949 (PR #2502); upstream vc-frontend 2.63/2.64 use a fixed page size."
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=3.6.0-pr-62-39bb-39bb7b46; store=B2B-store; role=customer; browser=chromium; viewport=1440x900
    at: 2026-12-28T11:06:37.307Z
    by: session:16049610
    bodyHash: 14c71282c471
    who: ivan-kalachikov
    contradicts: true
    note: On the 3.6.0 build with upstream 2.66 merged, /search?q=zzqqxxnothing at 1440 in USD sent one SearchProducts in about 8 s and showed the empty state; the endless re-send did not happen. Checked at 1440 only.
---
vcst_dev, theme 3.5.0-pr-55 (Next), Chromium 1440x900, signed-in buyer. /search?q=zzqqxxnothing (and q=xerox in EUR, where those items have no EUR price): Query.products (operation SearchProducts, filter 'category.subtree:<id> price.<CUR>:(0 TO) inStock_variations:true') returns totalCount 0 with no errors, and is re-sent continuously: 42-45 requests per 6-8 s, variables identical except first alternating 20/16. In USD the page stays on product skeletons with 'Your search for ... returned the following' and never shows the empty state; in EUR it showed 'Sorry, your search ... didn't return any results' while the loop continued. A search with results (q=printer, q=xerox USD) sends no repeat. Source: category.vue itemsPerPage = getRowAlignedPageSize(gridColumns, 16) from useCatalogGridColumns (listing width -> 4 cols=16, 5 cols=20), refetching when the page size changes.
