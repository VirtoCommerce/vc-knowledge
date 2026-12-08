---
id: KB-ABFBA7B2
subject: "Site Builder designer Version history: the unsaved-changes banner's Discard asks to confirm and drops only the unsaved edits, keeping the saved draft; footer and toolbar Discard open the Discard changes dialog"
plane: experiential
question: What does Discard in the Site Builder Version history unsaved-changes banner do to the page's saved draft?
questions:
  - text: Does the Version history banner Discard open Discard all?
  - text: Which Discard in the designer keeps the saved draft?
  - text: What do the Version history footer and toolbar Discard buttons open while there are unsaved edits?
status: active
appliesTo:
  - axis: module
    value: site-builder
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: /apps/admin-shell#/content/site-builder-designer/{pageId}
  - coordinate: GET /api/site-builder-pages/grouped/{id}/content
evidence:
  - method: observation
    deployment: vcst_dev
    build: bcb38ac5130b961d
    conditions: module:VirtoCommerce.SiteBuilder=3.1004.0-pr-29-b8c8; store=B2B-store; role=admin
    at: 2026-12-08T22:04:46.078Z
    by: session:a4b67487
    who: ivan-kalachikov
    note: "distinct: KB-86EA760E is about Restore being disabled and restore working; this entry is about what each Discard button (banner vs footer vs toolbar) does to the saved draft."
---
B2B-store, own DB page with a published v1 and a saved draft v2, unsaved Hide on a section. Version history shows one banner 'You have unsaved changes. Save or discard them to restore an earlier version.' with Save and Discard. Discard opens a 'Confirmation' popup 'Discard your unsaved changes? The page goes back to how it was last saved.'; Cancel keeps the edit; Confirm removes it, sends no discard request, the draft (REST content) stays v2 with the same version token, the designer shows v2 and every Restore becomes enabled. The panel footer's 'Discard all changes' and the toolbar's 'Discard all changes' open the 'Discard changes' dialog listing the saved draft ('Page', ticked) with or without unsaved edits; with unsaved edits it adds 'Your unsaved changes are discarded too.'
