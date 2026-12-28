---
id: KB-2DA8B68C
subject: Search phrases with brackets, quotes, a trailing colon, a backslash or OR return products or an empty result on the storefront, never an error
plane: experiential
question: Does SearchProducts on /search fail when the typed phrase holds search syntax characters such as brackets, quotes, a colon or OR?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /search
  - coordinate: Query.products
evidence:
  - method: observation
    deployment: vcptcore_aifactoryilyaorders
    conditions: theme=3.6.0-pr-62-39bb-39bb7b46; store=B2B-store; role=guest
    at: 2026-12-28T11:06:37.544Z
    by: session:16049610
    who: ivan-kalachikov
---
As a guest I typed 12 phrases in the header search and pressed Enter: a SKU, the SKU with a trailing colon, a word plus a bracketed word, a quoted phrase, one unclosed quote, two words joined by OR, OR alone, a:b[c, a backslash, category:printers, a phrase with & and *, and ((. GetSearchResults and SearchProducts answered 200 without errors for all, the suggestion count equalled the page count, and the page showed products or the text that the search did not return any results. OR between two words found nothing although each brand word has products, so it is not an operator there; category:printers is not a filter.
