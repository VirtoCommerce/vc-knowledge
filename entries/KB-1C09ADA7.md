---
id: KB-1C09ADA7
subject: With Marketing 3.1014.0-pr-300 the Admin blade and Admin Shell block Create/Save when promotion Expiration < Start; equal or empty dates are valid
plane: experiential
question: Does the Admin promotion blade or Admin Shell stop saving a promotion whose expiration date is earlier than its start date?
status: active
appliesTo:
  - axis: module
    value: virtocommerce.marketing@3.1014.0-pr-300
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: PUT /api/marketing/promotions
  - coordinate: POST /api/marketing/promotions
  - coordinate: /apps/admin-shell#/marketing/promotion/:id
evidence:
  - method: observation
    deployment: vcptcore_qa
    conditions: platform=3.1116.0; module:VirtoCommerce.Marketing=3.1014.0-pr-300
    at: 2026-12-16T20:54:55.836Z
    by: session:6147a5d7
    note: "distinct: Different fact: the date-range (Expiration < Start) validation, not the criteria/reward warnings."
---
Observed on vcptcore with VirtoCommerce.Marketing 3.1014.0-pr-300 (platform 3.1116.0). AngularJS blade: Start=Dec 16 00:00 and Expiration=Dec 15 shows 'Expiration date cannot be earlier than the start date' under Expiration, turns the field red and disables Create (new) / Save (existing); the comparison is by date AND time (End Dec 16 08:00 < Start Dec 17 08:00 blocked; End = Start accepted; empty Start or Expiration accepted with no message). Closing the blade with such an invalid value raises 'Validation failed for this object. Will you continue editing and save later?' (No closes, nothing saved, no PUT sent). The Expiration calendar popup disables day buttons before the start date and logs no getFullYear errors. Admin Shell (/apps/admin-shell/, date-only picker): Expiration earlier than Start shows an alert with the same text and disables Save; equal is valid.
