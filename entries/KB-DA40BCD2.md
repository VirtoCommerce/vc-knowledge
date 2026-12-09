---
id: KB-DA40BCD2
subject: The vc-frontend organization switcher changes the current organization through a new POST /connect/token followed by a full page reload, not through a GraphQL mutation; the company pages then read data via GetOrganizations (me), GetOrganizationContacts / GetOrganizationContactRoles / GetAssignableCompanyRoles (organization) and GetCurrentOrganizationAddresses.
plane: experiential
question: What requests does the storefront send when a multi-organization user switches organization, and which GraphQL root fields do the company pages use?
questions:
  - text: Does the storefront organization switcher call any GraphQL mutation?
  - text: Does the storefront company members page use the root organizations or contacts queries?
  - text: Is the multi-company storefront flow affected by disabling admin-copy xProfile fields such as user, role, organizations, contacts?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend
anchors:
  - coordinate: POST /connect/token
  - coordinate: /company/members
  - coordinate: /company/info
  - coordinate: Query.organization
  - coordinate: Query.me
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: ca35e8392855846a
    conditions: theme=2.64.0-pr-2762-8547-8547691d; role=Organization maintainer; organizations=2
    at: 2026-12-09T15:40:01.496Z
    by: session:9510b946
    who: Dan-BV
---
Signed in on the storefront (password sign-in) as a contact belonging to two organizations, opened the header Organizations switcher (both orgs listed), switched to the other org, opened /company/info, /company/members, /account/profile, switched back and reopened the same pages. Captured HAR: each switch issued POST /connect/token (200) and the page reloaded; no GraphQL mutation was sent. 112 GraphQL POSTs over the session, operations: InitializeApplication, GetStorePlugins, GetPageContext, GetMenu, GetShortCart, GetCategory, GetPasskeyRequestOptions, GetMe, GetCurrentOrganizationAddresses, GetSearchHistory, GetPushMessages, getPageDocument, CompareList, SearchProducts, GetOrganizations (root me), GetFileUploadOptions, GetOrganizationContactRoles / GetAssignableCompanyRoles / GetOrganizationContacts (root organization). None used root user, role, organizations, contacts, checkUsernameUniqueness or the createUser/updateUser/deleteUsers/updateRole/createContact/createOrganization/deleteContact mutations; no response carried errors[] (no NOT_SUPPORTED, no Forbidden). Header, Company info name and Company members roster followed the switched organization each time.
