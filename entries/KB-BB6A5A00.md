---
id: KB-BB6A5A00
subject: On a phone, tapping 'Check it out' in the Details sheet of a configurable product closes the sheet, scrolls to the unfilled required section and briefly highlights it
plane: experiential
question: What does 'Check it out' in the Details sheet of the bottom bar do on a configurable product page on a phone?
status: active
appliesTo:
  - axis: product-type
    value: configurable
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: mobile
anchors:
  - coordinate: /product/{id}
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=2.66.0-alpha.2762; role=anonymous; viewport=390x844
    at: 2026-12-22T21:07:56.535Z
    by: session:818f493c
    who: ivan-kalachikov
    note: "distinct: KB-8DC00F6A is the desktop price block; this is the phone Details sheet, a different control that also closes itself before the scroll."
---
At a 390x844 viewport, a configurable product with one unfilled required section showed '1 required option left' in the bottom bar. Details opened a sheet with a checklist of all sections and the base price, options and total; the unfilled required section had a 'Check it out' link. Tapping it closed the sheet by itself, scrolled the page so the whole section was visible between the header and the bottom bar, and lit the section with a warm tinted background and border, which faded out after about two seconds.
