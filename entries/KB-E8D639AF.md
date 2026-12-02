---
id: KB-E8D639AF
subject: Admin shell $translate.instant and the translate filter return a non-key string containing {{ }} as written (not interpolated) on Platform 3.1039.24 / 3.1076.22
plane: experiential
question: Does the Admin shell interpolate text that is not a translation key but contains {{ }} (blade title, dialog, breadcrumb), or show it as written?
questions:
  - text: Why did a name like {{1+1}} show as 2 in an Admin blade title?
  - text: Does angular-translate in the Admin shell evaluate {{ }} in a missing translation id?
  - text: After vc-platform PR #3190, how does the translate filter treat non-key strings with curly braces?
status: active
appliesTo:
  - axis: framework
    value: admin-shell-angularjs
  - axis: surface
    value: admin-ui
anchors:
  - coordinate: GET /dist/app.js
evidence:
  - method: observation
    deployment: vcptcore_stable
    build: fd305a3efdafe148
    conditions: platform=3.1039.24; lang=en
    at: 2026-12-02T09:57:17.568Z
    by: session:9d222006
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_stable
    build: fd305a3efdafe148
    at: 2026-12-02T11:14:05.980Z
    by: session:9d222006
    bodyHash: 62c499a6f959
    who: kutasinaelena
    note: "Confirmed via UI: duplicate-role banner and Error details dialog show name with braces as typed on 3.1039.24."
  - method: observation
    deployment: vcptcore_qa1
    build: 5d3b40b05442331e
    conditions: platform=3.1107.0
    at: 2026-12-02T11:34:11.750Z
    by: session:9d222006
    bodyHash: 62c499a6f959
    who: kutasinaelena
    note: "Dev line on vcptcore_qa1: served /dist/app.js contains the decorator signature [\"$delegate\",\"$interpolate\",\"$translateSanitization\"]; confirmed through the UI path (duplicate-role Error details dialog shows {{1+1}} {{'x'}} as written), not a console probe."
---
In the signed-in Admin shell on Platform 3.1039.24 (and on the login page of 3.1076.22), the injector's $translate.instant('{{1+1}}') returned '{{1+1}}', $translate.instant('Product {{name}} saved', {name:'X'}) returned the string unchanged, and the translate filter on '{{2*3}} items' returned it as written. Real keys are unchanged: platform.commands.save -> 'Save'; platform.blades.module-detail.labels.update-version ('Update {{id}} to') with {id:'QA42'} -> 'Update QA42 to'. Before the hotfix (3.1039.23 / 3.1076.21) the served /dist/app.js lacked the decorator, and per the PR a non-key id with {{ }} was interpolated (e.g. {{1+1}} rendered 2). The change is a $translate decorator in i18n.js (vc-platform PR #3190); the dev line carries it in vc-module-admin-angular-js. Observed by console probe of the service, not through a UI path.
