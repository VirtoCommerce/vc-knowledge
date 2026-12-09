---
id: KB-515AF6FF
subject: The storefront listing sort (sort= in the URL) survives applying and removing a facet chip
plane: experiential
question: Does the selected sort on a storefront category listing persist after applying a facet filter and after removing that filter chip?
questions:
  - text: Does picking a facet reset the Sort by combobox to Featured?
  - text: After removing a filter chip, is ?sort=price-descending kept?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /search
  - coordinate: Query.products
evidence:
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728; store=B2B-store
    at: 2026-12-09T20:05:13.364Z
    by: session:f2cbfdc9
    who: Lenajava1
---
On /printers (vcst, B2B buyer) the Sort by combobox listed Featured, Alphabetically A-Z/Z-A, Price low to high, Price high to low, Date new to old/old to new. Choosing Price, high to low set ?sort=price-descending and changed the first card. Applying Brand Epson kept sort=price-descending in the URL and the combobox name; removing the BRAND chip returned to 20 results with ?sort=price-descending and the combobox still Price, high to low. On /search?q=laptop the reverse order (facet first, then Price, low to high) kept both facet and sort=price-ascending.
