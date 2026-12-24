---
id: KB-EDFF73A1
subject: On platform builds with vc-platform#3191, an operator whose loginOnBehalf comes only from an organization-scoped role is refused by the impersonate grant for every target, own-organization members included; this is the documented scoped-permission rule, not an organization check
plane: experiential
question: Why does an organization maintainer get 403 insufficient_access from POST /connect/token grant_type=impersonate when logging in on behalf of a member of its own organization?
questions:
  - text: Is the 403 on Login on behalf from Company members for an org-scoped operator a bug or by design?
  - text: Does an org-scoped loginOnBehalf role allow impersonating colleagues of the same organization after the scoped login-on-behalf change?
  - text: Which loginOnBehalf scopes does the impersonate grant accept on the platform?
  - text: Why does Company members Login on behalf end on /403 Access denied?
status: active
appliesTo:
  - axis: grant
    value: impersonate
  - axis: role
    value: organization-scoped
  - axis: surface
    value: rest
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: POST /connect/token
  - coordinate: /company/members
  - coordinate: /account/impersonate/{id}
  - coordinate: GET /api/platform/security/permissions
evidence:
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: platform=3.1112.0; module:VirtoCommerce.Customer=3.1038.0; module:VirtoCommerce.Store=3.1020.0; theme=3.5.0-pr-55-e04d-e04d5986; store=B2B-store; role=Organization maintainer (org membership only)
    at: 2026-12-14T14:04:44.192Z
    by: session:c66a22dd
    who: ivan-kalachikov
    note: "distinct: KB-1BA1478E is an operator with NO loginOnBehalf; KB-86A610D3 is an operator holding a STORE-scoped grant (and only says an extra unscoped org grant does not widen it); KB-ED1C3F63 is the pre-#3191 cross-org 200. This entry is the operator whose ONLY loginOnBehalf is an organization-scoped role on a #3191 build: refused for its own organization's members too, documented as intended, with the org scope pending (VCST-7177)."
  - method: observation
    deployment: vcst_qa
    build: 8d1ef76060792825
    at: 2026-12-23T23:23:03.595Z
    by: session:f6ace894
    bodyHash: b759275b67df
    note: "Observed on Platform 3.1120.0 / theme 2.66.0-alpha.2764: Organization maintainer (org-scoped loginOnBehalf) refused 403 insufficient_access for own-org member, other-org member and many-orgs user; storefront form flow lands /403."
  - method: observation
    deployment: vcst_qa
    build: 8d1ef76060792825
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764; store=B2B-store; role=Organization maintainer (org membership)
    at: 2026-12-23T23:50:09.997Z
    by: session:f6ace894
    bodyHash: b759275b67df
    note: "2026-12-23: org maintainer (token carries unscoped platform:security:loginOnBehalf) -> Company members -> Login on behalf -> confirmation dialog -> OK: POST /connect/token impersonate 403 insufficient_access ID2095, storefront /403 Access denied, operator stays itself. Cancel sends no /connect/token. The action is still offered in the members dropdown."
---
On vcst_dev 2026-12-14 (platform 3.1112.0, Customer 3.1038.0, Store 3.1020.0): a non-admin Customer with no global roles, Organization maintainer of its organization only through its membership role (role org-maintainer holds platform:security:loginOnBehalf with assignedScopes []), signed in on the storefront with a password; its token carries plain unscoped 'platform:security:loginOnBehalf'. Company members -> Actions -> Login on behalf -> OK sent POST /connect/token grant_type=impersonate&user_id=<target>; it answered 403, empty body, WWW-Authenticate insufficient_access (ID2095), the storefront showed /403 and the operator stayed itself. Same for a single-organization member and a two-organization member of the same organization (both Approved Customers, not administrators). Sign-in log: two Impersonation rows, failureReason Forbidden. Read-back: GET /api/platform/security/permissions lists only StoreSelectedScope as available scope for loginOnBehalf. Source at 3.1112.0: the grant rebuilds the operator with CreateUserPrincipalAsync (global roles only) and authorizes LoginOnBehalfRequirement against the target; LoginOnBehalfAuthorizationHandler fails an unscoped-only holder and the only success handler is the Store module's StoreSelectedScope one. vc-platform docs/user-guide/login-on-behalf.md: without a scope the permission does not allow login on behalf. The organization scope is a planned follow-up (VCST-7177, draft), so the org-member path is refused for every target until it ships. The storefront still offers the Login on behalf action to such an operator.
