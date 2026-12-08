---
id: KB-1BFFC7EB
subject: In vc-frontend dev the spacing additions (4.5, 17, 18, 19), screens and the shape and type scales live in client-app/ui-kit/tailwind-preset.ts; the root tailwind.config.ts only lists the preset and extends maxHeight
plane: experiential
question: Where does vc-frontend define its Tailwind spacing scale additions, breakpoints and design-token scales now?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend
anchors:
  - coordinate: /client-app/ui-kit/tailwind-preset.ts
  - coordinate: /client-app/ui-kit/presets/index.ts
evidence:
  - method: source
    deployment: vc-frontend@dev
    at: 2026-12-08T16:06:42.145Z
    by: session:56333833
    who: Lenajava1
---
Read at vc-frontend dev on 2026-12-08 (after PR 2674, VCST-6881..6925): tailwind.config.ts has presets [tw-elements plugin, uiKitPreset] and theme.extend containing only maxHeight (screen-60, screen-75). client-app/ui-kit/tailwind-preset.ts sets screens = BREAKPOINTS (xs 480, sm 640, md 768, lg 1024, xl 1280, 2xl 1500 px from ui-kit/constants/tailwind.ts), the palette (primary, secondary, info, success, warning, danger, neutral, accent, additional) as rgb(from var(--color-<name>-<shade>) ...), font size / line height / radius / shadow / weight / letter-spacing scales as var(--vc-<property>-<key>, <classic value>) tokens, and an extend.spacing block with 4.5 = 1.125rem, 17 = 4.25rem, 18 = 4.5rem, 19 = 4.75rem. Stock colour presets are in client-app/ui-kit/presets/ (8 light + 8 dark JSON: black-gold, default, mercury, purple-pink, watermelon, coffee, red, paprika); client-app/assets/presets/ keeps only index.ts. Classic leaves the --vc-* scale tokens unset (live: --vc-radius is .5rem, --vc-radius-md and --vc-font-size-sm are empty on a classic stand). Design soft (client-app/ui-kit/styles/designs/soft/_tokens.scss) sets --vc-radius 0.75rem, the two font families, and pagination, table, tab-switch-group, widget, container and frame component tokens, not the scale tokens. A script that parses theme.extend.spacing from the root tailwind.config.ts therefore finds none.
