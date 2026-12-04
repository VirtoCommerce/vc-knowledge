---
id: KB-B79EBB75
subject: VcSelect with server-filter + answered-query shows the previous answer ("No results found", "Select all 0 of 0") with no Loading row during the 300 ms debounce after the query is replaced
plane: experiential
question: What does VcSelect server-filter show between typing a new query and the search request (debounce window)?
questions:
  - text: Does VcSelect server-filter show a Loading row while the search is debounced?
  - text: Why does VcSelect briefly show No results found for a query that has matches?
  - text: VcSelect answered-query stale empty state after paste or keystroke over selection
status: active
appliesTo:
  - axis: component
    value: vcselect
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /iframe.html?id=components-molecules-vcselect--server-filter-select-all
  - coordinate: client-app/ui-kit/components/molecules/select/vc-select.vue
evidence:
  - method: observation
    deployment: vcptcore_qa
    conditions: theme=2.64.0-pr-2482-3745-3745bb8d; props=server-filter,answered-query,with-select-all
    defect: suspected
    at: 2026-12-04T06:01:22.678Z
    by: session:e9c8e929
    who: Dan-BV
---
In the PR #2482 Storybook story components-molecules-vcselect--server-filter-select-all: typed "z" (answer empty: "No results found", Select all "0 of 0"), then Ctrl+A and one keystroke "B" (or paste). For ~300 ms the field reads "B" while the list still shows "No results found" and Select all "0 of 0", disabled, with no Loading row; then Loading, then 40 buyers. From a non-empty answer the old list stays under the new text with no Loading row. Deterministic (paste 2/2, keystroke 12/12, re-shot 2026-12-04). Cause in source: the empty row (vc-select.vue:153) and the Loading row (:794) are gated on `loading` only, while `isAnswerPending` (already used by the live region and Select all) covers the debounce window. No storefront page used server-filter at the time, so it was not reproducible on a stand page.
