---
id: KB-7E6FDAD8
subject: In the dark theme, the checked frame of a subscription period card has a contrast of 2.93:1 against the panel and 3.98:1 against the card; the light theme passes
plane: experiential
question: What contrast does the checked frame of a subscription period card have in the storefront dark theme?
questions:
  - text: Does the card picker's checked frame meet WCAG 1.4.11 non-text contrast in dark mode?
  - text: Is the selected 'Get it every' card frame visible enough in the dark theme?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: dark
anchors:
  - coordinate: /product/{id}
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcst_qa
    build: 22dafdc26a039cf4
    conditions: theme=2.64.0-pr-2602-eaf3-eaf3f2b8; module:VirtoCommerce.ProductSubscription=3.1000.0-pr-1-e68a; preset=mercury/classic
    at: 2026-12-08T15:15:14.548Z
    by: session:1f7200b7
    who: Lenajava1
---
I measured the computed styles of the product page's 'Get it every' cards and of the cart's purchase-options dialog in the dark theme:
- The checked card's 2px accent frame has a contrast of 2.93:1 against the surrounding panel, which is below the 3:1 that WCAG 1.4.11 asks of non-text UI.
- It has 3.98:1 against the card's own interior.
- Both surfaces give the same values.
- The light theme passes, at about 4.46:1 against the panel.

Whether the panel or the card interior is the reference colour decides whether this fails, so it is recorded as an observation, not as a confirmed defect.
