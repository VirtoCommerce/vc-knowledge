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
---
On a category page (/bolts) the sidebar lists child categories as a.category-selector__child links, which are not VcMenuItem. On hover a row gets bg-neutral-50. Dark mode, Mercury/default preset: #202227 on panel #1c1e23, 1.05:1. Light mode: #fafafa on #ffffff, 1.04:1. Hovered rows are therefore practically indistinguishable from the panel, and no row is marked as active. The VcMenuItem hover/active lift from vc-frontend PR #2606 (account navigation, 1.62:1) does not apply to this component.
