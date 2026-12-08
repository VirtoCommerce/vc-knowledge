---
id: KB-CFB5B3A4
subject: In the Admin Shell with a right-to-left language (Hebrew), a VcButton's hit area is shifted right by half its width, so clicking Cancel in the Site Builder Discard changes dialog triggers the Discard button
plane: experiential
question: Does clicking Cancel in the Site Builder Discard changes dialog work when the admin UI is in Hebrew?
questions:
  - text: Why does a click on a button in the Hebrew admin shell hit the neighbouring button?
  - text: Is the vc-button hit area correct in RTL?
status: active
appliesTo:
  - axis: locale
    value: he
  - axis: module
    value: admin-shell
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: /apps/admin-shell#/content/site-builder-designer/{pageId}
evidence:
  - method: observation
    deployment: vcst_dev
    build: bcb38ac5130b961d
    conditions: vc-shell=2.13.0; module:VirtoCommerce.SiteBuilder=3.1004.0-pr-29-b8c8; admin-language=he
    defect: suspected
    at: 2026-12-08T22:04:39.235Z
    by: session:a4b67487
    who: ivan-kalachikov
---
Admin UI language Hebrew (dir=rtl), designer toolbar Discard all opens 'ביטול שינויים' with ביטול (Cancel, x 1097-1160) right of מחיקת השינויים (Discard, x 967-1085). elementFromPoint at every point of Cancel returns the Discard button: the shell CSS has .vc-button::after {position:absolute; inset:50% auto auto 50%; min-width/height: var(--button-hit-area-size); width/height:100%} and [dir=rtl] .vc-button::after {transform: translate(50%,-50%)}, so in RTL the hit area spans from the button's centre to one width past it and covers the next button on the right. A real mouse click on Cancel's centre closed the dialog and discarded the unsaved edits (with the page draft unticked; ticked by default it would discard the saved draft too). In Russian (ltr) each button's centre hits itself. vc-shell framework 2.13.0.
