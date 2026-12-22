---
id: KB-8DC00F6A
subject: Clicking 'Check it out' in the price block of a configurable product page scrolls to the unfilled required section and briefly highlights the whole section
plane: experiential
question: What does 'Check it out' under 'Before you add to cart' do on a configurable product page?
status: active
appliesTo:
  - axis: product-type
    value: configurable
  - axis: surface
    value: storefront-ui
  - axis: viewport
    value: desktop
anchors:
  - coordinate: /product/{id}
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=2.66.0-alpha.2762; role=anonymous; viewport=1920x1080
    at: 2026-12-22T20:53:08.176Z
    by: session:818f493c
    who: ivan-kalachikov
---
On a configurable product with a revealed, unfilled required section, the price block lists it under 'Before you add to cart' with a 'Check it out' link. Clicking the link scrolled the page so the section sat near the middle of the viewport and lit the whole section (heading and option tiles) with a warm tinted background and border; the highlight then faded out by itself, leaving the section unchanged. Choosing an option in the section removed the list from the price block and enabled Add to cart.
