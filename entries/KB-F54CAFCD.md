---
id: KB-F54CAFCD
subject: Place order on /cart calls UpdateMemberAddresses to save a new cart address to the profile; if the member-address validator rejects the first name, a 'Some of the addresses are not valid' toast shows but createOrderFromCart still runs and the order is created
plane: experiential
question: What happens on Place order when the cart's new shipping address fails the profile (member) address validation?
questions:
  - text: Why does 'Some of the addresses are not valid' appear after Place order?
  - text: Does a failed save of the cart address to the address book block order creation?
  - text: Which characters does UpdateMemberAddresses reject in First Name?
status: active
appliesTo:
  - axis: store
    value: b2b-store
  - axis: surface
    value: storefront-ui
  - axis: user
    value: personal account
anchors:
  - coordinate: /cart
  - coordinate: Mutation.updateMemberAddresses
  - coordinate: Mutation.createOrderFromCart
evidence:
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    conditions: theme=2.64.0-alpha.2728; role=personal account; browser=firefox
    at: 2026-12-09T23:27:46.942Z
    by: session:94834e38
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: platform=3.1120.0; theme=3.6.0-pr-62-39bb; account=personal
    at: 2026-12-28T11:28:35.439Z
    by: session:16049610
    bodyHash: 8b402ba56a2d
    who: ivan-kalachikov
    note: Same with digits in the last name.
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    at: 2026-12-28T11:58:43.695Z
    by: session:16049610
    bodyHash: 8b402ba56a2d
    defect: suspected
    who: ivan-kalachikov
    note: "Holds for the last name too, with a letters-only control on the same path: the address is saved, no toast, no console error. KB-A2C1596A and KB-EDFA4DBF describe the same defect."
---
Personal account with no saved addresses, cart shipping address (= billing, Same as shipping) with firstName 'AGENT-TEST-W2', Manual payment, Fixed Rate (Ground). Clicking Place order fired AddOrUpdateCartPayment (200), then UpdateMemberAddresses (200 with errors[]: code VALIDATION, FluentValidation 'Addresses[0].FirstName: First Name contains invalid characters'), then CreateOrderFromCart (200, no errors, order status New) and the browser landed on /checkout/completed 'Order completed'. A toast 'Some of the addresses are not valid' was shown and the console logged ApolloError from order-summary / add-or-update-address-modal. The cart address editor itself accepted the same first name, so the cart and the member address book validate names differently; the address is not saved to the profile.
