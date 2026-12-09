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
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: module:VirtoCommerce.AuthorizeNetPayment=3.1007.0; module:VirtoCommerce.Skyflow=3.1008.0; theme=2.64.0-alpha.2728; setting:Payments:Skyflow:TargetPaymentMethod=AuthorizeNetPaymentMethod; setting:Payments:AuthorizeNet:AllowedProxyEndpoints=configured (per deploy, not read by me); setting:Payments:AuthorizeNet:AllowedProxyHttpClientNames=configured (per deploy, not read by me)
    at: 2026-12-09T18:10:20.239Z
    by: session:f8a33924
    bodyHash: 906d27a936fe
    who: Lenajava1
    contradicts: true
    note: "2026-12-09 18:08Z on vcst_qa, after the stand's deploy config added the Payments:AuthorizeNet allowed-proxy settings and the platform restarted. Same flow: signed-in B2B-store buyer, /cart, one line, Fixed Rate (Ground), 'Bank card (Skyflow)', saved card '0015 (12/29)', CVV in the Skyflow iframe, one click on Place order. Skyflow vault PUT 200 → Mutation.createOrderFromCart 200 (order created in 'Payment required') → Mutation.authorizePayment (parameter skyflow_id) 200 with isSuccess true and errorMessage null. The storefront then went to /checkout/completed ('Order completed', order number shown), and the back office showed the order in Processing with the Skyflow payment Paid. So the redirect to /checkout/payment depends on that missing configuration; it is not stable behaviour of this flow."
---
Signed-in B2B-store buyer, cart with one line, Ground shipping, payment method 'Bank card (Skyflow)', saved card '0015 (12/29)' selected, CVV typed in the Skyflow iframe; the Skyflow vault PUT returned 200 and the order was created (status Payment required). Mutation.authorizePayment (parameter skyflow_id) returned 200 with isSuccess false and errorMessage 'The card transaction proxy is not allowed. Check the Payments:AuthorizeNet:AllowedProxyEndpoints and Payments:AuthorizeNet:AllowedProxyHttpClientNames configuration.' The storefront stayed on /checkout/payment, showed no error alert and never reached /checkout/completed.
