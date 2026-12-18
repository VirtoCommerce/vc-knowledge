---
id: KB-665AEFB6
subject: A configuration section with 10+ options renders as a sortable table with search and Filters; the chosen option stays visible under any search or filter, and Reset filters clears filters and chips but not the search text
plane: experiential
question: "How does the long option list of a configurable PDP section behave: search, filter counts, chips, Reset, sorting, chosen option?"
questions:
  - text: Does Reset in the configurator options list clear the search box?
  - text: Do the filter counts in the configurator Filters dialog include the chosen option?
  - text: Is the selected option hidden when a filter excludes it?
status: active
appliesTo:
  - axis: product-type
    value: configurable
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: desktop
anchors:
  - coordinate: /product/{id}
  - coordinate: Query.productConfiguration
evidence:
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.65.0-pr-2780-1e1d-1e1d5e6c; store=B2B-store; role=customer; viewport=1920x1080
    at: 2026-12-17T16:14:01.401Z
    by: session:ca2dd75d
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.66.0-pr-2780-8da7-8da7f2bf; module:VirtoCommerce.XCart=3.1052.0-pr-162-792c; platform=3.1112.0; store=B2B-store; role=anonymous; viewport=1920x1080
    at: 2026-12-18T11:31:32.401Z
    by: session:ca2dd75d
    bodyHash: 42237fbb8a7d
    who: ivan-kalachikov
    note: "Re-walked for the ticket documentation on the later theme build: 20-option section as a table, search narrows rows, filter counts per Brand/Rim/Size/Price, applied value becomes a chip while the chosen row stays listed in its own position, Price header sorts and keeps the filter. Same behaviour as recorded."
  - method: source
    deployment: vc-frontend@8da7f2bf
    at: 2026-12-18T12:23:06.513Z
    by: session:ca2dd75d
    bodyHash: 42237fbb8a7d
    who: ivan-kalachikov
    note: "Read client-app/shared/catalog/utilities/configurationOptions.ts at the PR 2780 head: threshold 10 (CONFIGURATION_OPTIONS_LIST_THRESHOLD), search = all words over option name + visible property values, filter groups = properties with >1 distinct value plus a Price group (included/extra) only when both kinds exist, values OR-ed inside a group and groups AND-ed, counts follow the search and the other groups, sort localeCompare numeric with Included = 0 and missing values last, the selected product kept by filterOptions. Matches the entry."
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.66.0-pr-2780-8da7f2bf; store=B2B-store; viewport=1920x1080 and 375x812
    at: 2026-12-18T12:43:05.717Z
    by: session:ca2dd75d
    bodyHash: 42237fbb8a7d
    who: ivan-kalachikov
    note: "Re-walked on a 20-option fixture: Filters counts follow the current search (non-matching brands stay listed with count 0), Reset filters chip keeps the search text, sort keeps the filter, chosen row stays in its sorted position."
---
20-option Product section (tyres): a table with Select, Image, Name, Brand, Rim, Size, Price columns; Name/Brand/Rim/Size/Price headers sort ascending then descending (aria-sort), natural numeric order for text, price numeric with 'Included' as 0, and sorting keeps the active filter. Search matches name/brand/size. The Filters dialog groups values by property (Brand, Rim, Size) plus Price (Included / Extra cost) with counts that follow the current search; applying a value shows exactly that many matching rows PLUS the chosen option when it does not match (pinned in its normal position, not moved to the top). Each applied value becomes a chip with 'Remove filter: <value>' and a 'Reset filters' chip; the Filters button shows the count. Both 'Reset filters' and the dialog's Reset clear filters and chips but leave the search text and its narrowed rows in place.
