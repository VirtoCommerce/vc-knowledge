---
id: KB-A5541ACC
subject: A multi-org contact with global Status=Locked and no per-membership status still signs in and gets the header Organizations control, but the control's list is empty ("No results found")
plane: experiential
question: What does the header Organizations switcher show for a multi-organization buyer whose contact-level status is Locked while its memberships carry no status?
questions:
  - text: Does GetOrganizations with statuses Approved drop every organization when the contact status is Locked?
  - text: Is the Organizations control rendered with an empty list for a contact with a blocking global status?
  - text: Does a contact-level Locked status block storefront password sign-in?
status: active
appliesTo:
  - axis: persona
    value: multi-org
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: Query.me
  - coordinate: POST /connect/token
  - coordinate: PUT /api/members
evidence:
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728; platform=3.1111.0; store=B2B-store; contact.status=Locked; membership.status=null
    at: 2026-12-09T22:35:41.126Z
    by: session:f2cbfdc9
    who: Lenajava1
---
On vcst_qa (theme 2.64.0-alpha.2728) a disposable contact in two Approved organizations, memberships created with NO status (read back status=null), Status=Approved: password sign-in landed on / and the header Organizations panel listed both organizations. After PUT /api/members set the contact's Status to Locked, a fresh password sign-in (POST /connect/token 200) still landed on / in organization A; GetMe returned organizations.totalCount=2, so the header Organizations control still rendered and named A. Opening it, GetOrganizations (variables statuses:[Approved]) answered HTTP 200, errors[] empty, totalCount=0, items=[]; the panel showed data-test-id=organizations-empty-list 'No results found' and no option. The contact-level status therefore removes every organization from the switcher's own list while the control's render gate still counts them.
