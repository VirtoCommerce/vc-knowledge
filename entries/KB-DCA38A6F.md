---
id: KB-DCA38A6F
subject: On the VCST-6235 build, Appearance 'System' applies html.dark when the OS scheme is dark but html.dark stays after the OS scheme switches back to light without a reload
plane: experiential
question: Does the Preferences menu Appearance 'System' mode follow a live OS colour-scheme change on the storefront?
questions:
  - text: Why does the storefront stay dark after the OS switches to light with System selected?
  - text: Does html.dark follow prefers-color-scheme changes live?
status: active
appliesTo:
  - axis: frontend
    value: 2.64.0-pr-2701
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: desktop
anchors:
  - coordinate: Query.pageContext
evidence:
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; browser=chrome; role=guest
    defect: suspected
    at: 2026-12-08T17:36:25.148Z
    by: session:ef677d4e
    who: Lenajava1
---
Guest, Chrome at 1440x900 on the home page (GetPageContext permalink /), vc-color-mode=system. Emulating prefers-color-scheme dark adds the 'dark' class to html; emulating light afterwards leaves the 'dark' class in place until the page is reloaded (reproduced twice). Dark and Light picks persist across a reload (vc-color-mode dark/light, html.dark follows). No doc statement was checked, so this is recorded as a suspected defect, not asserted as expected behaviour.
