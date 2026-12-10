---
id: KB-FD08AA02
subject: On /checkout/payment, retrying a declined Skyflow saved-card payment within ~2 minutes fails as a gateway duplicate transaction (11); the same retry after ~2 minutes succeeds on the same order.
plane: experiential
question: Can a buyer retry a declined Skyflow card payment on /checkout/payment immediately?
questions:
  - text: Why does Skyflow retry after decline go to /checkout/payment/failure?
  - text: What does authorizePayment return when a Skyflow payment is retried right after a decline?
status: active
appliesTo:
  - axis: payment
    value: skyflow
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /checkout/payment
  - coordinate: Mutation.authorizePayment
evidence:
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    at: 2026-12-09T23:46:21.272Z
    by: session:94834e38
---
Saved Skyflow card 0015 with CVV 904 on /cart: order created, authorizePayment isSuccess=false 'declined (65)', route moved to /checkout/payment. Retrying ~30 s later with CVV 900 (same orderId and paymentId) returned isSuccess=false 'A duplicate transaction has been submitted. (11)' and the storefront showed /checkout/payment/failure 'Payment failed ... Please try again.' Retrying again ~2 min later with CVV 900 reached /checkout/payment/success. The downstream gateway's duplicate-transaction window blocks an immediate corrected retry of the same amount.
