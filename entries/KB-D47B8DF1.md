---
id: KB-D47B8DF1
subject: Quote expiration date is neither shown nor enforced on the storefront; approving an expired or out-of-stock quote places the order
plane: experiential
question: Does the storefront show a quote's expiration date or block Approve on an expired quote or a quote with an out-of-stock line?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: surface
    value: xapi
anchors:
  - coordinate: /account/quotes/{id}
  - coordinate: Mutation.approveQuoteRequest
evidence:
  - method: observation
    deployment: vcst_qa
    build: 7ec352df61232ca8
    conditions: theme=2.60.0-alpha.2579; module:VirtoCommerce.Quote=3.1005.0
    at: 2026-10-15T13:24:11.120Z
    by: session:10db9d7d
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: theme=2.61.0-alpha.2605; module:VirtoCommerce.Quote=3.1005.0; platform=3.1090.0; setting:Quotes.Status=Processing,On hold,New,Declined,Proposal sent,Ordered
    at: 2026-10-29T08:58:33.436Z
    by: session:ce3cfc2a
    bodyHash: 3338a39b7f67
    who: Aleksandra-Mitricheva
    note: "Re-observed for the display half only (Approve not clicked): Proposal-sent quotes with expirationDate 3 days past and 30 days ahead both render status 'Proposal sent' in /account/quotes and on /account/quotes/{id}; Quote data lists only Created and Status; Approve/Decline stay enabled on the expired one. xAPI QuoteType does expose expirationDate (returned correctly for both), but vc-frontend dev GetQuote/GetQuotes queries never select it, and quote-status.vue only maps the backend status code via theme settings quote_statuses; Quotes.Status has no Expired value and nothing in vc-module-quote moves an expired quote to another status."
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: platform=3.1090.0; theme=2.61.0-alpha.2605; module:VirtoCommerce.Quote=3.1005.0
    at: 2026-10-29T08:58:36.118Z
    by: session:ce3cfc2a
    bodyHash: 3338a39b7f67
    who: Aleksandra-Mitricheva
    note: "Expired half re-observed 2026-10-29 on theme 2.61.0-alpha.2605: detail page of a 'Proposal sent' quote 3 days past expirationDate shows Approve and Decline enabled and no expiration date; Approve sent ApproveQuoteRequest, got an orderId and redirected to the new order. Out-of-stock half not re-checked."
  - method: observation
    deployment: vcst_qa
    build: 33c85ff2161bc1fc
    conditions: platform=3.1090.0; theme=2.61.0-alpha.2605; module:VirtoCommerce.Quote=3.1005.0; module:VirtoCommerce.Orders=3.1019.0; module:VirtoCommerce.XOrder=3.1017.0; module:VirtoCommerce.XCart=3.1042.0
    at: 2026-10-29T09:05:31.209Z
    by: session:ce3cfc2a
    bodyHash: 3338a39b7f67
    who: Aleksandra-Mitricheva
    note: "Out-of-stock half re-checked 2026-10-29: tracked product, stock 0, no backorder/preorder; Approve placed a New order with the OOS line, no warning, and stock went 0 -> -1. The same product is refused by normal checkout (addItem PRODUCT_FFC_QTY)."
  - method: observation
    deployment: vcst_qa
    build: 56f8d7929809a5bb
    conditions: theme=2.62.0-pr-2622-caac-caac275a; module:VirtoCommerce.Quote=3.1006.0-pr-168-9b3f; platform=3.1093.0-pr-3154
    at: 2026-11-04T10:52:57.911Z
    by: session:7c4c844c
    bodyHash: 3338a39b7f67
    who: Lenajava1
    note: "REG-2026-11-04-1022: past- and future-expiry Proposal-sent quotes both render 'Proposal sent' with Quote data = Created + Status only; Approve on the past-expiry quote placed an order (ApproveQuoteRequest 200, orderId); Approve on a quote with a permanently out-of-stock line placed an order containing that line with no warning."
  - method: observation
    deployment: vcptcore_regression
    build: 0a0b8dac8ab16bcc
    conditions: platform=3.1076.8; theme=2.59.0; module:VirtoCommerce.Quote=3.1003.0; module:VirtoCommerce.Inventory=3.1010.0
    at: 2026-11-09T12:05:28.012Z
    by: session:6eca33a7
    bodyHash: 3338a39b7f67
    who: Aleksandra-Mitricheva
    note: "Display half re-observed 2026-11-09: Proposal-sent quote with expirationDate 2026-10-17 shows status Proposal sent, Quote data = Created + Status only, Approve and Decline enabled. OOS half: run order from approving a quote with a tracked, no-backorder line at stock 0 contains that line; the fulfillment-center inStockQuantity is now -1. ApproveQuoteCommandHandler checks only Status (same in 3.1002.0)."
  - method: observation
    deployment: vcst_qa
    build: 3b66ce25e7926ad6
    conditions: theme=2.62.0-alpha.2647; platform=3.1097.0; module:VirtoCommerce.Xapi=3.1031.0-pr-70-108f
    at: 2026-11-12T06:07:25.251Z
    by: session:7e403256
    bodyHash: 3338a39b7f67
    who: kutasinaelena
    note: "REG-2026-11-12-0714-W3 display half: AGENT-TEST-QTE-EXPIRED (expirationDate 2026-10-26) renders 'Proposal sent' in list and detail, Quote data = Created + Status only, Approve and Decline enabled. Before the re-seed, AGENT-TEST-QTE-EXPIRED-TO-ACCEPT and -OOS were already 'Ordered' from earlier runs."
  - method: observation
    deployment: vcst_qa
    build: a1bd5cbdd8350608
    conditions: platform=3.1097.0; module:VirtoCommerce.Quote=3.1007.0
    at: 2026-11-12T08:09:16.490Z
    by: session:7e403256
    bodyHash: 3338a39b7f67
    who: kutasinaelena
    note: "OOS half only, at xAPI level (no storefront): approveQuoteRequest on a Proposal-sent quote with a stock-0 tracked line placed an order with that line, no error, stock 0 -> -1. Expiry half not re-checked."
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    conditions: theme=2.64.0-alpha.2728; platform=3.1111.0
    at: 2026-12-10T06:12:04.095Z
    by: session:94834e38
    bodyHash: 3338a39b7f67
    note: "Theme 2.64.0-alpha.2728: AGENT-TEST-QTE-EXPIRED-S2 detail shows Proposal sent, Quote data = Created + Status only, Approve/Decline enabled (display half)."
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    conditions: platform=3.1111.0; theme=2.64.0-alpha.2728; module:VirtoCommerce.Quote=3.1012.0; module:VirtoCommerce.Xapi=3.1035.0
    at: 2026-12-10T11:22:06.595Z
    by: session:94834e38
    bodyHash: 3338a39b7f67
    defect: VCST-7280
    note: "2026-12-10: approveQuoteRequest on a Proposal-sent quote 3 days past expirationDate returned an orderId and the quote became Ordered; storefront detail shows no expiration date, Approve enabled. ApproveQuoteCommandHandler 3.1012.0 still checks only the status."
---
On vcst (theme 2.60.0-alpha.2579) quotes in Proposal sent with expirationDate in the past or future both show status 'Proposal sent' in /account/quotes and on the detail page; the 'Quote data' block lists only Created and Status, never the expiration date, and there is no 'Expired' status. Approve on a quote whose expiration date had passed placed a New order with no error. Approve on a quote whose line was a permanently out-of-stock product placed an order containing that line with no warning. vc-module-quote ApproveQuoteCommandHandler checks only Status == 'Proposal sent' before ConvertToCartWithTax + PlaceCustomerOrderFromCartAsync, with no expiration or inventory check.
