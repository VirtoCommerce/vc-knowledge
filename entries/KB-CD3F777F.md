---
id: KB-CD3F777F
subject: Catalog category sidebar rows have a near-invisible hover background (about 1.05:1) and no active-row highlight
plane: experiential
question: Is the hovered row in the catalog category sidebar visibly distinct from the panel?
questions:
  - text: category-selector hover contrast dark mode
  - text: catalog sidebar subcategory hover colour
  - text: Does the catalog category sidebar highlight the current category?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /bolts
evidence:
  - method: observation
    deployment: vcst_dev
    build: 5816fbf1e12fbada
    conditions: theme=2.66.0-pr-2606-3868-3868a6c1; preset=default
    defect: suspected
    at: 2026-12-18T08:33:42.013Z
    by: session:5d0cfb8c
    who: ivan-kalachikov
  - method: observation
    deployment: vcst_dev
    build: 8390ce3ebf33588e
    conditions: theme=2.66.0-pr-2606-bda2-bda27b2e; preset=default; mode=dark
    at: 2026-12-18T11:42:02.499Z
    by: session:5d0cfb8c
    bodyHash: e0d55f6960ca
    who: ivan-kalachikov
    contradicts: true
    contested: theme 2.66.0-pr-2606-bda2-bda27b2e vs 2.66.0-pr-2606-3868-3868a6c1; theme 2.66.0-pr-2606-bda2-bda27b2e vs 2.66.0-pr-2606-3868-3868a6c1; virtocommerce.xorder 3.1022.0-pr-63-02a2 vs 3.1022.0-pr-63-7413
    note: "On the next build of PR #2606 (theme 2.66.0-pr-2606-bda2-bda27b2e), in dark mode on the Default/Mercury preset, the hovered row of the catalog category sidebar (a.category-selector__child / __parent) is now distinct: the hover background is a color-mix of neutral-100 and neutral-950 at 10%, which gives 1.56:1 against the panel (it was 1.05:1). The PR adds a dark stylesheet, assets/styles/dark/shared/catalog/category-selector.scss. Light mode was not re-measured, and the PR leaves light styles unchanged, so the light 1.04:1 and the missing active-row highlight are presumably still current."
---
On a category page (/bolts) the sidebar lists child categories as a.category-selector__child links, which are not VcMenuItem. On hover a row gets bg-neutral-50. Dark mode, Mercury/default preset: #202227 on panel #1c1e23, 1.05:1. Light mode: #fafafa on #ffffff, 1.04:1. Hovered rows are therefore practically indistinguishable from the panel, and no row is marked as active. The VcMenuItem hover/active lift from vc-frontend PR #2606 (account navigation, 1.62:1) does not apply to this component.
