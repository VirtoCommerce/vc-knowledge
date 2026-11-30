---
id: KB-D0E8A4D5
subject: "On the vc-frontend-next storefront the footer columns squeeze to about 67 px between 1024 and 1279 px wide: headings break mid-word and footer links are clipped with an ellipsis and no title"
plane: experiential
question: How does the storefront footer lay out at 1024–1279 px viewport widths?
questions:
  - text: Are footer links clipped at 1024px on the storefront?
  - text: Why do footer headings break mid-word at laptop widths?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
  - axis: viewport
    value: 1024-1279
anchors:
  - coordinate: /demo-landing
  - coordinate: /catalog
evidence:
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=3.4.0-pr-28-a2bc-a2bcadb3 (vc-frontend-next); design=classic; preset=paprika
    defect: suspected
    at: 2026-11-30T14:39:04.974Z
    by: session:e9acf2e6
    who: Lenajava1
---
Measured on vcst_qa (build 3.4.0-pr-28-a2bc-a2bcadb3, classic design, paprika preset) on /demo-landing, /catalog and a product page: at 1024, 1152 and 1279 px the footer link columns are ~67 px wide, headings wrap mid-word ("ACCOU/NT", "POPUL/AR CATEG/ORIES") and a.footer-link text is cut with an ellipsis with no title attribute (e.g. "Manufacturer partners", 149 px of text in 67 px). Clipped links: 13 at 1024, 7 at 1152, 4 at 1279, 0 at 1023 and at 1500+. Whether the release-63 merge introduced it was not established (no base build compared).
