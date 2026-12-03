---
id: KB-AD4D993D
subject: B2B-store lists Greek (Ελληνικά) in the language selector, but /el/ renders the whole storefront in English, including the MFA widget, because no Greek locale ships
plane: experiential
question: What does the storefront show when the visitor picks Greek in the language selector on B2B-store?
questions:
  - text: Which languages does the B2B-store language selector offer
  - text: Is there a Greek translation of the storefront
status: active
appliesTo:
  - axis: feature
    value: locale-switch
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /el/account/security
  - coordinate: /en-GB/account/security
evidence:
  - method: observation
    deployment: vcst_qa
    build: 958f726f465cbab0
    conditions: theme=2.64.0-pr-2692-0ff0-0ff0bd28; store=B2B-store
    at: 2026-12-03T13:10:11.720Z
    by: session:16a1ae8b
    who: Lenajava1
---
Signed-in customer on B2B-store. The header language selector offers 15 entries: pl, sv, no, de, fr, it, en-US, zh, pt, ja, el, fi, en-GB, ru, es. Choosing Ελληνικά moves to /el/account/security with html lang el-GR, but the page title is "QA & Security", the heading "SECURITY", the footer English and the MFA widget English ("Two-factor authentication", "Off"): the 13 locale files of the MFA module (de, en, es, fi, fr, it, ja, no, pl, pt, ru, sv, zh) include no el, and the storefront as a whole shows English there. The two English entries are en-US (/) and en-GB (/en-GB/).
