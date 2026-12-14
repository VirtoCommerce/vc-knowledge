---
id: KB-BEC26F1C
subject: An Organization maintainer operator opening /account/impersonate/{userId} for a same-organization member gets POST /connect/token 403 and lands on /403 Access denied
plane: experiential
question: What happens when an org-scoped Organization maintainer operator starts Login on behalf from the storefront silent flow on the current build?
status: active
appliesTo:
  - axis: grant
    value: impersonate
  - axis: role
    value: organization-maintainer-operator
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/impersonate/{id}
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; platform=3.1109.0; role=Organization maintainer
    at: 2026-12-08T17:06:40.749Z
    by: session:ef677d4e
    who: Lenajava1
  - method: observation
    deployment: vcst_dev
    build: 09e2e382c8a08210
    conditions: platform=3.1112.0; module:VirtoCommerce.Customer=3.1038.0; module:VirtoCommerce.Store=3.1020.0; theme=3.5.0-pr-55-e04d-e04d5986; store=B2B-store; role=Organization maintainer (org membership only)
    at: 2026-12-14T14:04:52.812Z
    by: session:c66a22dd
    bodyHash: 80942c33bc25
    defect: none
    who: ivan-kalachikov
    note: "Seen again 2026-12-14 on vcst_dev platform 3.1112.0 (Company members -> Login on behalf -> OK; single-org and two-org same-organization targets, both 403 ID2095, sign-in log Impersonation Forbidden). The open question is settled: it is the documented #3191 rule, not a data gap — the operator has no global roles, its org role holds loginOnBehalf unscoped, only StoreSelectedScope is registered for loginOnBehalf, and the org scope is the pending Story VCST-7177. Mechanism detail in KB-EDFF73A1."
---
On vcst (theme 2.64.0-pr-2701-be3f-be3fba7d, platform 3.1109.0) an operator signed in with a password as an Organization maintainer of one organization opened /account/impersonate/{userId} for a buyer of the same organization: the storefront POSTed /connect/token and received HTTP 403, then landed on /403 (page title 'Access denied'); the operator's own session stayed signed in and no impersonation banner or 'Back to <operator>' row appeared. The Platform user guide (Log in on Behalf) says authorized organization members can open the Frontend as a colleague from the same organization, so the 403 is either the documented removal tracked as VCST-7177 / vc-platform#3191 or a data/permission gap of this operator; not established which.
