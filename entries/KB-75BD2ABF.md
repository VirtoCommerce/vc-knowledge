---
id: KB-75BD2ABF
subject: In the new Admin the 'Automatic links' widget appears only on virtual-catalog categories; a physical category mapped into a virtual catalog shows Links but no Automatic links
plane: experiential
question: Which Admin category blades show the Automatic links widget?
questions:
  - text: Where is the Automatic links widget in the Admin category blade?
  - text: What columns does the Admin Links blade show for a product or category linked to a virtual catalog?
status: active
appliesTo:
  - axis: module
    value: catalog
  - axis: surface
    value: admin-spa
anchors:
  - coordinate: /catalog/catalog-category/{id}
  - coordinate: GET /api/catalog/categories/{id}
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: module:VirtoCommerce.Catalog=3.1055.0-alpha.2598
    at: 2026-12-01T11:28:31.327Z
    by: session:25a33e28
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: module:VirtoCommerce.Catalog=3.1055.0-alpha.2598; module:VirtoCommerce.AdminShell=3.1101.0
    at: 2026-12-01T13:00:38.231Z
    by: session:25a33e28
    bodyHash: 024991064de3
    who: kutasinaelena
    note: "Re-observed on virtual catalog 'Electronics virtual' category: More widgets lists Automatic links, Index up to date, Tags (0). The Automatic links entry shows no count badge when the category has no query."
---
vc-shell Admin, route #/catalog/catalog-category/{id}: a physical-catalog category linked into a virtual category showed widgets Descriptions, SEO, Links (1), Assets and under More widgets only 'Not indexed' - no Automatic links. The virtual catalog's category showed Descriptions, SEO, Links, Assets and under More widgets 'Automatic links', 'Not indexed', 'Tags'. Products have no Automatic links widget. The Links blade (product or category) lists rows with columns Catalog | Category | Type ('Linked') | Priority, toolbar 'Link to virtual catalog' + Delete; the widget count equals links[] of GET /api/catalog/products/{id} or GET /api/catalog/categories/{id}; clicking a row neither navigates nor opens a blade.
