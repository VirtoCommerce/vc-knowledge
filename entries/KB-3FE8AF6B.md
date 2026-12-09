---
id: KB-3FE8AF6B
subject: Query.customerReviews returns each review image url as the relative, unsuffixed /api/files/{id}
plane: experiential
question: What URL form does Query.customerReviews return in images.url for a customer review image?
questions:
  - text: Does the xAPI customerReviews query return absolute or relative review image URLs?
  - text: Is the _sm thumbnail suffix in review image URLs added by the backend or by the storefront?
status: active
appliesTo:
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.customerReviews
evidence:
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; module:VirtoCommerce.CustomerReviews=3.1014.0; store=B2B-store; role=anonymous
    at: 2026-12-09T22:19:45.629Z
    by: session:f2cbfdc9
    who: Lenajava1
---
Anonymous POST /graphql Query.customerReviews(storeId B2B-store, entityType Product, a product with 8 approved reviews, 4 of them with images) returned 200 with no errors[]; every images[].url was a relative path of the form /api/files/{32-hex id}, with no size suffix and no host, plus id and name. Any _sm/_md/_lg suffix seen on the wire is added by the client, not by xAPI.
