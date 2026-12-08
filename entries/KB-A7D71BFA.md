---
id: KB-A7D71BFA
subject: On /compare the product header row sticks with its top equal to the app header's bottom (header height published as --vc-app-header-height); at 375 px the end-of-page clamp slides it 9 px under the mobile header
plane: experiential
question: Does the sticky product header row on /compare sit flush below the pinned app header, at which widths?
status: active
appliesTo:
  - axis: browser
    value: firefox
  - axis: design
    value: classic
  - axis: session
    value: guest
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /compare
evidence:
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; browser=firefox; design=classic
    at: 2026-12-08T17:09:41.802Z
    by: session:ef677d4e
    who: Lenajava1
---
Guest, Firefox, theme 2.64.0-pr-2701-be3f-be3fba7d (design=classic), 5 products in Group A. Wheel-scrolled until the header row stuck: at 1280x900 and 1920x1080 the desktop app header (.app-header__sticky, 0-128 px, --vc-app-header-height 128px) and the compare thead (top 128) were flush at every scroll position including max scroll, and the row compacted (5 th scope=col both layouts). At 768x1024 and 375x812 the mobile header (0-90 px, --vc-app-header-height 90px) and the thead top (90) were flush while scrolling; at 375 px at the END of the page the thead top read 81 (9 px under the mobile header) because the sticky row is clamped by the bottom of its table (table bottom = thead bottom 292.8). The classic design does not fold the header on pinning (height 128 before and after); folding belongs to the Soft design, which was not available to observe.
