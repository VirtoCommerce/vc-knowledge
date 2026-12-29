---
id: KB-3B67EAC6
subject: Storefront plugin files under /modules/$(ModuleId)/plugins/vc-frontend/ are byte-identical on storefront and platform hosts, sent with cache-control no-cache, and a missing asset returns 404 with an empty body
plane: experiential
question: How are Module Federation plugin files under /modules/$(ModuleId)/plugins/vc-frontend/ served through the storefront host?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: GET /modules/$(VirtoCommerce.MFA)/plugins/vc-frontend/mf-manifest.json
evidence:
  - method: observation
    deployment: vcst_qa
    build: 0f19f23c81357bbc
    at: 2026-12-29T11:15:45.205Z
    by: session:4f6c70a8
    who: vas11yev1work
---
Anonymous GET of a module's manifest, remoteEntry, JS and CSS assets on the storefront host and on the platform host returned the same bytes and ETag, status 200, content types application/json, text/javascript, text/css, cache-control no-cache. A non-existent asset name under assets/ returned 404 with no body, not the storefront HTML page. The response sets an INGRESSCOOKIE affinity cookie. Observed for VirtoCommerce.MFA built from an unmerged pull request.
