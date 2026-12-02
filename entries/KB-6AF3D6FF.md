---
id: KB-6AF3D6FF
subject: "In the Admin Shell, a store-blade user without payment:read sees the Payment methods widget (under More widgets) and an empty list with the alert \"POST /api/payment/search: 403\"; the method detail toolbar has no Save without payment:update and has Save with it, whatever store:update says"
plane: experiential
question: What does the Admin Shell Payment methods list and method detail blade show to users with and without payment:read / payment:update?
status: active
appliesTo:
  - axis: area
    value: payment
  - axis: role
    value: manager with store permissions
  - axis: surface
    value: admin-shell
anchors:
  - coordinate: POST /api/payment/search
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: de320ed8d963459f
    conditions: module:VirtoCommerce.Payment=3.1015.0; platform=3.1106.0; admin-shell=vc-shell 2.13.0
    at: 2026-12-02T12:58:55.708Z
    by: session:f0454195
    who: kutasinaelena
    note: "distinct: The Admin UI surface (Shell widget, list alert, detail toolbar Save by permission), not the REST status matrix of KB-87691B50."
---
vcptcore_qa (Platform 3.1106.0, Payment 3.1015.0, Admin Shell vc-shell 2.13.0), Manager users with global roles, read-only (nothing saved). NoPerm (store:access, store:read, store:update; no payment:*): Settings > Stores > B2B-store; the Payment methods widget is under "More widgets"; opening it gives an error alert "POST /api/payment/search: 403" and a table body "No payment methods registered / No items to display". ReadOnly (payment:read + store:update, no payment:update): list shows 8 methods; the method detail blade toolbar holds Reset only, no Save. Editor (payment:read + payment:update, no store:update): same list; the detail toolbar holds Save and Reset (both disabled while the form is unchanged). The legacy AngularJS Admin SPA was not reachable on this stand, so its wording "Error 403" is unobserved here.
