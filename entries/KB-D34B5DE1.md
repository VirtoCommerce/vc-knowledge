---
id: KB-D34B5DE1
subject: In theme 2.66.0 the Mercury preset has the same colours as the default preset, in light and in dark
plane: experiential
question: Which theme preset is Mercury and does it differ from the default preset?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: client-app/config/settings_data.json
  - coordinate: Query.pageContext
evidence:
  - method: source
    deployment: vc-frontend@949f75879
    at: 2026-12-22T11:48:57.557Z
    by: session:d698420e
    who: ivan-kalachikov
---
In the vc-frontend source, mercury.json is byte-identical to default.json and mercury.dark.json to default.dark.json, and there is no preset-specific stylesheet for mercury. The preset name comes from whiteLabelingSettings.themePresetName of the page context, else from the current preset in settings_data.json. So a store without a white-labeling preset already shows the Mercury palette (primary-500 is #f99e24).
