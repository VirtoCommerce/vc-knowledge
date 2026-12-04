---
id: KB-6DAEB3CF
subject: After the Security verification form on /account/impersonate/{id} succeeds for a store-scoped Manager operator and a contact-less Customer, the impersonated session starts but the page lands on /403 Access denied; opening / then shows '<operator> logged in as <customer>'
plane: experiential
question: Where does the storefront land after a successful Security verification on /account/impersonate/{id}?
questions:
  - text: Why does Login on behalf end on a 403 page although the impersonation worked?
  - text: Is the 403 Access denied after Security verification a failed impersonation?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/impersonate/{id}
  - coordinate: POST /connect/token
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    conditions: platform=3.1108.0-pr-3191; module:VirtoCommerce.Store=3.1017.0-pr-201; theme=2.64.0-pr-2741-7d21; userType=Manager; customerContact=none
    at: 2026-12-04T10:28:40.154Z
    by: session:74428e8d
    who: kutasinaelena
    note: "distinct: KB-072B3B88 is a silent re-impersonation after an earlier refused attempt; this is a first, fresh-context attempt that goes THROUGH the Security verification form and still lands on /403."
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    at: 2026-12-04T14:19:01.630Z
    by: session:74428e8d
    bodyHash: e9f76f0ecb71
    who: kutasinaelena
---
Edge, fresh context. Operator = Manager whose role holds platform:security:loginOnBehalf, store:access, store:read scoped StoreSelectedScope to the store plus unscoped platform:security:access/query/read; customer = Customer of the same store created by POST /api/platform/security/users/create (no contact, memberId null). Admin SPA Security > Users > customer > Login on behalf opened /account/impersonate/{id}; Security verification form filled with the operator e-mail and password; two POST /connect/token calls returned 200 and the sign-in log wrote one Impersonation row (succeeded, operatorUserName = operator). The page then navigated to /403 'Access denied' (pageContext already returned user = customer, operator = operator). Clicking 'Home page' showed the header '<operator> logged in as <customer>'. So the 403 page is not a refused impersonation; whether the landing is caused by the customer having no contact was not isolated.
