---
id: KB-EF83E04F
subject: "On vc-frontend-next 3.5.0 the store's White Labeling preset does not recolour the storefront: B2B-store's whiteLabelingSettings answers themePresetName coffee while the page keeps the pinned paprika preset"
plane: experiential
question: Does the store's white-labeling theme preset change the storefront colours on vc-frontend-next 3.5.0?
questions:
  - text: Which preset does vc-frontend-next apply when whiteLabelingSettings names a preset?
  - text: Is the paprika preset pinned on vc-frontend-next?
status: active
appliesTo:
  - axis: feature
    value: white-labeling
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: Query.whiteLabelingSettings
  - coordinate: Query.pageContext
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store; setting:WhiteLabeling.WhiteLabelingEnabled=false; setting:design=soft
    at: 2026-12-14T11:16:32.841Z
    by: session:c66a22dd
    who: ivan-kalachikov
---
Guest on B2B-store home. GetPageContext answered whiteLabelingSettings.themePresetName "coffee" (plus store favicons). The store setting WhiteLabeling.WhiteLabelingEnabled reads false (admin REST /api/stores/B2B-store). The page rendered html data-preset="paprika", --color-primary-500 #e5451c, --color-secondary-500 #8d6f57, --color-accent-500 #2a6ba3, body font Inter. In the deployed bundle themePresetName is exposed by the white-labeling composable and listed only in the fields the designer reports as set by white labeling; no preset switch was observed. Caveat: with WhiteLabelingEnabled false this observation alone does not separate 'paprika pinned by the theme' from 'white labeling switched off'.
