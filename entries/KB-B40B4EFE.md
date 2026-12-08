---
id: KB-B40B4EFE
subject: In a punchout session the xAPI narrows me.contact.organizations to the current organization, so me.contact.organizations.totalCount is 1 and the storefront's multi-organization switcher is not rendered
plane: experiential
question: Why is there no organization switcher for a multi-organization buyer in a punchout session?
status: active
appliesTo:
  - axis: module
    value: virtocommerce.punchout
  - axis: surface
    value: storefront-ui
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.me
  - coordinate: /punchout/{id}
evidence:
  - method: source
    deployment: vc-module-punchout@ae66a89f
    at: 2026-12-08T17:09:54.597Z
    by: session:ef677d4e
    who: Lenajava1
---
Read in source, not seen live (Punchout.Enabled was off on the stand). vc-module-punchout@ae66a89f: PunchoutContactOrganizationsMiddleware (on the ProfileExperienceApi ContactOrganizationsContext pipeline) replaces DestinationOrganizationIds with only the CurrentOrganizationId when the principal's channelId claim is the punchout grant type. vc-module-profile-experience-api@2600ac34 ContactType.organizations then searches members by those ids and returns TotalCount of that result, so totalCount is 1. vc-frontend@be3fba7d useUser().isMultiOrganization is totalCount > 1, and bottom-header.vue filters the 'organizations' header item (organization-switcher.vue, data-test-id organizations-button) on it; the mobile multi-organisation menu is guarded the same way. No punchout-specific code in the frontend hides the switcher.
