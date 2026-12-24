---
id: KB-F0C5CA5E
subject: The account coupons page uppercases coupon codes in the card and in the copied clipboard value
plane: experiential
question: How does the account coupons page display and copy a coupon code?
questions:
  - text: Why does my coupon look all capitals in my account when I received it in lowercase?
  - text: When a buyer copies a code from the account coupons list, is the original letter case preserved?
  - text: Does the coupon card on the account page transform the code before showing or copying it?
  - text: Is the uppercase coupon code on the my-coupons page a defect that breaks redemption?
concepts:
  - id: public-coupon-list
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/coupons
evidence:
  - method: observation
    deployment: vcst_qa
    at: 2026-09-25T11:16:59.019Z
    by: session:memimpor
    who: Lenajava1
    splitFrom: KB-001183CF
    build: e7c4faf10f640e7c
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    build: e967c68919b4671e
    conditions: theme=2.62.0-pr-2596-e749-e749b47f; module:VirtoCommerce.SalesRep=3.1017.0-pr-30-1e10
    at: 2026-11-03T16:56:41.758Z
    by: session:05e86aa3
    bodyHash: 2478ed6ca62c
    who: Lenajava1
    note: "Still true on theme 2.62.0-pr-2596-e749: /account/coupons shows agenttestlc062 as AGENTTESTLC062. The same shared card on the Sales Rep hub /company/my-customers/:organizationId/coupons also shows AGENTTESTLC062 and the clipboard receives AGENTTESTLC062 (superA shows as SUPERA). The cart sidebar preset card keeps the stored case (agenttestlc062, winegift) and applies."
  - method: source
    deployment: vc-frontend@e45e7ca0f
    at: 2026-10-21T19:13:23.980Z
    by: session:6eb5c164
    bodyHash: 2478ed6ca62c
    note: "Read, not seen live: shared/account/components/coupon-item.vue (working tree on top of e45e7ca0f) renders and copies couponCode?.toUpperCase(); the card is now exported from @vc-frontend/core and reused, with a compact prop, by the Sales Rep customer-profile coupons widget, so the rep's widget inherits the same upper-casing."
  - method: observation
    deployment: mac_local
    conditions: platform=3.1087.0; theme=2.61.0-local-VCST-6158
    at: 2026-10-21T19:19:13.334Z
    by: session:6eb5c164
    bodyHash: 2478ed6ca62c
    note: On /account/coupons a lowercase-containing code (e.g. one returned by the API ending in lowercase hex) is shown uppercased and Click to copy puts the uppercased string on the clipboard (pasted into a text field). The same host CouponItem card used by the Sales Rep hub coupons widget and page (local VCST-6158 build) uppercases the same way.
  - method: observation
    deployment: mac_local
    conditions: platform=3.1087.0; module:VirtoCommerce.SalesRep=3.1015.0-local; browser=chromium-mobile-emulation; role=Sales Representative
    at: 2026-10-21T19:35:13.678Z
    by: session:6eb5c164
    bodyHash: 2478ed6ca62c
    note: "Same on the shared CouponItem card in the Sales Rep hub: the xAPI item carried a couponCode ending in lowercase hex (AGENT-TEST-P5-...-af60094b); the card showed it uppercase and the clipboard after a real click held the uppercase value (...-AF60094B). Seen on the customer profile widget (compact card) and the all-coupons page."
  - method: observation
    deployment: vcst_qa
    build: 8d1ef76060792825
    at: 2026-12-23T22:14:44.383Z
    by: session:f6ace894
    bodyHash: 2478ed6ca62c
    note: "Still true on theme 2.66.0-alpha.2764 / platform 3.1120.0: agenttestlc062 shown as AGENTTESTLC062 and pasted clipboard value AGENTTESTLC062"
---
The coupon card on /account/coupons forces the code to uppercase in JavaScript, both in the display and in the copied clipboard value - a presentation-only issue, since the uppercased code still applies.
