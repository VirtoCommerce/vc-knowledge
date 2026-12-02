---
id: KB-A01F67CA
subject: A platform started with ASPNETCORE_ENVIRONMENT=Development never expires passwords, keeps the Backoffice signed in 12 hours and allows loopback OAuth clients
plane: experiential
question: What does ASPNETCORE_ENVIRONMENT=Development change on the platform?
questions:
  - text: Do passwords expire on a Development-mode platform?
  - text: Why are SQL queries no longer in the platform log?
  - text: Can an OAuth client use a client ID metadata document on localhost?
  - text: Why do asset URLs point to localhost:10645?
  - text: Is Development mode only for local machines?
status: active
appliesTo:
  - axis: environment
    value: development
  - axis: surface
    value: rest
anchors:
  - coordinate: POST /connect/token
  - coordinate: POST /api/platform/security/login
evidence:
  - method: source
    deployment: vc-platform@fa9e9176d
    conditions: ASPNETCORE_ENVIRONMENT=Development; platform=vc-platform@fa9e9176d
    at: 2026-12-02T12:16:05.216Z
    by: session:3fdd56ce
    who: Lenajava1
---
Read in vc-platform src/VirtoCommerce.Platform.Web/appsettings.Development.json at fa9e9176d (VCST-7103, merged 2026-12-02, after release 3.1107.0). IdentityOptions.User.MaxPasswordAge 0 (passwords never expire); Authorization.CookieExpireTimeSpan 12:00:00 (Backoffice stays signed in 12 hours); Authorization.ClientRegistration.ClientIdMetadataDocuments.AllowLoopbackInDevelopment true (OAuth clients may use client ID metadata documents hosted on localhost); Serilog levels of the ASP.NET Core template with Microsoft.EntityFrameworkCore.Database.Command and System.Net.Http.HttpClient at Warning, so executed SQL and HttpClient calls are no longer logged (set the EF key to Information to see SQL); SecurityHeaders.FrameOptions SameOrigin (Admin Shell shows apps in a same-origin iframe); Assets.FileSystem.PublicUrl and Content.FileSystem.PublicUrl point at http://localhost:10645/... - a non-local stand running in Development mode must override both or its asset and content links point at localhost. None of the Production hardening (password length, 30-min lockout, 90-day inactivity lock, 15-min Backoffice idle, Swagger/playground off, upload blacklist, MFA default) applies. Development mode is a run mode, not a synonym for a developer machine: a shared stand may run in it.
