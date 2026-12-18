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
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: browser=firefox; role=guest; viewport=1440x900; store=B2B-store
    at: 2026-12-08T17:51:14.938Z
    by: session:ef677d4e
    bodyHash: 775b7feda124
    who: Lenajava1
    contradicts: true
    contested: browser firefox vs chrome
    note: "Firefox, guest, home page, vc-color-mode=system (System radio picked in the panel, no reload): emulating prefers-color-scheme dark added html.dark; emulating light afterwards removed html.dark within 3 s without a reload (matchMedia dark=false). The stuck-dark behaviour did not reproduce on Firefox (1/1), so it may be Chromium-specific or intermittent."
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: theme=2.64.0-pr-2701-be3f-be3fba7d; browser=chromium-155.0.8059.12; role=guest; viewport=1440x900
    at: 2026-12-08T17:54:27.048Z
    by: session:ef677d4e
    bodyHash: 775b7feda124
    who: Lenajava1
    contradicts: true
    contested: browser chromium-155.0.8059.12 vs chrome
    note: On Chromium 155 (Playwright lane, guest, 1440x900, home page) with vc-color-mode=system, emulating prefers-color-scheme dark added html.dark and emulating light afterwards removed it without a reload, 3/3 attempts (System picked by click twice, System restored from storage after a reload once). Together with the earlier Firefox non-repro, the stuck html.dark has not reproduced on the same build; the original Chrome observation may depend on a condition not captured.
  - method: observation
    deployment: vcst_qa
    build: 6e3632c0a532ab7c
    conditions: browser=playwright-chrome; role=guest; viewport=1440x900; store=B2B-store
    at: 2026-12-08T17:59:26.643Z
    by: session:ef677d4e
    bodyHash: 775b7feda124
    who: Lenajava1
    contradicts: true
    contested: browser playwright-chrome vs chrome
    note: "Regression run, playwright-chrome lane, guest, 1440x900, home page, after clearing local/session storage: Dark pick set html.dark + vc-color-mode=dark and survived a reload; Light pick removed html.dark + vc-color-mode=light and survived a reload; System picked by click (no reload), emulating prefers-color-scheme dark added html.dark and emulating light afterwards removed it within 1 s, no reload. The stuck html.dark did not reproduce (1/1 on this lane), the third non-repro on this build."
  - method: observation
    deployment: vcst_dev
    build: 8390ce3ebf33588e
    conditions: theme=2.66.0-pr-2606-bda2-bda27b2e; browser=firefox; role=guest; viewport=1440x900; store=B2B-store
    at: 2026-12-18T11:38:40.200Z
    by: session:5d0cfb8c
    bodyHash: 775b7feda124
    who: ivan-kalachikov
    contradicts: true
    contested: theme 2.66.0-pr-2606-bda2-bda27b2e vs 2.64.0-pr-2701-be3f-be3fba7d; browser firefox vs chrome; virtocommerce.profileexperienceapimodule 3.1032.0 vs 3.1030.0; virtocommerce.xcart 3.1051.0 vs 3.1050.0-pr-152-7908; virtocommerce.xorder 3.1022.0-pr-63-02a2 vs 3.1020.0-pr-56-8568
    note: "Regression run, Firefox lane, guest, 1440x900, home page, storage cleared. System picked by click (no reload): emulating prefers-color-scheme dark added html.dark, emulating light removed it within 0.8 s, and a second dark/light cycle did the same. Dark and Light picks each survived a reload (vc-color-mode dark/light, html.dark followed). The stuck html.dark did not reproduce on this newer build."
  - method: observation
    deployment: vcst_dev
    build: c90f29125dd2e924
    conditions: theme=2.66.0-pr-2606-30c0-30c03566; browser=firefox; role=guest; viewport=1440x900; store=B2B-store
    at: 2026-12-18T14:01:05.177Z
    by: session:5d0cfb8c
    bodyHash: 775b7feda124
    who: ivan-kalachikov
    contradicts: true
    contested: theme 2.66.0-pr-2606-30c0-30c03566 vs 2.64.0-pr-2701-be3f-be3fba7d; browser firefox vs chrome; virtocommerce.profileexperienceapimodule 3.1032.0 vs 3.1030.0; virtocommerce.xcart 3.1051.0 vs 3.1050.0-pr-152-7908; virtocommerce.xorder 3.1022.0-pr-63-525d vs 3.1020.0-pr-56-8568
    note: "Regression run, Firefox lane, guest, 1440x900, home page, storage and cookies cleared, theme 2.66.0-pr-2606-30c0-30c03566. System picked by click (no reload): emulating prefers-color-scheme dark added html.dark, emulating light removed it within 1 s; a second dark/light cycle did the same (2/2). Dark and Light picks each survived a reload (vc-color-mode dark/light). With Light stored, emulating dark left html without the dark class. Stuck html.dark did not reproduce."
---
Guest, Chrome at 1440x900 on the home page (GetPageContext permalink /), vc-color-mode=system. Emulating prefers-color-scheme dark adds the 'dark' class to html; emulating light afterwards leaves the 'dark' class in place until the page is reloaded (reproduced twice). Dark and Light picks persist across a reload (vc-color-mode dark/light, html.dark follows). No doc statement was checked, so this is recorded as a suspected defect, not asserted as expected behaviour.
