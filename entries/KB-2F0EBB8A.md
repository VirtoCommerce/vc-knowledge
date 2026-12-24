---
id: KB-2F0EBB8A
subject: The storefront theme queries Query.themeSnapshot on every page load whenever its site_builder_enabled setting is true (the default since vc-frontend#2698); the field exists only with the VirtoCommerce.SiteBuilder module, so a stand without it answers 400 FIELDS_ON_CORRECT_TYPE on every page
plane: experiential
question: Why does every storefront page load issue a themeSnapshot GraphQL query that answers 400?
questions:
  - text: Which module provides Query.themeSnapshot?
  - text: Can Site Builder be installed next to Page Builder?
  - text: Why is there a console 400 on every storefront page after the theme update?
status: active
appliesTo:
  - axis: layer
    value: graphql-xapi
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: POST /graphql
  - coordinate: Query.themeSnapshot
evidence:
  - method: observation
    deployment: vcst_qa
    build: 8dee15e018914613
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764; module:VirtoCommerce.PageBuilderModule=3.1042.0; module:VirtoCommerce.SiteBuilder=absent; setting:theme.site_builder_enabled=true
    at: 2026-12-23T21:04:18.893Z
    by: session:f6ace894
    note: "distinct: KB-078698B7 records the 400 as an unexplained suspected defect; this entry states its cause (theme default site_builder_enabled=true with the Site Builder module absent, and Site Builder being incompatible with Page Builder)."
---
On vcst_qa (Platform 3.1120.0, theme 2.66.0-alpha.2764, VirtoCommerce.PageBuilderModule 3.1042.0, no VirtoCommerce.SiteBuilder) the first POST /graphql of every storefront page load is the ThemeSnapshot query and answers HTTP 400 FIELDS_ON_CORRECT_TYPE ("Query has no field themeSnapshot"); pages still render and the rest of the smoke suite passed. The theme sends it whenever settings_data.json site_builder_enabled is true; vc-frontend#2698 (VCST-6950) made true the default. Query.themeSnapshot is defined by vc-module-site-builder (ThemeSnapshotType). Site Builder 3.1006.0 declares VirtoCommerce.PageBuilderModule incompatible in module.manifest and its docs say it replaces Page Builder, so a stand that keeps Page Builder cannot get the field. Whether the theme should send the query without the module is an open question to the frontend team.
