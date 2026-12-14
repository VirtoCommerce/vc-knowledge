---
id: KB-BF0EFDD0
subject: On vc-frontend-next 3.5.0 every page reload shifts the footer ~700 px after first paint, giving CLS 0.20-0.24 on the home page and a category page in light and dark mode
plane: experiential
question: What is the initial-render layout shift on vc-frontend-next home and category pages?
questions:
  - text: Does the footer jump on page load on vc-frontend-next?
  - text: What CLS does a category page measure on the Next theme?
status: active
appliesTo:
  - axis: surface
    value: storefront-ui
  - axis: theme
    value: vc-frontend-next
anchors:
  - coordinate: /printers/multifunction-printers
evidence:
  - method: observation
    deployment: vcst_dev
    build: f92bfc6a9b7754c3
    conditions: theme=3.5.0-pr-55-8ba8-8ba81ecd (vc-frontend-next); platform=3.1112.0; store=B2B-store; viewport=1440x900
    defect: suspected
    at: 2026-12-14T11:22:38.618Z
    by: session:c66a22dd
    who: ivan-kalachikov
---
vcst_dev, theme 3.5.0-pr-55 (Next), Chromium 1440x900, signed-in multi-org buyer. layout-shift PerformanceObserver (buffered, hadRecentInput excluded) after reload, read 5 s later: category route /printers CLS 0.2245 dark (x3 identical) and 0.1997 light; home 0.2425 dark and 0.2095 light. The dominant source is div.vc-frame__footer moving 704-728 px at ~1.1-1.3 s (first laid out at y~752 under a 540 px main, then the listing grows main to ~2436 px). Smaller sources: ul.header-plate__links and the search input decorator (0 px move).
