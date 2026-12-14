---
id: KB-6BB100ED
subject: On vc-frontend-next 3.5.0 soft frame the skip links' focus anchor takes focus on load and on every route change but draws no outline; the skip links still appear on Tab and move focus to main content / footer
plane: experiential
question: "skip links focus: does the skip-to-links focus anchor draw a focus ring line across the top of the storefront page, and do the skip links still work?"
questions:
  - text: Why is there a 2px line across the top of the storefront page after load or navigation?
  - text: Which element has focus after a storefront route change?
  - text: Do the storefront skip links (Skip to main content, Skip to footer) appear on Tab and move focus?
status: active
appliesTo:
  - axis: frame
    value: soft
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /televisions
evidence:
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: theme=3.5.0-pr-55-e04d-e04d5986; store=B2B-store; browser=firefox; role=guest
    at: 2026-12-14T14:11:04.707Z
    by: session:c66a22dd
    who: ivan-kalachikov
---
Firefox, guest, 1440 and 375, on the home page, the Printers category page and after an in-app route change to Televisions: document.activeElement is span.skip-to-links__anchor (tabindex=-1, 0 px high, full width, y=6 at 1440 / y=13 at 375 below the soft frame's header spacer). A rule .skip-to-links__anchor:focus { outline: none } gives it computed outline-style none (even when it matches :focus-visible), box-shadow none; no line is painted at the top of the page. Before this rule the app's focus ring on that span showed as two horizontal lines across the top. First Tab reveals the fixed skip bar (ul.skip-to-links opacity 1, top 0, 40px) with 'Skip to main content' then 'Skip to footer', each with a 2px solid ring; the next Tab goes to the header logo (desktop) or mobile menu button (375) and the bar hides. Enter on 'Skip to main content' adds #main-content to the URL, activeElement becomes BODY (main has no tabindex) and the next Tab lands on the first control inside main; Enter on 'Skip to footer' moves the next Tab to the first footer link.
