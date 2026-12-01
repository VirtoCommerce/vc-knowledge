---
id: KB-D57BD35D
subject: New Admin product Videos blade 'Add video' only calls POST /api/catalog/videos/create and never saves, so the video is not persisted
plane: experiential
question: Does the Admin product Videos blade persist a video added by URL?
questions:
  - text: Why does a video added in the Admin Videos blade not appear in the list?
  - text: What does POST /api/catalog/videos/create do - does it save the video?
  - text: Which request saves a product video?
status: active
appliesTo:
  - axis: module
    value: catalog
  - axis: surface
    value: admin-spa
anchors:
  - coordinate: POST /api/catalog/videos/create
  - coordinate: POST /api/catalog/videos
  - coordinate: POST /api/catalog/videos/search
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: module:VirtoCommerce.Catalog=3.1055.0-alpha.2598
    defect: suspected
    at: 2026-12-01T11:28:16.540Z
    by: session:25a33e28
    who: kutasinaelena
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: platform=3.1106.0; module:VirtoCommerce.Catalog=3.1055.0-alpha.2598; module:VirtoCommerce.AdminShell=3.1101.0; role=admin
    at: 2026-12-01T11:49:08.330Z
    by: session:25a33e28
    bodyHash: 3bd6c52d6844
    defect: suspected
    who: kutasinaelena
    note: "Re-observed 3/3 with two real YouTube ids on a fresh product: only videos/create + videos/search, each create returns sortOrder 1 (nothing saved). Source (vc-module-catalog dev, vue/src/modules/pages/videos.vue add()) discards the createVideo result — neither api.videos.update nor the CatalogVideoDetails blade; legacy Angular video-add.js opens the details blade and saves via POST /api/catalog/videos, as the docs describe."
  - method: observation
    deployment: vcptcore_qa
    build: 72d127ef4cdd9465
    conditions: platform=3.1106.0; module:VirtoCommerce.Catalog=3.1055.0-alpha.2598; module:VirtoCommerce.AdminShell=3.1101.0; role=admin
    at: 2026-12-01T13:24:38.903Z
    by: session:25a33e28
    bodyHash: 3bd6c52d6844
    defect: VCST-7125
    who: kutasinaelena
    note: "Re-observed REG-2026-12-01-1246 on a product with 2 videos: Add video -> videos/create 200 (sortOrder 3, id null) then only videos/search; count stays 2."
---
On the vc-shell Admin (route #/catalog/catalog-product/{id} > More widgets > Videos), the blade has only a 'Video URL' field and 'Add video'. With a real YouTube URL, Add video sent POST /api/catalog/videos/create (200; body = video entity with id null and YouTube metadata: name, description, thumbnailUrl hqdefault.jpg, duration, uploadDate) followed only by POST /api/catalog/videos/search, which returned totalCount 0; the list stayed 'No videos'. Reproduced twice. POSTing the same entity array to POST /api/catalog/videos persisted it (search totalCount 1) and the blade then listed it. So videos/create is a non-persisting builder and the blade omits the save call. An invalid YouTube id returns 400 'Youtube video not found.' from videos/create. GET /api/catalog/videos/options reported isYouTubeApiKeyConfigured=true.
