---
id: KB-99C0AAEA
subject: Share-list 'Who can access' switcher on theme 2.64.0-pr-2679 is one radiogroup named by its visible label, roving tabindex, arrows move and select with wrap; vertical with 4 scopes, row from 768px with 3
plane: experiential
question: How is the Share list dialog's 'Who can access' scope switcher exposed to assistive tech and keyboard on /account/lists?
questions:
  - text: Is the list sharing scope switcher a radiogroup or toggle buttons?
  - text: How many Tab stops does the Share dialog scope selector have?
  - text: Do arrow keys change the sharing scope in the Share list dialog?
  - text: When does the Share dialog stack the scope options vertically?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: 2.64.0-pr-2679-e356-e3569fd3
anchors:
  - coordinate: /account/lists
  - coordinate: Mutation.changeWishlist
evidence:
  - method: observation
    deployment: vcst_qa
    build: 0f357455580b100b
    conditions: theme=2.64.0-pr-2679-e356-e3569fd3; role=sales rep and organization user
    at: 2026-12-03T08:19:50.115Z
    by: session:d2ca8887
    who: Lenajava1
---
Theme 2.64.0-pr-2679-e356-e3569fd3, /account/lists, Share dialog. The scopes render as role=radiogroup with aria-labelledby pointing at the visible 'Who can access' label; each scope is button[role=radio] named only by its label (Private / My organization / Specific customers / Anyone with link), selection via aria-checked, no aria-pressed, no wrapping fieldset or group. Only the checked radio has tabindex=0, so the group is one Tab stop (Close -> checked radio -> Cancel). ArrowRight/ArrowDown move focus and select the next scope, ArrowLeft/ArrowUp the previous, wrapping at both ends; Space on a focused unchecked radio selects it. Hidden native inputs (display:none) carry a per-instance name tab-switch-group-<uid>, a new uid each time the dialog opens. Sales rep (4 scopes): aria-orientation=vertical and items stacked full width at 375, 768, 1024, 1280 and 1920. Org user (3 scopes): vertical below 768px, a horizontal row without aria-orientation from 768px. Selecting Specific customers shows the Customers picker; other scopes hide it. Observed 3/3 fresh dialogs as sales rep.
