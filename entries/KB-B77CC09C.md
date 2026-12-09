---
id: KB-B77CC09C
subject: "Storefront search results h1 accessible name has no space before or after the result count: '...returned the following3results'"
plane: experiential
question: How is the storefront search results heading with the product count exposed to assistive technology?
questions:
  - text: Why does my screen reader read the search result count glued to the surrounding words?
  - text: Is there a missing space in the accessible name of the search results heading?
  - text: How is the result-count heading on keyword and barcode search pages exposed to assistive technology?
concepts:
  - id: accessibility
  - id: product-search
status: active
appliesTo:
  - axis: element
    value: search-results-heading
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /search
evidence:
  - method: observation
    deployment: vcst_qa
    at: 2026-09-28T16:31:20.791Z
    by: session:p30132
    who: Lenajava1
    build: 452b315ee3a31e8a
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    at: 2026-09-28T18:22:23.282Z
    by: session:p25764
    who: Lenajava1
    note: "Re-observed on /search?barcode=<shared GTIN> and /search?q=<GTIN>: h1 accessible names 'Your search for barcode <v> returned the following3results' and '...following2results'"
    build: 452b315ee3a31e8a
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    at: 2026-09-30T15:35:19.831Z
    by: session:134990b5
    who: Lenajava1
    note: "Re-observed on theme 2.59.0-pr-2501-3a82: barcode heading accessible name 'Your search for barcode <v> returned the following3results'."
    build: 7b7404aab478a7c7
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728; browser=firefox; viewport=1920x1080; role=signed-in
    at: 2026-12-09T20:45:46.566Z
    by: session:f2cbfdc9
    bodyHash: 068710d0045b
    who: Lenajava1
---
On /search?q=<term> with 3 hits the level-1 heading's accessible name was "Your search for <term> returned the following3results": the superscript count node reads "3results". The visual gaps come only from CSS margins (me-1 on the count). The same heading markup serves /search?barcode= lists. Observed on a vc-frontend 2.59 build; the template is unchanged from dev.
