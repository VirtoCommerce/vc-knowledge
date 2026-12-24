---
id: KB-5D9B8B9E
subject: "Guest home page at 1280x900 has CLS ~0.173: the footer jumps ~718px when the async home page replaces the Matcher route loader"
plane: experiential
question: Does the storefront home page shift layout on load, and which element causes it?
questions:
  - text: What is the CLS of the guest home page at 1280x900?
  - text: Why does the footer move on the storefront home page load?
  - text: Does the Matcher loader reserve space for the home page content?
status: active
appliesTo:
  - axis: auth
    value: guest
  - axis: page
    value: home
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: 1280x900
anchors:
  - coordinate: /home.vue
evidence:
  - method: observation
    deployment: vcptcore_regression
    build: 99880d06bbb9b4cf
    conditions: theme=2.59.0; store=B2B-store; throttle=fast3g; browser=chromium
    defect: suspected
    at: 2026-11-05T07:26:01.443Z
    by: session:35ec50d2
    who: Aleksandra-Mitricheva
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=3.4.0-pr-28-a2bc-a2bcadb3 (vc-frontend-next fork, upstream 2.63.0 merged); store=B2B-store; browser=edge; auth=guest
    at: 2026-11-30T14:46:30.636Z
    by: session:e9acf2e6
    bodyHash: df858d95253f
    who: Lenajava1
    note: "Same mechanism on the fork's demo-home at 1920x1080 and 1280x900: load-time footer shift CLS 0.32-0.335 (footer top 754/646 px -> off-viewport, scrollY 0), 6 of 8 guest loads; no scroll needed."
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store; throttle=fast3g
    at: 2026-12-10T07:07:31.727Z
    by: session:8189840c
    bodyHash: df858d95253f
    note: "Regression REG-2026-12-10-W6-0836 (048c LAYOUT-CLS-001): home CLS 0.399; footer (impact 0.29) and features block (0.37) shift when the home body replaces the Matcher loader. Earlier ticket VCST-6710 was Cancelled with no comment."
---
Fresh guest load of the storefront home page (site root) at 1280x900, Fast-3G, layout-shift observer installed pre-paint (deterministic layout runner, 6 runs): CLS 0.1731-0.1733, 96% from footer#footer (impact 0.166, moved 718px). Visually: the first paint shows header, an empty main with a centred VcLoaderOverlay (main has min-h 60vh, ~540px) and the footer at y~718, with no scrollbar. Then the home body (sign-in hero, features, subscribe; ~1470px) mounts and pushes the footer below the fold. In vc-frontend 2.59.0 the root is served by the catch-all Matcher route: it shows the loader while its previewers settle, then the internal previewer mounts the lazily imported pages/home.vue, and no skeleton or height is reserved. No image element is among the contributors. All network 2xx, console clean.
