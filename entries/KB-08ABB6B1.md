---
id: KB-08ABB6B1
subject: "On vcst_qa (theme 2.63.0-alpha.2681) the ProductComparison module is not installed: /compare is a 404 and the storefront shows no Compare header link or Add to Compare control"
plane: experiential
question: Why does /compare return 404 and no Add to Compare button appear on the vcst_qa storefront?
questions:
  - text: Is product comparison available on vcst_qa?
  - text: Is VirtoCommerce.ProductComparison deployed on vcst_qa?
  - text: Can the compare regression cases run on vcst_qa?
status: active
appliesTo:
  - axis: deployment
    value: vcst_qa
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /compare
  - coordinate: Mutation.saveProductsToCompareList
evidence:
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: platform=3.1101.0; theme=2.63.0-alpha.2681; store=B2B-store; module:VirtoCommerce.ProductComparison=absent
    at: 2026-11-26T02:29:21.277Z
    by: session:779b94fc
    who: kutasinaelena
    note: "distinct: Module absent from the deployment, not the ProductComparison.Enabled setting turned off."
  - method: observation
    deployment: vcst_qa
    build: 6feb83b80e6f1f12
    conditions: theme=2.63.0-alpha.2681; module:VirtoCommerce.ProductComparison=3.1000.0; store=B2B-store
    at: 2026-11-26T09:55:36.085Z
    by: session:779b94fc
    bodyHash: bb8fcee33b2a
    contradicts: true
    contested: module:VirtoCommerce.ProductComparison 3.1000.0 vs absent
    note: "2026-11-26 ~09:50 UTC, Chrome, guest: the header main menu now has a Compare link (/compare), catalog cards and PDP sidebar show 'Add to Compare', /compare renders 'Compare products' (empty state 'Your compare list is empty', '0 of 5 added'), the storefront loads modules/$(VirtoCommerce.ProductComparison)/plugins/vc-frontend/mf-manifest.json with 200. The module was installed after the entry was captured; the entry described a temporary deployment state, no longer true."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store
    at: 2026-12-09T20:10:57.830Z
    by: session:f2cbfdc9
    bodyHash: bb8fcee33b2a
    who: Lenajava1
    contradicts: true
    contested: platform 3.1111.0 vs 3.1101.0; theme 2.64.0-alpha.2728 vs 2.63.0-alpha.2681; virtocommerce.profileexperienceapimodule 3.1031.0 vs 3.1028.0; virtocommerce.return 3.1010.0 vs 3.1008.0; virtocommerce.xapi 3.1035.0 vs 3.1033.0; virtocommerce.xcart 3.1051.0 vs 3.1048.0; …
    note: "2026-12-09 on vcst_qa (platform 3.1111.0, theme 2.64.0-alpha.2728), guest and signed-in: header Compare link (/compare) with a numeric badge, 'Add to Compare' on catalog cards (rendered a few seconds after load, once modules/$(VirtoCommerce.ProductComparison)/plugins/vc-frontend/mf-manifest.json loads with 200) and in the PDP sidebar; saveProductsToCompareList 200; /compare renders 'Compare products'. The module is installed; the entry describes a past deployment state."
---
Guest session, Firefox, 2026-11-26 on vcst_qa (platform 3.1101.0, theme 2.63.0-alpha.2681): the header main menu lists Bulk order, Lists, Orders, Cart (no Compare entry); catalog cards and the PDP sidebar show 'Add to list'/Share/Print but no 'Add to Compare'; navigating to /compare renders 'Page not found' (title '404 Page not found'). The stand's declared module list (/api/platform/modules via preflight) contains no VirtoCommerce.ProductComparison module. Since compare moved into that module (theme 2.63 line), compare cases cannot run on this stand until the module is deployed; this is environment delivery, not a storefront defect.
