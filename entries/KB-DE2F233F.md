---
id: KB-DE2F233F
subject: On vc-frontend-next 3.5.0 a ThemeSnapshot answered null, with empty content, or with HTTP 400 leaves the storefront in the pinned paprika look with no error toast and no retry
plane: experiential
question: What does the storefront do when Query.themeSnapshot returns an empty publication or HTTP 400?
questions:
  - text: Does a failed ThemeSnapshot request blank the storefront or show an error toast?
  - text: Does the storefront retry ThemeSnapshot in a loop after a 400?
  - text: Which preset applies when no theme is published?
status: active
appliesTo:
  - axis: phase
    value: boot
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: Query.themeSnapshot
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd; platform=3.1112.0; store=B2B-store; setting:design=soft; session=guest; browser=edge
    at: 2026-12-14T11:16:32.484Z
    by: session:c66a22dd
    who: ivan-kalachikov
---
Guest, Edge, B2B-store home. The ThemeSnapshot POST /graphql was rewritten in this browser only (Playwright route): (a) data.themeSnapshot null, (b) a snapshot with content "{}" and no menus, (c) HTTP 400 with an errors body. In all three the page rendered fully (header, mega menu, home sections, footer), html kept data-design="soft" data-preset="paprika", --color-primary-500 stayed #e5451c (the bundled paprika value), body font Inter and headings Geologica, the #vc-theme-variables sheet held the paprika :root/html.dark rules, the Notifications region stayed empty, and exactly one ThemeSnapshot request was sent per load (12 s observed after the 400, no refetch). The only console error besides the 400 itself was an unrelated plugin manifest 404.
