---
id: KB-7EA4AC91
subject: On 2.64.0-pr-2701 the signed-in desktop header lists Orders, Alerts, Cart, Preferences, Account menu avatar and, for a multi-org buyer only, Organizations last; the account-menu dialog holds head, two columns of account sections and a Logout footer
plane: experiential
question: In what order do the desktop bottom-header controls render after the account menu moved there, and what does the account menu panel contain?
questions:
  - text: where is the Organizations control relative to Cart and the account button
  - text: what is the last item of the right icon group for a single-organization buyer
  - text: does the account menu still hold only name and Logout
status: active
appliesTo:
  - axis: frontend
    value: 2.64.0-pr-2701
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: desktop
anchors:
  - coordinate: /account/dashboard
evidence:
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; platform=3.1109.0; store=B2B-store
    at: 2026-12-08T17:06:40.655Z
    by: session:ef677d4e
    who: Lenajava1
---
Signed in on vcst (theme 2.64.0-pr-2701-be3f-be3fba7d, 1920x1080, Edge lane): the main-menu list reads Orders, Alerts, Cart, Preferences, Account menu (round initials avatar, accessible name 'Account menu: <full name>'), then Organizations (button 'Organizations: <current org>', data-test-id organizations-button) only for a buyer with more than one approved organization; for a single-organization member the last item is the account avatar, not Cart. The top-header banner holds only Ship to, Call us and Contacts. Clicking the avatar opens dialog 'Account menu': a head link to /account/dashboard holding customer-name-label and organization-name-label, menu 'Account sections' with groups Purchasing in the first column and Marketing, Corporate, User in the second, and a Logout button (data-test-id sign-out-button). The Organizations dialog is separate and holds a listbox 'Organizations' with a search field when there are many organizations. A guest sees a Sign in link (data-test-id sign-in-link, href /sign-in).
