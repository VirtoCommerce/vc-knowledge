---
id: KB-E2CD66B4
subject: Storefront order detail offers no invoice/packing-slip PDF download; the orders list Invoice column is plain text
plane: experiential
question: Can a buyer download an invoice PDF (or packing slip) from the storefront order pages?
questions:
  - text: Is there a Download Invoice button on /account/orders/{id}?
  - text: Is the Invoice column on /account/orders a link to a PDF?
status: active
appliesTo:
  - axis: feature
    value: orders
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/orders/{id}
  - coordinate: /account/orders
evidence:
  - method: observation
    deployment: vcptcore_regression
    build: 9648699210e92bd7
    conditions: platform=3.1076.13; theme=2.59.0
    at: 2026-11-09T14:46:59.738Z
    by: session:cb5a6bb9
    who: Aleksandra-Mitricheva
  - method: observation
    deployment: vcst_qa
    build: 1fe74fdd17a1b14e
    conditions: platform=3.1101.0; theme=2.63.0-alpha.2681
    at: 2026-11-26T02:16:53.118Z
    by: session:779b94fc
    bodyHash: 3097d035bf0c
    who: kutasinaelena
    note: "Completed order detail: Print order + Reorder all only; New order: Print order + Pay now; Invoice column plain text. No invoice control."
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    conditions: theme=2.64.0-pr-2482-3745; module:VirtoCommerce.Orders=3.1025.0-pr-516-4640; module:VirtoCommerce.XOrder=3.1019.0
    at: 2026-12-04T11:50:37.109Z
    by: session:e9846b85
    bodyHash: 3097d035bf0c
    who: kutasinaelena
    note: "Processing order detail: Print order only; New order: Print order + Pay now; Invoice column plain text. No invoice control on Orders PR build 3.1025.0-pr-516-4640."
  - method: observation
    deployment: vcst_qa
    build: 8d1ef76060792825
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764
    at: 2026-12-24T08:20:24.343Z
    by: session:f6ace894
    bodyHash: 3097d035bf0c
    note: "Completed/Processing/New order detail: Print order, Request return (when returnable), Reorder all, Pay now (New) only; no invoice/packing-slip control"
---
Signed in as a personal B2B-store buyer on theme 2.59.0, Completed order detail pages (/account/orders/{id}) show only the actions 'Print order' and 'Reorder all' (plus 'Request return' when returnable); there is no 'Download invoice' or packing-slip control anywhere on the page. The /account/orders list has an 'Invoice' column whose cells hold the payment/invoice number (e.g. PI2610xx-00001) as plain text, not a link. Invoice PDF exists only in the Admin SPA order blade.
