---
id: KB-BF1FE47F
subject: "POST users/apikeys/{keyId}/regenerate does not validate the id length: a blank or 129+ character keyId answers 404 \"not found\", not the 400 id-length error that POST/PUT return"
plane: experiential
question: What does the API key regenerate endpoint return for a blank or over-128-character key id?
questions:
  - text: Does regenerate validate the API key id length like POST and PUT do?
  - text: regenerate API key with a 129 character id status code
status: active
appliesTo:
  - axis: module
    value: platform-security
  - axis: surface
    value: rest-api
anchors:
  - coordinate: POST /api/platform/security/users/apikeys/{id}/regenerate
  - coordinate: PUT /api/platform/security/users/apikeys
evidence:
  - method: observation
    deployment: vcptcore_regression
    build: 49d051c62da5076e
    conditions: platform=3.1076.20; role=administrator
    at: 2026-11-30T08:29:38.503Z
    by: session:d73f2151
    who: kutasinaelena
    note: "distinct: Neither entry states how regenerate treats a malformed path id; this records that only the body endpoints enforce the 1-128 id rule while regenerate answers 404, and that the 129-char body id now gives 400 rather than 500."
---
As administrator on Platform 3.1076.20: POST /api/platform/security/users/apikeys/{keyId}/regenerate with keyId of 128, 129 or 300 'a' characters, or '%20%20', returned 404 application/problem+json "The API key was not found. It may have been deleted.". The same 129-char id on POST and PUT /api/platform/security/users/apikeys body returned 400 "The API key id must be 1 to 128 characters long and not blank.", as did a blank id on PUT. So the id rule is enforced on the body endpoints only; regenerate treats any unmatched id as unknown.
