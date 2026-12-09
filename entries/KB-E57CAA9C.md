---
id: KB-E57CAA9C
subject: On /cart, Place order with a saved Skyflow card (Bank card (Skyflow), CVV entered) stays on /checkout/payment because authorizePayment returns isSuccess=false "The card transaction proxy is not allowed"
plane: experiential
question: What happens after Place order on /cart with a saved Skyflow card and CVV?
status: active
appliesTo:
  - axis: payment-method
    value: skyflow
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
  - coordinate: /checkout/payment
  - coordinate: Mutation.authorizePayment
evidence:
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    defect: suspected
    at: 2026-12-09T17:35:27.771Z
    by: session:f8a33924
    who: Lenajava1
---
Signed-in B2B-store buyer, cart with one line, Ground shipping, payment method 'Bank card (Skyflow)', saved card '0015 (12/29)' selected, CVV typed in the Skyflow iframe; the Skyflow vault PUT returned 200 and the order was created (status Payment required). Mutation.authorizePayment (parameter skyflow_id) returned 200 with isSuccess false and errorMessage 'The card transaction proxy is not allowed. Check the Payments:AuthorizeNet:AllowedProxyEndpoints and Payments:AuthorizeNet:AllowedProxyHttpClientNames configuration.' The storefront stayed on /checkout/payment, showed no error alert and never reached /checkout/completed.
