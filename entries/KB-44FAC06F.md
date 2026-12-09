---
id: KB-44FAC06F
subject: "xAPI GraphQL errors never carry ExecutionError.Data: extensions.data is always absent, so a module must put extra error values in ExecutionError.Extensions"
plane: experiential
question: Does an xAPI GraphQL error expose ExecutionError.Data as extensions.data?
questions:
  - text: Why is extensions.data missing from a GraphQL error on the storefront?
  - text: How should a module send a reason code with a GraphQL error so the storefront can read it?
  - text: Is ExposeData enabled in the Virto Commerce xAPI error info provider?
status: active
appliesTo:
  - axis: surface
    value: xapi
anchors:
  - coordinate: POST /graphql
  - coordinate: Mutation.setCartItemSubscription
evidence:
  - method: source
    deployment: VirtoCommerce.Xapi@3.1035.0
    conditions: module:VirtoCommerce.Xapi=3.1035.0; GraphQL.NET=8.8.3
    at: 2026-12-09T12:36:11.840Z
    by: session:9f4d4cb4
    who: Lenajava1
  - method: observation
    deployment: vcst_qa
    build: 9ca7cb25b2cd03a6
    conditions: platform=3.1111.0; ASPNETCORE_ENVIRONMENT=Development
    at: 2026-12-09T18:10:04.617Z
    by: session:f8a33924
    bodyHash: 46716ccfd0f3
    who: Lenajava1
    note: "2026-12-09: SYNTAX_ERROR, VALIDATION (updateContact, updateMemberAddresses) and API errors all carried .NET stack frames in errors[].extensions.details."
---
vc-module-x-api 3.1035.0 (src/VirtoCommerce.Xapi.Web/Module.cs) configures AddErrorInfoProvider with ExposeExtensions = true and ExposeExceptionDetails = IsDevelopment(), and never sets ExposeData. It builds on GraphQL.NET 8.8.3, where ErrorInfoProviderOptions.ExposeData defaults to false and ErrorInfoProvider writes extensions.data only when ExposeData is true. So anything a resolver puts in ExecutionError.Data (error.Data["reason"] = ...) is dropped from every response; only Code, Codes, Extensions (and details on a Development stand) reach the client. vc-module-return already works around this by copying its values into ExecutionError.Extensions. Seen live on vcst: setCartItemSubscription's SUBSCRIPTION_ERROR arrives with code, codes and details but no data, although the handler sets Data["reason"].
