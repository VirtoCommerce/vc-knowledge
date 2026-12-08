---
id: KB-DFD57AFB
subject: On vc-frontend PR 2701 a currency pick in one tab updates the Preferences pill in another open tab without a reload, but that tab's cart keeps showing the old currency
plane: experiential
question: When the storefront currency is changed in one tab, what does an already open second tab show?
questions:
  - text: Does a second storefront tab follow a currency change made in another tab?
  - text: Cross-tab currency sync on /cart
status: active
appliesTo:
  - axis: frontend
    value: 2.64.0-pr-2701
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: desktop
anchors:
  - coordinate: /cart
  - coordinate: Mutation.changeCartCurrency
evidence:
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; store=B2B-store; browser=chromium; role=signed-in B2B buyer
    defect: suspected
    at: 2026-12-08T16:24:34.189Z
    by: session:ef677d4e
    who: Lenajava1
---
2026-12-08, vcst_qa, theme 2.64.0-pr-2701-be3f (unmerged PR build), signed-in B2B buyer, Chromium, two tabs on /de/cart in the same browser, cart in EUR (Gesamt 26,99 EUR). In tab 2 the pill's USD row was picked: ChangeCartCurrency ran and tab 2 reloaded to USD (Gesamt 38,39 $). Tab 1 got no load event; its pill changed to 'USD · DE' but its order summary still read Zwischensumme 22,49 EUR / Gesamt 26,99 EUR — the header and the cart in that tab disagreed until it was reloaded. A fresh tab opened after a pick shows the new currency.
