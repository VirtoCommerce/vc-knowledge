---
id: KB-EA49E3C1
subject: On vcst_dev the storefront host does not serve /modules/*, so the Sales Rep storefront plugin's same-origin mf-manifest.json?v=<entry hash> answers 404 and the plugin never loads; served from the platform host the loader requests remoteEntry.js with the same ?v= hash
plane: experiential
question: Do storefront plugin remoteEntry.js requests carry a version, and does the plugin load on vcst_dev?
questions:
  - text: Why does the storefront log a 404 for /modules/$(VirtoCommerce.SalesRep)/plugins/vc-frontend/mf-manifest.json?
  - text: Which URL does vc-frontend-next request first for a store plugin entry?
  - text: Is the plugin remoteEntry URL versioned on vc-frontend-next?
status: active
appliesTo:
  - axis: layer
    value: hosting
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /modules/$(VirtoCommerce.SalesRep)/plugins/vc-frontend/mf-manifest.json
  - coordinate: /modules/$(VirtoCommerce.SalesRep)/plugins/vc-frontend/remoteEntry.js
  - coordinate: Query.store.plugins
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store; module:VirtoCommerce.SalesRep=3.1031.0
    defect: suspected
    at: 2026-12-14T11:16:32.693Z
    by: session:c66a22dd
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: theme=3.5.0-pr-55-e04d-e04d5986; store=B2B-store; auth=guest; browser=edge
    at: 2026-12-14T14:06:03.746Z
    by: session:c66a22dd
    bodyHash: 94c73c365679
    who: ivan-kalachikov
    note: "Still on the e04d5986 redeploy: every guest load of / and /printers logs a 404 for mf-manifest.json?v=8DF4FAF162FC400 on the storefront origin."
  - method: observation
    deployment: vcst_dev
    build: 8390ce3ebf33588e
    conditions: theme=2.66.0-pr-2606-bda2-bda27b2e; store=B2B-store; browser=edge; role=guest and signed-in personal buyer
    at: 2026-12-18T11:37:59.804Z
    by: session:5d0cfb8c
    bodyHash: 94c73c365679
    who: ivan-kalachikov
    note: "Still on 2.66.0-pr-2606: each load of / and /sign-in, guest and signed in, logs a 404 for the storefront-origin mf-manifest.json?v=8DF4FAF162FC400."
  - method: observation
    deployment: vcst_dev
    build: c90f29125dd2e924
    conditions: theme=2.66.0-pr-2606-30c0-30c03566; browser=firefox; role=guest; store=B2B-store
    at: 2026-12-18T14:01:05.271Z
    by: session:5d0cfb8c
    bodyHash: 94c73c365679
    who: ivan-kalachikov
    note: "Still on theme 2.66.0-pr-2606-30c0-30c03566: every guest load and reload of / logged a 404 for the storefront-origin mf-manifest.json?v=8DF4FAF162FC400 (Firefox lane)."
  - method: observation
    deployment: vcst_dev
    build: c90f29125dd2e924
    conditions: theme=2.66.0-pr-2606-30c0-30c03566; store=B2B-store; browser=edge; role=guest and signed-in buyer
    at: 2026-12-18T14:02:09.442Z
    by: session:5d0cfb8c
    bodyHash: 94c73c365679
    who: ivan-kalachikov
    note: "Still on 2.66.0-pr-2606-30c0: every load of /, /sign-in and post-login / logs a 404 for the storefront-origin mf-manifest.json?v=8DF4FAF162FC400."
---
GetStorePlugins for B2B-store returns one plugin, sales-rep 3.1031.0, entry path /modules/$(VirtoCommerce.SalesRep)/plugins/vc-frontend/remoteEntry.js with hash 8DF4FAF162FC400 (no sections in its contributions: routes, a header menu item, a slot). On every load the storefront requests GET <storefront origin>/modules/$(VirtoCommerce.SalesRep)/plugins/vc-frontend/mf-manifest.json?v=8DF4FAF162FC400 and gets the storefront web server's 404 page; remoteEntry.js is never requested, no app-level console message. The same paths answer 200 on the platform host (mf-manifest.json 6277 bytes, remoteEntry.js 21378 bytes) and 404 on the storefront host with and without ?v=; other storefront-host paths such as /connect/token are proxied. The loader only accepts same-origin entries. Proxying /modules/* to the platform host in this browser only, the storefront loaded mf-manifest.json?v=8DF4FAF162FC400, then remoteEntry.js?v=8DF4FAF162FC400 and the plugin's chunks, all 200, no console errors.
