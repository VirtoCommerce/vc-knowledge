---
id: KB-FC2F10B4
subject: In dark mode the checked VcTabSwitch segment (Preferences menu Appearance switch, catalog Grid/List and Sort tabs) has the same fill as the surface behind it; only label and icon colour mark the selection
plane: experiential
question: How does the storefront show the selected option of the Preferences menu Appearance switch (Light/Dark/System) in dark mode?
questions:
  - text: Is the selected segment of a VcTabSwitch visible in dark mode?
  - text: What does the checked state of the tab switch look like on the catalog Sort tabs in dark mode?
  - text: Why does the selected Appearance option in the Preferences menu look the same as the others in dark mode?
  - text: What colour does the vc-tab-switch checked segment use and does it match the popover background?
status: active
appliesTo:
  - axis: component
    value: vc-tab-switch
  - axis: mode
    value: dark
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /Dark/System
evidence:
  - method: observation
    deployment: vcst_dev
    build: 5816fbf1e12fbada
    conditions: theme=2.66.0-pr-2606-3868-3868a6c1; preset=mercury.dark; design=classic; role=guest; viewport=1920x1080
    at: 2026-12-18T08:39:45.745Z
    by: session:5d0cfb8c
    who: ivan-kalachikov
---
Guest, Chrome 1920x1080, theme 2.66.0-pr-2606 (Mercury dark preset, classic design). Preferences pill -> Appearance -> Dark, pointer moved away. The checked .vc-tab-switch__button has background #1c1e23, identical to the popover content (#1c1e23, 1.00:1); its 1px border #2b2d34 is the same on all three segments; its shadow is shadow-md (two layers of 10% black), invisible on near-black. Selected vs unselected differ only by label colour #f7f8fa vs #9ba0ac (2.46:1) and icon colour orange #f99e24 vs grey #9ba0ac (1.24:1); font weight is bold in both. In Light the checked segment is #ffffff on a #ffffff popover (also 1.00:1) and the shadow is what lifts it; label #0a0a0a vs #737373 (4.18:1). On the catalog page in dark the Grid/List view switcher and the Sort tabs use the same component: checked #1c1e23 on page #121317 (1.11:1); the Sort tabs have no icon, so their state is label colour only. Source (vc-frontend at the PR head and at dev before it): vc-tab-switch.vue paints the checked segment with additional-50 plus shadow-md, and preferences-menu.vue paints the popover with additional-50, so the two always match; the PR only changed the dark additional-50 value (#0a090b -> #1c1e23), the ratio was 1.00:1 before it too. A read with the pointer still over the clicked button shows the hover colour (accent blue icon), not the checked colour.
