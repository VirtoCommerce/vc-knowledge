---
id: KB-CE8FF1BE
subject: In the AngularJS Admin role 'Select permissions to assign' picker only the row's checkbox icon toggles selection; clicking the row text does not, and Confirm is disabled until one permission is checked
plane: experiential
question: How do you select a permission in the Admin role 'Select permissions to assign' picker, and is Confirm enabled with nothing selected?
questions:
  - text: Does clicking a permission row in the role Assign picker select it?
  - text: Is the Confirm button of the role permission picker enabled at zero selections?
  - text: Does Cancel in the role permission picker discard checked permissions?
status: active
appliesTo:
  - axis: surface
    value: admin-spa
anchors:
  - coordinate: PUT /api/platform/security/roles
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: f13444b734fc4060
    conditions: platform=3.1108.0-pr-3191
    at: 2026-12-02T16:51:34.920Z
    by: session:74428e8d
    who: kutasinaelena
---
Signed in to the AngularJS back office as administrator (Chrome). Security > Roles > open a role > Assign opens 'Select permissions to assign' (categories expand by click). Clicking a permission row's text (key/description) left its checkbox unchecked and Confirm disabled; clicking the checkbox icon at the row's left checked it and enabled Confirm. Confirm is disabled at 0 selections. Checking two permissions then Cancel closes the picker and the role's Assigned permissions are unchanged after close and reopen (no 'role has been modified' prompt). After Confirm, closing the role blade raises a 'Save changes' dialog; Yes sends PUT /api/platform/security/roles (200).
