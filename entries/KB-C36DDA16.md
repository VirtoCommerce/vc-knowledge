---
id: KB-C36DDA16
subject: On first paint of a redesigned configurable PDP, Add to cart renders disabled with no 'Before you add to cart' rows for ~0.8 s (~1.6 s on a slow network), with a one-frame red required row before the root required section is preselected; no disabled-button-next-to-all-green-list state occurs
plane: experiential
question: During first paint of a configurable product page, can Add to cart be disabled while the checklist shows no red row?
questions:
  - text: How long is Add to cart disabled after a configurable PDP loads?
  - text: Does the Before you add to cart list flicker on page load?
  - text: Is there a first-paint race between the configuration checklist and the Add to cart button?
status: active
appliesTo:
  - axis: product-type
    value: configurable
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /products-with-options/cfg-parents/agent-test-wedding-cake-cond
  - coordinate: Query.productConfiguration
evidence:
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.65.0-pr-2780-1e1d-1e1d5e6c; store=B2B-store; role=customer
    at: 2026-12-17T17:14:34.429Z
    by: session:ca2dd75d
    who: ivan-kalachikov
    note: "distinct: Those entries describe the settled list and gate; this one is the first-paint TIMING (how long the button is disabled with no rows, the one-frame red row) measured by an in-page observer, unthrottled and throttled."
  - method: observation
    deployment: vcst_aifactoryilya
    conditions: theme=2.66.0-pr-2780-8da7-8da7f2bf; store=B2B-store; role=customer
    at: 2026-12-18T14:13:07.583Z
    by: session:ca2dd75d
    bodyHash: aff4a77162f9
    who: ivan-kalachikov
    note: "Re-measured: unthrottled window 717ms (disabled, no rows), slow ~1.6s, refresh ~2.0s; one-frame row ~13ms; enabled at ~1.9s."
  - method: observation
    deployment: vcst_qa
    build: 8d1ef76060792825
    conditions: platform=3.1120.0; theme=2.66.0-alpha.2764; store=B2B-store; role=customer
    at: 2026-12-24T03:26:29.648Z
    by: session:f6ace894
    bodyHash: aff4a77162f9
    note: "Playwright polling 30 ms on Wedding-Cake-Cond: Add to cart disabled with 0 rows for ~1.0 s on first load and ~0.94 s on refresh, then enabled; rows-rendered + zero-red + disabled window = 0 ms."
---
Measured with a read-only in-page MutationObserver (init script) on AGENT-TEST-Wedding-Cake-Cond (root required Product 'Base', optional children), signed-in customer, three 20 s loads. Unthrottled: button appears disabled at ~1.1 s with 0 rows, one red required row exists for ~15 ms at ~1.48 s, then 0 rows, button enables at ~1.94 s. Throttled (CDP ~562 ms latency, ~1.4 Mbps) load and reload: disabled at ~3.2 s with 0 rows, one-frame red row at ~3.91 s, enabled at ~4.82 s. A state with rows rendered, zero red rows and a disabled button never occurred (0 ms on all loads) — in this build rows exist only for unset required sections. A user can therefore see a disabled Add to cart with no explanation for up to ~1.6 s on a slow network.
