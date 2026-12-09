---
id: KB-4EDC989E
subject: xAPI resolves a contact's current organization from contact.organizations, not from the OrganizationMembership entity
plane: experiential
question: Why does Query.me return contact.organizationId null for a user who has an Approved OrganizationMembership?
questions:
  - text: Why does a user with an approved company membership show no company on the storefront?
  - text: Query.me contact.organizationId null Approved OrganizationMembership
  - text: Does xAPI read the current organization from contact.organizations or OrganizationMembership?
  - text: What happens to organizationId for a locked membership with the organization in contact.organizations?
  - text: Why do organization-mode loyalty balances fall back to personal scope for a seeded member?
concepts:
  - id: organization-membership
  - id: organization
  - id: contact
status: active
appliesTo:
  - axis: module
    value: customer
  - axis: surface
    value: xapi
  - axis: surface
    value: rest
anchors:
  - coordinate: Query.me
  - coordinate: GET /api/members/{id}
  - coordinate: PUT /api/members
  - coordinate: POST /api/customer/organization-memberships/search
evidence:
  - method: observation
    deployment: vcst_qa
    at: 2026-10-01T08:48:19.161Z
    by: session:4b2eac5d
    who: Lenajava1
    build: 7b7404aab478a7c7
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    at: 2026-10-05T07:19:20.066Z
    by: session:51fcfb97
    who: kutasinaelena
    note: "seed-edge-cases multi-org: 11 Approved memberships + empty contact.organizations -> after PUT /api/members adding the 11 ids, Query.me returned organizationId + organizations.totalCount=11"
    build: 59983c56933fe571
    buildFrom: deploy-history
  - method: observation
    deployment: vcptcore_qa
    at: 2026-10-28T15:27:57.218Z
    by: session:44c579c3
    bodyHash: d46a5065614f
    who: Aleksandra-Mitricheva
    note: Two storefront buyers with an Approved unlocked OrganizationMembership and an empty contact.organizations got a 200 token (storeId grant) and Query.me contact.organizationId=null, organizations.items=[]. After PUT /api/members adding the org id to contact.organizations, the same grant gave organizationId = that org and a one-item organizations list.
  - method: observation
    deployment: virtostart
    build: 8f3b3fdd36b67c83
    conditions: store=B2B-store
    at: 2026-11-17T13:24:30.245Z
    by: session:521b9a19
    bodyHash: d46a5065614f
    who: Lenajava1
    note: "2026-11-17: a contact created with POST /api/members carrying organizations:[orgId], then an account + Approved membership with a Purchasing agent role, got Query.me contact.organizationId = that organization on its first storeId password grant."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; store=B2B-store
    at: 2026-12-09T19:56:29.479Z
    by: session:d4333708
    bodyHash: d46a5065614f
    who: Lenajava1
    note: "2026-12-09: contacts created with POST /api/members carrying organizations:[orgId] and status Approved, then an account and an Approved membership (Organization employee / maintainer), got Query.me contact.organizationId = that organization on their first storeId password grant (8 accounts, two organizations)."
---
On a Customer module that has the OrganizationMembership entity (POST /api/customer/organization-memberships/search), a storefront user with an Approved, unlocked membership to an organization still got me.contact.organizationId = null and an empty me.contact.organizations list, because the contact's own organizations array (GET /api/members/{contactId}) was empty. A working organization account had the organization in both places. Adding the organization id to contact.organizations with PUT /api/members made xAPI resolve it as the current organization immediately. A locked membership (isLocked=true) with the organization in contact.organizations lists the organization but leaves organizationId null. Consequence: a seeder or test that creates only the membership leaves the user organization-less on the storefront, and org-scoped features (for example organization-mode loyalty balances, which read the ambient session organization) silently fall back to the personal scope.
