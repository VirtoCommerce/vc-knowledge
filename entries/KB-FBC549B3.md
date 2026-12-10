---
id: KB-FBC549B3
subject: Customer module 3.1011.4 (bundle v15) registers no Customer.OrganizationRolesWhitelist / Customer.MembershipRolesWhitelist settings and has no Customer > Roles settings group
plane: experiential
question: Are the Customer organization/membership roles whitelist settings available on bundle v15 (Customer 3.1011.4)?
questions:
  - text: Does Admin Settings > Customer show a Roles group on stable bundle v15?
  - text: Is VCST-5239 roles whitelist deployed on vcptcore stable?
status: active
appliesTo:
  - axis: auth
    value: admin
  - axis: surface
    value: admin-spa
  - axis: surface
    value: rest-api
anchors:
  - coordinate: GET /api/platform/settings/modules/VirtoCommerce.Customer
  - coordinate: GET /api/platform/settings/{id}
evidence:
  - method: observation
    deployment: vcptcore_stable
    build: 141e86395e4125fc
    conditions: platform=3.1039.24; module:VirtoCommerce.Customer=3.1011.4
    at: 2026-12-10T12:37:40.993Z
    by: session:6cb0e3fd
    who: Dan-BV
---
With an admin token, GET /api/platform/settings/Customer.OrganizationRolesWhitelist and .../Customer.MembershipRolesWhitelist both answer HTTP 500 'Setting with name ... is not registered'. GET /api/platform/settings/modules/VirtoCommerce.Customer lists only groups Customer|General and Customer|Statuses, no role-related setting. In the Admin SPA Settings blade the Customer node shows only General and Statuses. The roles-whitelist feature (VCST-5239) is therefore absent from this Customer version; cases needing it cannot run on bundle v15.
