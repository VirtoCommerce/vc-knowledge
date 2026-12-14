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
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: theme=2.64.0-alpha.2728; platform=3.1111.0; store=B2B-store; role=Organization maintainer
    at: 2026-12-09T18:25:06.661Z
    by: session:f8a33924
    bodyHash: 26a4bf285bd6
    who: Lenajava1
    contradicts: true
    contested: theme 2.64.0-alpha.2728 vs 2.64.0-pr-2701-be3f-be3fba7d; platform 3.1111.0 vs 3.1109.0; theme 2.64.0-alpha.2728 vs 2.64.0-pr-2701-be3f-be3fba7d; virtocommerce.orders 3.1026.0 vs 3.1025.0-pr-516-4640; virtocommerce.profileexperienceapimodule 3.1031.0 vs 3.1030.0; …
    note: "2026-12-09 theme 2.64.0-alpha.2728 (1440x900 and 1920x1080), single-org Organization maintainer: in menu 'Account sections' the FIRST column wrapper holds Purchasing (8 rows) AND Marketing (Coupons & promotions, Notifications), left edge x=882; the SECOND column holds only Corporate and User (x=1138). The header order part of the entry still held (Orders, Alerts, Cart, Preferences, avatar, Organizations last for multi-org only), only the column placement of Marketing differs."
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd (vc-frontend-next); platform=3.1112.0; store=B2B-store
    at: 2026-12-14T11:21:41.545Z
    by: session:c66a22dd
    bodyHash: 26a4bf285bd6
    who: ivan-kalachikov
    note: "Held on vc-frontend-next 3.5.0-pr-55 (upstream 2.64.0 merged), 1440: bottom header Bulk order, Lists, Orders, Alerts, Cart, Preferences pill, account avatar, then organizations-button only for a 2-org buyer. Account menu dialog: head link to /account/dashboard with name + current org, Purchasing and Marketing in the first column, Corporate and User in the second, Logout (sign-out-button). Guest sees Sign in link at row end."
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store; role=customer; browser=firefox
    at: 2026-12-14T12:17:23.696Z
    by: session:c66a22dd
    bodyHash: 26a4bf285bd6
    who: ivan-kalachikov
    note: "Single-org buyer, Firefox 1920: dialog 'Account menu' with head link to /account/dashboard, Purchasing (6) + Marketing (4) in the first column, Corporate (2) + User (4) in the second, Logout. Each of the 16 menuitems opened its page (/account/dashboard, orders, lists, quotes, saved-for-later, back-in-stock, missions, coupons, notifications, points-history, /company/info, /company/members, /account/profile, change-password, security, saved-credit-cards) with its h1, no 4xx."
---
Signed in on vcst (theme 2.64.0-pr-2701-be3f-be3fba7d, 1920x1080, Edge lane): the main-menu list reads Orders, Alerts, Cart, Preferences, Account menu (round initials avatar, accessible name 'Account menu: <full name>'), then Organizations (button 'Organizations: <current org>', data-test-id organizations-button) only for a buyer with more than one approved organization; for a single-organization member the last item is the account avatar, not Cart. The top-header banner holds only Ship to, Call us and Contacts. Clicking the avatar opens dialog 'Account menu': a head link to /account/dashboard holding customer-name-label and organization-name-label, menu 'Account sections' with groups Purchasing in the first column and Marketing, Corporate, User in the second, and a Logout button (data-test-id sign-out-button). The Organizations dialog is separate and holds a listbox 'Organizations' with a search field when there are many organizations. A guest sees a Sign in link (data-test-id sign-in-link, href /sign-in).
