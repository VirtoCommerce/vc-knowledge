---
id: KB-93FA56EE
subject: On vc-frontend-next 3.4.0-pr-28 the header 'Account menu' dialog has groups Purchasing, Corporate and User plus a Logout button, and each link opens its account or company route
plane: experiential
question: What does the vc-frontend-next header Account menu contain for a single-organization buyer, and where do its links go?
questions:
  - text: Which groups and links are in the Next storefront account menu?
  - text: Does the Account menu Company members link open /company/members?
  - text: Where is Logout in the vc-frontend-next header?
status: active
appliesTo:
  - axis: role
    value: buyer
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
anchors:
  - coordinate: /account/orders
  - coordinate: /account/lists
  - coordinate: /company/info
  - coordinate: /company/members
  - coordinate: /account/profile
evidence:
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=3.4.0-pr-28-a2bc-a2bcadb3; platform=3.1101.0; role=Organization maintainer
    at: 2026-11-30T16:36:42.320Z
    by: session:64adc908
    who: Lenajava1
---
Single-organization buyer (Organization maintainer), Chromium 1920. The header button 'Account menu' (initials) opens dialog 'Account menu': a link to /account/dashboard with the user and organization name; heading Purchasing with Dashboard, Orders (/account/orders), Returns, Lists (/account/lists), Compare (/compare), ... Points history; heading Corporate with Company info (/company/info), Company members (/company/members), Sales reps (/company/sales-reps); heading User with Profile (/account/profile), Change password, Security, Saved credit cards; and a 'Logout' button (data-test-id sign-out-button). Orders, Lists, Company info, Company members and Profile each opened their route with the matching h1, no 404. Logout returns the header to 'Sign in'.
