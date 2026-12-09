---
id: KB-B8EDAD02
subject: An OrganizationMembership's status round-trips through a full-row PUT, and lock/unlock act on it by membership id; contact currentOrganizationId is set through PUT /api/members
plane: experiential
question: How do I set one organization membership of a multi-org contact to Invited/Rejected/Deleted or locked, and pin the contact's current organization, through REST?
questions:
  - text: Which REST call changes an organization membership status?
  - text: How do I lock a single organization membership of a contact?
  - text: How do I set a contact's current organization via the admin API?
status: active
appliesTo:
  - axis: module
    value: customer
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /api/customer/organization-memberships/{id}/lock
  - coordinate: PUT /api/customer/organization-memberships/{id}
  - coordinate: PUT /api/members
evidence:
  - method: observation
    deployment: vcst_qa
    build: d70745c02c9df3fe
    conditions: module:VirtoCommerce.Customer=3.1030.0
    at: 2026-10-23T11:39:43.414Z
    by: session:7ed484a4
    who: kutasinaelena
  - method: observation
    deployment: vcst_qa
    at: 2026-10-26T18:57:26.040Z
    by: session:7ed484a4
    bodyHash: 78954f88e40d
    who: kutasinaelena
    note: "Re-observed 2026-10-26 in the MFA creator proof: lock→isLocked true, unlock→false, PUT status Invited then Approved read back, PUT /api/members currentOrganizationId read back."
  - method: observation
    deployment: vcptcore_qa
    build: 023779f193646d5e
    conditions: module:VirtoCommerce.Customer=3.1032.0-pr-324-b30b
    at: 2026-11-02T22:38:15.408Z
    by: session:75d360f6
    bodyHash: 78954f88e40d
    who: Aleksandra-Mitricheva
    note: "Re-observed 2026-11-03: GET /api/members/{contactId}, set currentOrganizationId to an org the contact holds a membership in, PUT /api/members read back the pin; setting it back to null read back null."
  - method: observation
    deployment: vcst_qa
    build: 000c0dc2e8d9b91b
    conditions: module:VirtoCommerce.Customer=3.1032.0
    at: 2026-11-05T11:21:00.003Z
    by: session:9526e78f
    bodyHash: 78954f88e40d
    who: Lenajava1
    note: "Re-observed 2026-11-05: a full-row GET then PUT /api/customer/organization-memberships/{id} that changed only the roles array (added a second role) read back status=Approved, isLocked=true and lockoutEnd unchanged on a membership-locked row, so the full-row PUT preserves status and lock state."
  - method: observation
    deployment: vcptcore_regression
    build: 9648699210e92bd7
    conditions: platform=3.1076.13; module:VirtoCommerce.Customer=3.1029.1
    at: 2026-11-10T07:14:49.373Z
    by: session:cb5a6bb9
    bodyHash: 78954f88e40d
    who: Aleksandra-Mitricheva
    note: "Full-row PUT status Invited/Rejected/Deleted/Approved/null round-tripped; lock/unlock by membership id; PUT /api/contacts currentOrganizationId/defaultOrganizationId read back (204). PUT with an out-of-contract status -> 400 \"Status must be one of: Invited, Approved, Rejected, Deleted.\""
  - method: observation
    deployment: vcptcore_qa
    build: 0cc4509a0a367a9d
    at: 2026-11-10T12:37:38.026Z
    by: session:d48cff00
    bodyHash: 78954f88e40d
    who: Aleksandra-Mitricheva
    note: "2026-11-10: full-row PUT of a membership status Invited/Rejected/Deleted/null/Approved and isLocked true/false round-tripped (read back through me.contact.organizations myStatusInOrganization / isLockedForCurrentUser)."
  - method: observation
    deployment: vcptcore_qa
    build: 95336e679e821667
    at: 2026-11-11T11:00:11.220Z
    by: session:cfd2d319
    bodyHash: 78954f88e40d
    who: Aleksandra-Mitricheva
    note: "2026-11-11: POST .../organization-memberships/{id}/lock read back isLocked=true (status stayed Approved); /unlock read back isLocked=false; sibling memberships untouched. Admin token from a bare password grant."
  - method: observation
    deployment: vcst_qa
    build: 2b7c46e6924efca5
    conditions: module:VirtoCommerce.Customer=3.1033.0
    at: 2026-11-23T08:20:41.492Z
    by: session:7ce2b8e4
    bodyHash: 78954f88e40d
    who: Lenajava1
    note: "2026-11-23 vcst: POST /api/customer/organization-memberships/{id}/lock {lockoutEnd:null} -> 200, GET .../{id} isLocked=true status Approved, xAPI isLockedForCurrentUser true; POST .../{id}/unlock with NO body -> 200, isLocked=false. Sibling memberships untouched."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; module:VirtoCommerce.Customer=3.1038.0
    at: 2026-12-09T19:52:11.725Z
    by: session:d4333708
    bodyHash: 78954f88e40d
    who: Lenajava1
    note: "2026-12-09: fresh contact organizations=[A,B], one Approved membership row per org; POST .../{id}/lock {lockoutEnd:null} on B read back isLocked=true (status Approved, A untouched), POST .../unlock (no body) read back false; GET /api/members/{id} + PUT /api/members with currentOrganizationId=A (and in a second run =B) read back the pin, and the password grant's organization_id claim equalled the pinned org both times."
---
On vcst_qa 2026-10-23 (Customer 3.1030.0), for a fresh AGENT-TEST contact created with organizations=[A,B] and one membership row per org (POST /api/customer/organization-memberships with an org-scoped role): POST /api/customer/organization-memberships/{id}/lock with {lockoutEnd:null} read back isLocked=true, POST .../{id}/unlock read back isLocked=false; GET the row then PUT /api/customer/organization-memberships/{id} with the whole row and status=Invited read back Invited, and the same PUT with Approved restored it. GET /api/members/{contactId}, set currentOrganizationId, PUT /api/members read back the new currentOrganizationId. The other membership was untouched.
