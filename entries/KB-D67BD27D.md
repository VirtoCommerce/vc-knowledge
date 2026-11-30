---
id: KB-D67BD27D
subject: Guest home page footer shift happens at load, not on scroll; a layout-shift observer read in the call that installs it returns 0 because buffered entries arrive asynchronously
plane: experiential
question: Does scrolling the storefront home page to the bottom strip shift the footer, and why can a CLS read right after installing the observer show 0?
status: active
appliesTo:
  - axis: auth
    value: guest
  - axis: page
    value: home
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: 1920x1080,1280x900
anchors:
  - coordinate: /demo-home.vue
  - coordinate: /matcher.vue
evidence:
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=3.4.0-pr-28-a2bc-a2bcadb3; store=B2B-store; browser=edge
    defect: suspected
    at: 2026-11-30T14:46:37.664Z
    by: session:e9acf2e6
    who: Lenajava1
    note: "distinct: Adds the fork's demo-home numbers and the negative result (no scroll-triggered footer shift) plus the observer-read artifact; KB-5D9B8B9E covers the load-time mechanism on upstream 2.59.0 only."
---
Guest home page (site root, fork demo-home, theme 3.4.0-pr-28), Edge lane, fresh load, layout-shift observer with buffered:true installed after navigation: 6 of 8 loads at 1920x1080 and 1280x900 recorded CLS 0.32-0.335 with scrollY 0: div.vc-frame__footer previous top 754 px (646 px at 1280x900, = about 106 px header + 60vh main floor) leaves the viewport when the lazy home body mounts (document 5624 px, footer ends at about 5070 px), plus 0.033-0.0375 from section.popular-section. On a settled page, slow and jump wheel-scrolling to the bottom moved the footer by 1 px; the only scroll-time shift was 0.004-0.0065 from the sticky header compacting (nav.mega-menu 40 -> 1 px). A read in the same evaluate call that installs the observer returned cls 0 and no entries while the same observer held 0.33 two seconds later, so a read-then-scroll-then-read sequence attributes the load-time shift to the scroll. Chrome clips layout-shift source rects to the viewport, so a node that leaves it shows currentRect 0x0 and the previousRect top (not the jump length) is what a report quotes.
