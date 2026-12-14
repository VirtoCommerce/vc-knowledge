---
id: KB-E8EECAFA
subject: "On vc-frontend-next 3.5.0 the /cart 'Complete all required information to proceed.' VcAlert is soft warning sm: 7px vertical padding, icon in the 500 step (#fc9e00) centred on the first text line"
plane: experiential
question: How is the VcAlert on the /cart checkout drawn on vc-frontend-next 3.5.0 - icon alignment, icon colour, sm height?
questions:
  - text: Is the alert icon aligned to the first line of a wrapped alert on the storefront cart?
  - text: What colour step is the alert icon in light mode?
  - text: How tall is a small VcAlert after the upstream 2.64 alert update?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
anchors:
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store
    at: 2026-12-14T12:22:30.181Z
    by: session:c66a22dd
    who: ivan-kalachikov
---
Signed-in buyer, one cart line, Chromium 1440 light: the sidebar alert under Place order is .vc-alert--soft--warning.vc-alert--size--sm, 224px wide, text wraps to 2 lines (12px / 14px line-height), height 44px = 2x14 + 7px + 7px padding + 1px borders (a one-line sm alert is therefore 30px, as vc-frontend#2670 states). Icon 18px box with -2px block margins, svg colour rgb(252,158,0) = --color-warning-500; icon centre 623 vs first text line centre 622.5 (0.5px). Bulk order (/bulk-order) offers no file upload on this build, so its alert was not reachable.
