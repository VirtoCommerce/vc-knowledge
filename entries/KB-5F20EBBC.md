---
id: KB-5F20EBBC
subject: The classic Admin order line items blade and line detail blade show the list price as "Price per item" and the per-unit discount rounded to 2 decimals; placedPrice is not shown anywhere
plane: experiential
question: Which price does the Admin order line items blade show, and does it show placedPrice unrounded?
questions:
  - text: Does the Admin order blade show the placed (sale) unit price of a line?
  - text: Why does price minus discount times quantity not match the line total in the Admin order blade?
  - text: Does the Admin Shell order line grid show placedPrice?
status: active
appliesTo:
  - axis: entity
    value: customer-order-line-item
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: /apps/admin-shell#/orders/order/{id}
  - coordinate: GET /api/order/customerOrders/{id}
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 60e8119339f19e7c
    conditions: platform=3.1107.0
    at: 2026-12-01T21:02:37.956Z
    by: session:eeaf30f6
    who: kutasinaelena
---
I opened orders read-only in the classic Admin (#!/workspace/orders → order → Line items widget → line detail) and in the Admin Shell (/apps/admin-shell/#/orders/order/{id}). An order line whose REST placedPrice is 44.955 (list 49.95, qty 2, 10% promo, tax 21%) shows: Price per item 49.95, Discount 5.00 (unit discount 4.995 rounded), Unit price incl. tax 60.44, Discount incl. tax 6.04, Tax 18.88, Total 108.79. The placed (discounted) unit price is never displayed. The operator therefore reads (49.95 - 5.00) x 2 = 89.90 net and 5.00 x 2 = 10.00 discount, while the order header shows discount 9.99 and the line total 108.79 = 89.91 + 18.88. That is a 0.01 visible mismatch. For an XXX (cash-rounding 0.05) line with list 24.99, sale 8.01, qty 3, the blade shows Price 24.99 and Discount 16.98 per item. The header shows Subtotal 75.00 and Discount 50.95, so 24.99 x 3 = 74.97 and 16.98 x 3 = 50.94 disagree with the header values, which are rounded to 0.05. The Admin Shell order line grid shows the same Price/Discount/Tax/Total values. The product Prices blade shows the money inputs at 2 decimals: a stored list price of 12.5549 is displayed as 12.55.
