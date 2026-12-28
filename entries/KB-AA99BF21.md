---
id: KB-AA99BF21
subject: The /cart Select address popup offers no 'Add New' to an organization member without the organization-edit permission
plane: experiential
question: Why is there no Add New button in the Select address popup on /cart for a company buyer?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=3.6.0-pr-62-39bb-39bb7b46; role=organization member without edit permission
    at: 2026-12-28T11:37:54.939Z
    by: session:16049610
    who: ivan-kalachikov
---
As an organization member with only the organization view permission, 'select a shipping address' on /cart opened the Select address popup listing the organization's saved address with only Cancel and OK; there was no Add New. In the theme's select-address-modal the button is rendered for organization addresses only when the user can edit the organization (xApi CanEditOrganization).
