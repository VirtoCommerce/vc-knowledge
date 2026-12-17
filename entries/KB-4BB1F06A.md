---
id: KB-4BB1F06A
subject: Query.skyflowCards authenticates with Payments:Skyflow:IntegrationsAccount and fails with Skyflow 403 "Insufficient permissions" when that service account's role cannot query the vault table
plane: experiential
question: Why does Query.skyflowCards fail with "Error trying to resolve field 'skyflowCards'" after the Skyflow credentials were rotated?
questions:
  - text: Which Skyflow service account does the saved cards query use?
  - text: What does 'Failed to get bearer token' in SkyflowClient mean?
  - text: Why does initializeCartPayment fail for Skyflow while skyflowCards gets a token?
  - text: Skyflow 403 Query failed. Insufficient permissions on saved cards
status: active
appliesTo:
  - axis: module
    value: skyflow
  - axis: surface
    value: xapi
anchors:
  - coordinate: Query.skyflowCards
  - coordinate: Mutation.initializeCartPayment
evidence:
  - method: observation
    deployment: virtostart
    conditions: module:VirtoCommerce.Skyflow=installed; setting:Payments:Skyflow:IntegrationsAccount=rotated 2026-12-17
    at: 2026-12-17T15:50:02.357Z
    by: session:9077e937
    who: Lenajava1
---
App Insights exceptions on the stand, 2026-12-17: before the credential update both Query.skyflowCards and Mutation.initializeCartPayment threw InvalidOperationException "Failed to get bearer token" (SkyflowClient.GetBearerTokenInternal: token endpoint returned no accessToken). After IntegrationsAccount credentials were replaced, skyflowCards got a token but Skyflow answered POST {vaultURI}/v1/vaults/{vaultId}/query with 403 grpc_code 7 "Query failed. Insufficient permissions. Verify your account permissions." while initializeCartPayment still failed with "Failed to get bearer token". Source (vc-module-skyflow SkyflowClient.Send) signs every vault call (query saved cards, GetCard, DeleteCard, outbound route invoke) with IntegrationsAccount; only SkyflowPaymentMethod.ProcessPaymentAsync (initializeCartPayment) uses PaymentFormAccount. So: token failure = that account's clientID/keyID/privateKey rejected by tokenURI; 403 on /query = IntegrationsAccount authenticated but its role lacks read/query on the table (code comments name Vault Viewer for the query and Vault Owner for GetCard/DeleteCard).
