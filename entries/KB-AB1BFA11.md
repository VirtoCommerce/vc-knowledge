---
id: KB-AB1BFA11
subject: On vc-frontend-next 3.5.0 the Site Builder designer's Preview as a customer still shows a signed-out storefront header although the preview frame is authenticated as the customer
plane: experiential
question: Does the Site Builder designer preview header show the signed-in customer when previewing as a customer?
questions:
  - text: Why does Preview as a customer show Sign in in the designer preview header?
status: active
appliesTo:
  - axis: module
    value: sitebuilder
  - axis: surface
    value: storefront-ui
  - axis: view
    value: designer-preview
anchors:
  - coordinate: /designer-preview
  - coordinate: POST /api/site-builder/preview-auth/code
  - coordinate: Query.me
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store; role=back-office admin
    defect: VCST-7011
    at: 2026-12-14T12:19:39.923Z
    by: session:c66a22dd
    who: ivan-kalachikov
---
B2B-store designer, Preview as a listed Customer: POST /api/site-builder/preview-auth/code 200, storefront POST /connect/token 200, GetMe returns the customer; the preview header row still read the anonymous set ending in 'Sign in' (no Account menu, no Alerts), both with a header draft icons menu and without. Same symptom as VCST-7011 (first seen on theme 2.63.0-pr-2698), still present on 3.5.0.
