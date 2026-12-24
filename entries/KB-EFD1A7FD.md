---
id: KB-EFD1A7FD
subject: "Sales-rep list share: notify only newly-added orgs, message-only edit sends nothing"
plane: experiential
question: Which organizations does the storefront notify when a sales rep saves a Customer-scope list share (Mutation.changeWishlist addSharedWithIds) and what does the push contain?
questions:
  - text: What notification does my company get when our account manager shares a product list with us?
  - text: If a rep adds another company to an existing list share, are earlier recipients notified again?
  - text: Does editing only the note of a shared list send a new customer communication?
  - text: Which organizationIds does the storefront pass to sendCustomerCommunication when a list share is saved?
  - text: Does the push text about a rep-shared list name the receiving organization?
concepts:
  - id: list-sharing
  - id: customer-communication
  - id: push-message
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: surface
    value: xapi
anchors:
  - coordinate: Mutation.changeWishlist
  - coordinate: Mutation.sendCustomerCommunication
  - coordinate: /account/lists
evidence:
  - method: observation
    deployment: vcptcore_qa
    at: 2026-09-29T11:44:41.040Z
    by: session:p14892
    who: Aleksandra-Mitricheva
    build: 7f4081223d65d3fa
    buildFrom: deploy-history
  - method: observation
    deployment: vcptcore_qa
    at: 2026-10-06T01:06:18.579Z
    by: session:b04eb8d9
    who: Aleksandra-Mitricheva
    note: "Re-observed on theme 2.59.0-pr-2476-0abb + sales-rep 3.1012.0-pr-21-8964: new share to 2 orgs -> ONE call organizationIds=[both]; adding a 3rd org -> organizationIds=[new org only], earlier orgs got no push; message-only edit and recipient removal send no SendCustomerCommunication; empty note -> default 'Hi! I've just shared the list \"<name>\" with your organization. Take a look:' + link."
    build: c84cd38eec6a2c5b
    buildFrom: deploy-history
  - method: observation
    deployment: vcptcore_qa
    at: 2026-10-06T11:33:11.269Z
    by: session:caca34e0
    who: Lenajava1
    note: "Theme 2.59.0-pr-2476-43b1: a new Specific-customers share to 2 orgs with a note sent ONE ChangeWishlist (addSharedWithIds both) then ONE SendCustomerCommunication organizationIds=[both], title 'A new list from your sales representative', message note + blank line + /shared-list/<key>; toast 'List shared with 2 customers.' appears after the dialog closes (twice re-observed)."
    build: 7e1a0b2b78fac557
    buildFrom: deploy-history
  - method: observation
    deployment: vcptcore_qa
    at: 2026-10-06T12:30:04.628Z
    by: session:3d574798
    who: Lenajava1
    note: "2026-10-06 theme 2.59.0-pr-2476-43b1: adding one org to an existing share -> SendCustomerCommunication organizationIds=[that org only], sendEmail+sendPush true; message-only edit (599 chars) sent ChangeWishlist only, toast 'List saved. Now shared with 2 customers.'"
    build: 7e1a0b2b78fac557
    buildFrom: deploy-history
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: theme=2.63.0-alpha.2681
    at: 2026-11-26T07:32:29.889Z
    by: session:779b94fc
    bodyHash: 984e05b1ff27
    who: kutasinaelena
    note: "2026-11-26 theme 2.63.0-alpha.2681: list shared with 1 org, then a 2nd org added -> SendCustomerCommunication organizationIds=[new org only], sendEmail+sendPush true, title 'A new list from your sales representative', message = note + blank line + /shared-list/<key>."
  - method: observation
    deployment: vcst_qa
    build: 6feb83b80e6f1f12
    conditions: theme=2.63.0-alpha.2681
    at: 2026-11-26T08:38:13.578Z
    by: session:779b94fc
    bodyHash: 984e05b1ff27
    note: "Message-only edit on a 1-org share: one ChangeWishlist (addSharedWithIds [], new message), zero SendCustomerCommunication, toast 'List saved. Now shared with 1 customer.'; the recipient's /shared-list page shows no rep message."
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728
    at: 2026-12-09T22:47:36.328Z
    by: session:f2cbfdc9
    bodyHash: 984e05b1ff27
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: 8dee15e018914613
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764
    at: 2026-12-24T05:38:50.275Z
    by: session:f6ace894
    bodyHash: 984e05b1ff27
    note: Adding TechFlow to a list already shared with another org sent SendCustomerCommunication organizationIds=[TechFlow only]. Removing a recipient sent ChangeWishlist removeSharedWithIds only, with no communication. The recipient alert is note + link (or the default text), with no org or rep name.
---
On save of a Specific-customers share the storefront sends one Mutation.sendCustomerCommunication whose organizationIds are only the orgs added in that save (existing recipients are not re-notified); a save that only changes the message sends no communication. Title is the fixed string 'A new list from your sales representative'; message is the note (or a default 'Hi! I've just shared the list ... with your organization.') plus the /shared-list/<key> link. Neither title nor body names the organization. The reader's push (pushMessages.shortMessage / header bell) is note + link only.
