---
id: KB-40FFEEB3
subject: "Dark mode, Default/Mercury preset on vc-frontend PR #2606: the VcEmptyView icon-on-plate icon is invisible on its plate (about 1.01:1)"
plane: experiential
question: Is the icon of a VcEmptyView icon-on-plate empty state visible in dark mode on the Default/Mercury preset?
questions:
  - text: Why is the empty-state icon not visible in dark mode on the product page variations block?
  - text: What colour does the dark empty-view icon resolve to when additional-950 is black?
  - text: Does 'No variations match these filters' show its icon in the dark theme?
status: active
appliesTo:
  - axis: feature
    value: dark-theme
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /catalog/catalog-product/{id}
evidence:
  - method: observation
    deployment: vcst_dev
    build: 8390ce3ebf33588e
    conditions: theme=2.66.0-pr-2606-bda2-bda27b2e; preset=default; mode=dark
    defect: suspected
    at: 2026-12-18T11:34:12.132Z
    by: session:5d0cfb8c
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: c90f29125dd2e924
    conditions: theme=2.66.0-pr-2606-30c0-30c03566; preset=default; mode=dark
    at: 2026-12-18T13:57:11.328Z
    by: session:5d0cfb8c
    bodyHash: 599c1556dfad
    who: ivan-kalachikov
    contradicts: true
    contested: theme 2.66.0-pr-2606-30c0-30c03566 vs 2.66.0-pr-2606-bda2-bda27b2e; theme 2.66.0-pr-2606-30c0-30c03566 vs 2.66.0-pr-2606-bda2-bda27b2e; virtocommerce.xorder 3.1022.0-pr-63-525d vs 3.1022.0-pr-63-02a2
    note: "On the next build of PR #2606 (theme 2.66.0-pr-2606-30c0-30c03566), dark Default/Mercury: the dark empty-view icon mixes toward neutral-950 instead of additional-950. PDP \"No variations match these filters\" icon #bec8d3 on plate #2d343d = 7.42:1 (was 1.01:1); all 8 colours sm/md ≥ 6.54:1; search no-results at 390px 7.42:1; xl drawings (404, empty cart) light parts #f7f8fa. Still true for the earlier build bda27b2e."
  - method: observation
    deployment: vcst_dev
    build: a78c8490d2195c03
    conditions: theme=2.66.0-pr-2606-30c0-30c03566; preset=default; mode=dark; setting:WhiteLabeling.WhiteLabelingEnabled=false
    at: 2026-12-18T14:33:36.936Z
    by: session:5d0cfb8c
    bodyHash: 599c1556dfad
    who: ivan-kalachikov
    contradicts: true
    contested: theme 2.66.0-pr-2606-30c0-30c03566 vs 2.66.0-pr-2606-bda2-bda27b2e; theme 2.66.0-pr-2606-30c0-30c03566 vs 2.66.0-pr-2606-bda2-bda27b2e; virtocommerce.xorder 3.1022.0-pr-63-525d vs 3.1022.0-pr-63-02a2
    note: "Theme 2.66.0-pr-2606-30c0-30c03566, Default/Mercury, dark, guest, search no-results at 390px: .vc-empty-view__icon color(srgb 0.744 0.786 0.827) = #bec8d3 on .vc-empty-view__plate (48x48) #2d343d = 7.46:1, so the icon is visible; the 1.01:1 behaviour is gone on this build."
---
On a PDP whose variations block shows the empty state "No variations match these filters" (VcEmptyView, icon-on-plate media, secondary, md), dark mode on the Default/Mercury preset, theme 2.66.0-pr-2606-bda2-bda27b2e: icon stroke #2a343d on plate #2d343d = 1.01:1, the icon cannot be seen; the plate is 1.32:1 on the panel #1c1e23. The dark token is --vc-empty-view-<color>-icon: color-mix(<color>-500 40-45%, var(--color-additional-950)) for all 8 colours. On dev the Default dark preset sets additional-950 to #eceaef, so the mix is light (about #b7c0cc) and visible; PR #2606 sets additional-950 to #000000 in the dark presets, so the mix goes toward black. The empty-view rule came in with dev, the palette change with the PR; the combination on the PR build is what fails.
