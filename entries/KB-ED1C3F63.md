---
id: KB-ED1C3F63
subject: "An operator whose loginOnBehalf comes only from an organization-scoped role can impersonate a user of another organization: the impersonate grant does not apply the role's organization scope"
plane: experiential
question: Can a storefront operator whose loginOnBehalf comes from an organization-scoped role (OrganizationMembership) impersonate a user from a different organization via POST /connect/token grant_type=impersonate?
questions:
  - text: Is login on behalf limited to the operator's own organization?
  - text: Does an org-scoped Organization maintainer role let you impersonate users in other companies?
  - text: Cross-organization impersonation from the storefront
concepts:
  - id: impersonation
  - id: organization-membership
status: active
appliesTo:
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /connect/token
  - coordinate: /account/impersonate/{id}
evidence:
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: role=Organization maintainer (org-scoped only); state:target=member of a different organization
    at: 2026-10-29T10:55:35.790Z
    by: session:423e9746
    who: Lenajava1
    note: "distinct: KB-28DB8660 is an operator with a GLOBAL role holding loginOnBehalf, which the platform docs say is unrestricted. This entry is an operator whose loginOnBehalf comes ONLY from an organization-scoped role (OrganizationMembership), which the storefront docs describe as limited to colleagues in the same organization."
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    conditions: platform=3.1108.0-pr-3191-97ad; role=Organization maintainer (org-scoped only)
    at: 2026-12-04T07:29:11.304Z
    by: session:74428e8d
    bodyHash: 6e072e763f29
    who: kutasinaelena
    contradicts: true
    contested: platform 3.1108.0-pr-3191-97ad vs 3.1090.0
    note: "On Platform 3.1108.0-pr-3191 an org-role-only loginOnBehalf (a fresh Organization maintainer in TechFlow) is refused for EVERY target, including the other-organization user: storefront silent call to /connect/token answered 403 insufficient_access (ID2095) with no token, and REST with the maintainer's own token the same (checklist A1, A2); an own-organization member was refused too (X19). The refusal is the scoped-only rule, not an organization check. The old-build claim holds only without vc-platform#3191."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; store=B2B-store; role=Organization maintainer via org membership only
    at: 2026-12-09T17:59:24.130Z
    by: session:f8a33924
    bodyHash: 6e072e763f29
    who: Lenajava1
    contradicts: true
    contested: role Organization maintainer via org membership only vs Organization maintainer (org-scoped only); platform 3.1111.0 vs 3.1090.0
    note: "2026-12-09 on vcst_qa platform 3.1111.0: an org maintainer whose loginOnBehalf comes only from the Organization maintainer role on its org membership (global roles empty) clicked /company/members Actions -> Login on behalf -> OK for a member of its OWN organization; POST /connect/token grant_type=impersonate answered 403 with empty body and WWW-Authenticate insufficient_access (ID2095); the storefront went to /403 'Access denied'. The org-scoped role no longer grants impersonation on this stand even for a same-org target, matching the earlier dispute on 3.1108.0-pr-3191."
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: platform=3.1112.0; module:VirtoCommerce.Customer=3.1038.0; module:VirtoCommerce.Store=3.1020.0; theme=3.5.0-pr-55-e04d-e04d5986; store=B2B-store; role=Organization maintainer (org membership only)
    at: 2026-12-14T14:04:22.374Z
    by: session:c66a22dd
    bodyHash: 6e072e763f29
    who: ivan-kalachikov
    contradicts: true
    contested: role Organization maintainer (org membership only) vs Organization maintainer (org-scoped only); platform 3.1112.0 vs 3.1090.0
    note: "2026-12-14 on platform 3.1112.0 (contains vc-platform#3191): the org maintainer whose loginOnBehalf comes only from its organization membership role (global roles empty; token permission claim plain 'platform:security:loginOnBehalf') was refused POST /connect/token grant_type=impersonate 403 insufficient_access (ID2095), empty body, for a member of its OWN organization (single-org and two-org targets alike); storefront /403, sign-in log Impersonation Forbidden. On builds with #3191 an org-scoped grant reaches nobody, so the cross-organization 200 in this entry holds only for builds without #3191."
---
On vcst_qa on 2026-10-29: the operator @td(IMPERSONATION_ADMIN) is a non-admin Customer. Its role Organization maintainer, which carries platform:security:loginOnBehalf, is assigned only org-scoped, through an OrganizationMembership on ORG-002; the seed keeps B2B roles off the account's global roles. It signed in on the storefront and opened /account/impersonate/{userId} for @td(OTHER_ORG_USER), a Purchasing agent of a different organization (ORG-003) with no ORG-002 membership. POST /connect/token grant_type=impersonate&user_id=<target> returned 200. The storefront reloaded with the header 'Impersonation Operator logged in as <target>' and showed the target's organization. So the organization scope of an org-scoped loginOnBehalf is not applied to the impersonate target. In source: the Customer OrganizationIdClaimProvider adds the current organization's org-scoped role permissions to the access token as plain permission claims, and the platform impersonate grant checks loginOnBehalf with AuthorizeAsync(User, null, ...) and the target only for existence. The VirtoOZ storefront user guide (Company Members, Log in on behalf of company member) describes login on behalf by an organization member as acting 'as a colleague in the same organization'. A GLOBAL loginOnBehalf holder reaching any user is documented as intended (KB-28DB8660, the platform docs warning). Not marked as a defect: no product decision yet.
