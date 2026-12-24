---
id: KB-EDF8313F
subject: The /cart 'Recently browsed' carousel is shown only to signed-in users; an anonymous guest never gets it however many PDPs they visit
plane: experiential
question: Is the cart page 'Recently browsed' carousel shown to anonymous guests?
questions:
  - text: Why is there no Recently browsed block on /cart for a guest?
  - text: What does the Recently browsed carousel on the cart need to render?
status: active
appliesTo:
  - axis: component
    value: recently-browsed-products
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcst_qa
    conditions: theme=2.62.0-alpha.2647; store=B2B-store
    at: 2026-11-11T19:09:03.839Z
    by: session:7e403256
    who: kutasinaelena
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: theme=2.63.0-alpha.2681; platform=3.1101.0; store=B2B-store
    at: 2026-11-26T02:30:23.056Z
    by: session:779b94fc
    bodyHash: 84b308cafd34
    who: kutasinaelena
    note: "Guest half re-observed on theme 2.63.0-alpha.2681: after 3 PDPs, guest /cart (empty) shows no Recently browsed block."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store
    at: 2026-12-09T20:10:57.197Z
    by: session:f2cbfdc9
    bodyHash: 84b308cafd34
    who: Lenajava1
    note: "2026-12-09: guest after 2 PDPs -> empty /cart, no Recently browsed even after End; signed-in personal buyer after the same 2 PDPs -> /cart 'Recently browsed' lists both (last visited first); clicking an item opened its PDP in a new tab."
  - method: observation
    deployment: vcst_qa
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764
    at: 2026-12-24T02:14:39.248Z
    by: session:f6ace894
    bodyHash: 84b308cafd34
    note: reproduced as described
---
On vcst as a guest I opened several PDPs and then /cart (scrolled to the end): no 'Recently browsed' block. Signed in as a B2B buyer, after opening two PDPs /cart rendered a 'Recently browsed' block with those products first (image, name, price, quantity stepper) and clicking an item opened its PDP in a new tab. vc-frontend cart.vue loads it only when isAuthenticated && the xRecommend module is enabled (and the block is not hidden).
