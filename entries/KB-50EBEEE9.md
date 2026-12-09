---
id: KB-50EBEEE9
subject: Storefront checkout happens on the /cart page itself; there is no separate checkout route until the order completes.
plane: experiential
question: what does the storefront require to place an order, and where does checkout happen
questions:
  - text: Where do I enter my delivery address and payment when I want to check out?
  - text: Is there a separate checkout page, or does the whole checkout happen on the cart page?
  - text: What must be filled in before the Place order button becomes enabled?
  - text: What does the order confirmation page show, and where should a test assert the ordered items and totals?
  - text: Why does the address form keep the state field disabled until a country is selected?
  - text: Is a newly placed order already paid, or is paying a separate step after placing it?
concepts:
  - id: checkout
  - id: address
  - id: shipping-method
status: active
appliesTo:
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
  - coordinate: /checkout/completed
  - coordinate: /account/orders/{orderId}
  - coordinate: Mutation.createOrderFromCart
evidence:
  - method: observation
    deployment: vcst_qa
    at: 2026-09-19T10:58:36.659Z
    by: session:local_de
    build: 8169d5e903339ded
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    at: 2026-09-21T08:02:53.328Z
    by: session:local_e8
    note: "Re-observed end to end while placing order CO260921-00002. Shipping address, delivery method, billing address, payment method, the CyberSource inline card form, the order comment and the Place order button all live on /cart itself; no navigation occurred between adding the item and submitting. The only route change was AFTER submit: /cart -> /checkout/completed (which shows just the order number and Show order / Home page buttons), then /account/orders/{id} for the detail. So /checkout/* exists only as a post-submit terminus on this build (storefront 2.58.0-pr-2467-1f40-1f40b001)."
    build: 8169d5e903339ded
    buildFrom: deploy-history
  - method: observation
    deployment: virtostart
    at: 2026-09-23T08:13:51.263Z
    by: session:70b7199f
    who: Dan-BV
    note: Confirmed across three orders this run. Shipping option, address, delivery method, billing address, payment method and the card form all live on /cart; there is no intermediate checkout route. The only /checkout/* path reached is /checkout/completed after Place order, and it is minimal — order number plus "Show order"/"Home page" links, with no line items and no totals. A retry of a failed payment instead goes to /account/orders/{id}/payment.
    build: c48b806793d9e97d
    buildFrom: deploy-history
  - method: observation
    deployment: virtostart
    at: 2026-09-23T10:13:47.703Z
    by: session:cdb27d99
    who: Dan-BV
    note: Re-confirmed across three more orders on virtostart this run (CO26092300004 Shipping/CyberSource, CO26092300005 Pickup/CyberSource, CO26092300006 Shipping/saved Skyflow card). Shipping option, address, delivery method, billing address, payment method and both card forms (CyberSource Flex Microform iframes and the Skyflow saved-card CVV iframe) all live on /cart. The only route change is /cart -> /checkout/completed after Place order, and that page carries the order number plus Show order / Home page only — no line items and no totals, so any assertion about ordered products or the confirmation total has to be made on /account/orders/{id} instead.
    build: c48b806793d9e97d
    buildFrom: deploy-history
  - method: observation
    deployment: vcptcore_regression
    at: 2026-10-13T13:14:01.737Z
    by: session:624d35a1
    who: kutasinaelena
    note: "Theme 2.59.0: the UCP handoff lands on /cart/{id}?ucp_handoff=1 carrying shipping details, payment details and Place order on the same page."
    build: ad2e031743ee94a0
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    build: 3b66ce25e7926ad6
    conditions: theme=2.62.0-alpha.2647; platform=3.1097.0; module:VirtoCommerce.Xapi=3.1031.0-pr-70-108f
    at: 2026-11-12T04:51:08.794Z
    by: session:7e403256
    bodyHash: d0bf803f7f26
    who: kutasinaelena
    note: Re-confirmed with orders CO261112-00002 and CO261112-00003 (CyberSource inline card form on /cart). createOrderFromCart returns status 'Payment required'; after a successful authorizePayment the order detail shows 'Processing'. /checkout/completed still shows only the order number + Show order / Home page.
  - method: observation
    deployment: vcptcore_qa1
    conditions: theme=2.63.0-pr-2602-399d; store=B2B-store
    at: 2026-11-16T15:56:59.947Z
    by: session:d9b8e380
    bodyHash: d0bf803f7f26
    who: kutasinaelena
    note: "Re-observed on theme 2.63.0-pr-2602: shipping address, delivery method, payment method and Place order all on /cart; after Place order the app lands on /checkout/completed with only the order number plus Show order / Home page. Manual (Cash) payment reveals the purchase order number textbox but Place order stayed enabled without it."
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: platform=3.1101.0; theme=2.63.0-alpha.2681; store=B2B-store; role=personal account; browser=firefox
    at: 2026-11-26T01:17:42.438Z
    by: session:779b94fc
    bodyHash: d0bf803f7f26
    who: kutasinaelena
    note: "Order CO261126-00004 (CyberSource inline form on /cart, Fixed Rate Air): whole checkout on /cart, only route change /cart -> /checkout/completed (order number + Show order/Home page). createOrderFromCart status 'Payment required'; authorizePayment isSuccess true with 'held for review by Decision Manager', order detail still 'Payment required' with Pay now. The order's shipping address was added to the personal address book."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    at: 2026-12-09T17:35:26.469Z
    by: session:f8a33924
    bodyHash: d0bf803f7f26
    who: Lenajava1
---
On vcst-qa (B2B-store, Ver. 2.58.0-pr-2467) the /cart page carries the whole checkout: Shipping details (Delivery option Pickup/Shipping, Shipping address, Delivery method), Payment details (Billing address with a 'Same as shipping address' checkbox checked by default, Payment method), Order comment, and the Place order button in the Order summary sidebar. There is no /checkout route to navigate to; on success the app lands on /checkout/completed showing 'Order <number> has been successfully submitted.' plus a 'Show order' link to /account/orders/<order-guid>. Place order stays disabled with 'Complete all required information to proceed.' until shipping address + delivery method + payment method are all set. With no saved address, the 'select a shipping address' control opens a 'New address' dialog directly rather than a picker; Country must be chosen from the combobox before State/Province is enabled, and State/Province only becomes required once a country is picked. Delivery methods offered: Fixed Rate (Ground) $150.00 and Fixed Rate (Air). Payment methods offered: Bank card (Authorize.Net), Bank card (CyberSource), Bank card (Datatrans), Manual, Pay with points, Bank card (Skyflow). Choosing 'Manual' reveals an extra 'Enter a purchase order number' textbox in Payment details and re-disables Place order. The placed order opens in status 'New' and still shows a 'Pay now' button, i.e. placing and paying are separate steps. Verified end to end by placing order CO260919-00028.
