---
id: KB-9DEB2D36
subject: axe reports scrollable-region-focusable (serious) on every open storefront VcSelect list, while the options stay fully keyboard-reachable through the combobox
plane: experiential
question: Is the axe scrollable-region-focusable hit on an open storefront VcSelect list a real keyboard barrier?
questions:
  - text: Why does axe flag .vc-select__scroll as scrollable-region-focusable?
  - text: Can keyboard users reach all options of a storefront select whose scroll region has tabindex=-1?
status: active
appliesTo:
  - axis: feature
    value: ui-kit-select-accessibility
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/profile
  - coordinate: /company/tasks
evidence:
  - method: observation
    deployment: vcptcore_qa
    conditions: theme=2.64.0-pr-2482-3745-3745bb8d; browser=msedge
    at: 2026-12-03T14:47:27.683Z
    by: session:e9c8e929
    who: Dan-BV
---
On theme 2.64.0-pr-2482 (new VcSelect), axe-core (WCAG 2.0/2.1/2.2 A+AA tags) reported scrollable-region-focusable, impact serious, on .vc-select__scroll for every open list checked: /account/profile Default language, the list Share dialog Customers, the /company/tasks Customers filter and the Send a message Customers list. The region is tabindex=-1 and overflows (scrollHeight 478 vs clientHeight 192 on the language list). With the same lists, focus stays on the combobox trigger and ArrowDown/ArrowUp/Home/End move aria-activedescendant through every option (Enter commits, Escape closes only the list), so keyboard users reach all options; the axe hit does not by itself mark a WCAG 2.1.1 failure for this activedescendant pattern. With the list closed /account/profile had 0 violations.
