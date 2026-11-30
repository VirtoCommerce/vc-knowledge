---
id: KB-B3FFE88B
subject: On vc-frontend-next 3.4.0-pr-28 the Builder.io-composed category /alcoholic-drinks shows a 'Sort by' dropdown with 7 sorts and facet dropdowns instead of the theme's Sort radiogroup and filter switches
plane: experiential
question: Does every vc-frontend-next category page show the same listing toolbar (Sort radiogroup, Purchased before / In stock / Available at branches switches)?
questions:
  - text: Why does /alcoholic-drinks have a different sort control than /accessories on vc-frontend-next?
  - text: Which sort options does a Builder.io category page offer on the Next theme?
  - text: Is the 4-sort radiogroup present on every category page of vc-frontend-next 3.4.0?
concepts:
  - id: catalog
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
anchors:
  - coordinate: /alcoholic-drinks
  - coordinate: Query.products
evidence:
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=3.4.0-pr-28-a2bc-a2bcadb3; platform=3.1101.0; store=B2B-store; role=guest; viewport=1920
    at: 2026-11-30T16:36:51.181Z
    by: session:64adc908
    who: Lenajava1
    note: "distinct: KB-D5065D45 is about where the breadcrumbs sit; this fact is about which sort/filter toolbar the Builder.io category renders (7-option Sort by dropdown and facet dropdowns, no Sort radiogroup and no filter switches)."
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=3.4.0-pr-28-a2bc-a2bcadb3; platform=3.1101.0
    at: 2026-11-30T17:03:12.968Z
    by: session:64adc908
    bodyHash: 2293b2418bd3
    who: Lenajava1
    note: "REG-2026-11-30-1743-R2 NXT-006 / NXR-044: /alcoholic-drinks again has a Sort-by dropdown and no Sort radiogroup; /accessories has the theme radiogroup Sort with 4 radios."
---
Guest, Chromium 1920, store B2B-store, theme 3.4.0-pr-28-a2bc-a2bcadb3. /alcoholic-drinks (first top-level menu category, composed with Builder.io blocks above the listing) shows radiogroup 'Layout' (Grid checked / List), then buttons 'All filters', 'Sort by' (a dropdown list of 7 buttons: Featured, Alphabetically A-Z, Alphabetically Z-A, Price low to high, Price high to low, Date new to old, Date old to new), and facet dropdowns (Price (USD), Categories, Brand, Type, Weight), with a 'Show in stock' chip and 'Reset filters'. There is no radiogroup 'Sort' and no 'Purchased before' / 'In stock' / 'Available at branches' switches. On the same build /accessories (no Builder.io content) shows the theme toolbar: radiogroup Sort with 4 radios and the three switches. Picking 'Price, low to high' in the dropdown still sets ?sort=price-ascending and the list view choice still carries to other categories. A case that discovers 'the first menu category' therefore lands on a page whose toolbar is not the theme's; whether a Builder.io category should render the theme toolbar is undecided.
