---
id: KB-E2DC5DD1
subject: On the vc-frontend storefront, an anonymous tab reloads itself after a password sign-in in another tab of the same browser
plane: experiential
question: Does an already open anonymous storefront tab reload by itself when the user signs in on /sign-in in another tab?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /sign-in
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcst_qa
    build: 0f19f23c81357bbc
    at: 2026-12-29T11:22:46.095Z
    by: session:4f6c70a8
    who: vas11yev1work
---
Two tabs of one browser, both anonymous (tab 1 on /sign-in, tab 2 on /). After a password sign-in in tab 1, tab 2 issued a new document request for / without any user action and booted signed in, loading the authenticated-only storefront plugins; in-app navigation to /account/security then showed the plugin widget.
