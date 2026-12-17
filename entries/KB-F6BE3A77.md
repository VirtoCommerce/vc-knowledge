---
id: KB-F6BE3A77
subject: On theme 2.65.0-pr-2780 the applied-filter chip of the configurator Tyres list is white on #688198 at 12px bold, 4.05:1, an axe color-contrast violation in light and dark; the Apply button is 2.11:1
plane: experiential
question: Does the configurable PDP Tyres filter chip and Apply button pass colour contrast (WCAG 1.4.3) in light and dark?
status: active
appliesTo:
  - axis: feature
    value: product-configuration
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /products-with-options/{id}/{id}
evidence:
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.65.0-pr-2780-1e1d-1e1d5e6c; role=guest; browser=edge; axe=4.12.0
    defect: suspected
    at: 2026-12-17T16:13:45.829Z
    by: session:ca2dd75d
    who: ivan-kalachikov
---
Guest, Edge, 1440px, axe-core 4.12.0 (wcag2a/aa/21/22aa). Bike PDP, Tyres list, Filters, Brand Pirelli applied: .vc-chip--solid--secondary 'Pirelli' (white on #688198, 12px bold) reported 4.05:1 in light and dark. The filters popover Apply button (white on #f99e24) 2.11:1, same as the header Sign in button, so a theme-wide primary colour. Rider kit step-number badge white on #688198 is 4.05:1 in light (axe incomplete, computed by hand), dark text on it 4.86:1 in dark. The mobile configuration bar and Details sheet had no contrast violations in light or dark.
