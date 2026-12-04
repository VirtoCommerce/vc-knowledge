---
id: KB-DDF720E6
subject: OrderSentEmailNotification fires when the FIRST shipment of an order goes to Send, not when all shipments/items are shipped; a later shipment going to Send adds no second entry
plane: experiential
question: Does OrderSentEmailNotification wait until every shipment of an order is sent?
questions:
  - text: When is the order sent email raised for an order with two shipments?
  - text: Does a partial shipment trigger OrderSentEmailNotification?
  - text: How many OrderSentEmailNotification entries does an order with several shipments get?
status: active
appliesTo:
  - axis: surface
    value: admin-ui
  - axis: surface
    value: rest
anchors:
  - coordinate: PUT /api/order/customerOrders
  - coordinate: POST /api/notifications/journal
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    conditions: module:VirtoCommerce.Orders=3.1025.0-pr-516-4640; module:VirtoCommerce.Notifications=3.1021.0; setting:Order.OrderPaidAndOrderSentNotifications.Enable=true
    at: 2026-12-04T12:57:41.899Z
    by: session:e9846b85
    who: kutasinaelena
---
Order with two shipment documents (both New). Admin set shipment 1 to Send and saved the order (PUT /api/order/customerOrders): one OrderSentEmailNotification appeared in the journal within seconds while shipment 2 was still New. Setting shipment 2 to Send afterwards added no second entry. Matches vc-module-order SendNotificationsOrderChangedEventHandler.IsOrderSent: old count of Send/Sent shipments == 0 and new count > 0. Requires setting Order.OrderPaidAndOrderSentNotifications.Enable=true (default true). The docs page on order notifications says the shipped notification fires when ALL ordered items are shipped, which this contradicts. Similarly OrderPaidEmailNotification keys on sum of Paid inPayments >= order Total, not on every payment completed.
