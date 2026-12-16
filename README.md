# ThunderID for ASP.NET Core

### Demo Video: https://youtu.be/b-5aoKk2iO8?si=nf90HKBJ_BOGLfVw

Sign users in to ASP.NET Core apps with [ThunderID](https://github.com/thunder-id/thunderid), the
open-source IAM stack, keep their tokens fresh, sign them out at ThunderID too, and log them out
when their ThunderID session ends.

ASP.NET Core already speaks OpenID Connect, so this library doesn't reimplement login. It sets the
options ThunderID needs that differ from ASP.NET Core's defaults, and it adds the one piece ASP.NET
Core doesn't have at all: a receiver for **OIDC back-channel logout**.

![Back-channel logout sequence](docs/backchannel-logout.png)

## Install

```powershell
dotnet add package ThunderID.AspNetCore
```

Requires .NET 10. From 1.0.0 the package follows semantic versioning: see
[Versioning](#versioning).

**Specification:** implements the
[ThunderID SDK specification](https://github.com/thunder-id/thunderid/blob/main/docs-internals/sdk-development/spec.md)
v0.9, as a Framework Specific SDK for ASP.NET Core.

**Tested with:** ThunderID built from commit
[`46a6afc35`](https://github.com/thunder-id/thunderid/commit/46a6afc350d85201d75027f18257492875abbf0b),
which the [end-to-end tests](#end-to-end-tests) run against every night. Against ThunderID v1.1.1,
the latest release, 8 of the 10 end-to-end tests pass: everything works except back-channel logout,
because v1.1.1 doesn't put `sid` in ID tokens or send back-channel logout requests.

**Layers:** there's no ThunderID .NET SDK to build on, so the protocol layer is ASP.NET Core's own
OpenID Connect and JWT bearer handlers (`Microsoft.AspNetCore.Authentication.OpenIdConnect`,
`Microsoft.AspNetCore.Authentication.JwtBearer`). This package covers the Framework Specific layer
(configuration, sign-in and sign-out wiring, the API scope policy) and does one piece of protocol
work itself, validating back-channel logout tokens. Delegating the protocol layer this way is a
deliberate deviation from the specification's layering rule.

## What's in the box

| API | What it does |
|---|---|
| `services.AddThunderID(...)` | Cookie + OpenID Connect sign-in with ThunderID's settings: `response_mode=query`, a nonce within ThunderID's 64-character limit, PKCE, short JWT claim names, a `name` fallback from `given_name` and `family_name`, and an optional RFC 8707 `resource`. Refreshes the session's tokens ahead of expiry (see [Tokens](#tokens)). Also registers the back-channel logout validator and session store. Checks its configuration when the app starts (see [Configuration](#configuration)). |
| `services.AddThunderID(configuration.GetSection("ThunderID"))` | The same, with the settings read from configuration. A reload applies a new `ClientSecret`, `Scopes`, `Resource` or `RefreshBeforeExpiry` without a restart (see [Changing settings without a restart](#changing-settings-without-a-restart)). |
| `HttpContext.GetThunderIDAccessTokenAsync()` | The signed-in user's access token, refreshed first if it was close to expiry, or null without a session. |
| `HttpContext.ExchangeThunderIDTokenAsync(request)` | RFC 8693 token exchange: trades the user's access token for one meant for another resource server. The session's own tokens don't change. |
| `ThunderIDJwt.DecodeUnverified(token)` | Reads a JWT's claims **without verifying it**, to show or log them. Never use it to authorize. |
| `HttpContext.SignOutOfThunderIDAsync(redirectUri)` | Signs out at ThunderID and locally: revokes the refresh token (or the access token, when there's no refresh token) at ThunderID's revocation endpoint, clears the cookie, then redirects to ThunderID's end-session endpoint. The cookie is cleared even when revocation fails, and the returned `ThunderIDSignOutResult` says so (see [Sign-out](#sign-out)). |
| `app.MapThunderIDBackchannelLogout()` | `POST /backchannel-logout`. Validates ThunderID's `logout_token` and records the session as ended. The next request with that session's cookie is signed out. An overload takes a callback that receives the ended session's `sid` and `sub`. |
| `services.AddThunderIDApi(...)` | JwtBearer for APIs, keeping claim names as they appear in the token. |
| `AddScopePolicy(name, scopes...)` | Authorization policy for ThunderID's space-delimited `scope` claim, which `RequireClaim("scope", ...)` can't match. |
| `ILogoutSessionStore` | Where ended sessions are kept. In memory by default; register your own to replace it. |

```csharp
using ThunderID.AspNetCore;
using ThunderID.AspNetCore.BackchannelLogout;

// Web app
builder.Services.AddThunderID(options =>
{
    options.Authority = builder.Configuration["ThunderID:Authority"]!;
    options.ClientId = builder.Configuration["ThunderID:ClientId"]!;
    options.ClientSecret = builder.Configuration["ThunderID:ClientSecret"];
});
// ...
app.MapThunderIDBackchannelLogout("/backchannel-logout");
app.MapPost("/signout", async (HttpContext context) => { await context.SignOutOfThunderIDAsync("/"); });

// API
builder.Services.AddThunderIDApi(options =>
{
    options.Authority = builder.Configuration["ThunderID:Authority"]!;
    options.Audience = builder.Configuration["ThunderID:Audience"]!;
});
builder.Services.AddAuthorizationBuilder()
    .AddScopePolicy("billing:read", "billing:read");
```

## Quickstart

This runs the two samples: `samples/WebApp` (Razor Pages, `https://localhost:7101`) and
`samples/Api` (`https://localhost:7102`).

### 1. Prerequisites

- .NET 10 SDK.
- A trusted ASP.NET Core development certificate: `dotnet dev-certs https --trust`.
- **ThunderID built from `main`.** Back-channel logout delivery isn't in a release yet (v1.1.1,
  the latest, doesn't include it). Build with `pwsh ./build.ps1 build` from a native PowerShell terminal, then unzip
  `target/dist/thunderid-*-win-x64.zip` (or your platform's zip).

### 2. Configure and start ThunderID

1. Add this to the server's `deployment.yaml`. It lets ThunderID deliver logout tokens to
   `localhost`, which it refuses by default. Local development only.
   ```yaml
   oauth:
     logout:
       backchannel:
         reject_private_addresses: false
   ```
2. On a fresh unzip, run `setup.ps1` once with `ADMIN_PASSWORD` set (it generates the keys and
   the admin user), then `start.ps1` (`setup.sh` and `start.sh` on macOS and Linux). The server
   listens on `https://localhost:8090`.
3. Trust ThunderID's self-signed certificate, or .NET won't fetch the discovery document
   (`IDX20803 ... UntrustedRoot`). For development only, from the server's folder:
   ```powershell
   # Windows
   Import-Certificate -FilePath config\certs\server.cert -CertStoreLocation Cert:\CurrentUser\Root
   ```
   ```bash
   # macOS
   security add-trusted-cert -r trustRoot -k ~/Library/Keychains/login.keychain-db config/certs/server.cert

   # Debian and Ubuntu
   sudo cp config/certs/server.cert /usr/local/share/ca-certificates/thunderid.crt
   sudo update-ca-certificates

   # Fedora and RHEL
   sudo cp config/certs/server.cert /etc/pki/ca-trust/source/anchors/thunderid.crt
   sudo update-ca-trust
   ```
4. On macOS, also turn on .NET's TLS 1.3 support in the terminal you run the samples from.
   ThunderID accepts only TLS 1.3 by default, and .NET on macOS stops at TLS 1.2 unless told
   otherwise, so every request to ThunderID fails with `bad protocol version`:
   ```bash
   export DOTNET_SYSTEM_NET_SECURITY_USENETWORKFRAMEWORK=1
   ```

### 3. Register the web app in the ThunderID console

| Setting | Value |
|---|---|
| Application type | Web application, confidential, with a client secret |
| Grant types | Authorization code, PKCE required, and refresh token (sign-out revokes it) |
| Redirect URI | `https://localhost:7101/signin-oidc` |
| Post-logout redirect URI | `https://localhost:7101/signout-callback-oidc` |
| Back-channel logout URI | `https://localhost:7101/backchannel-logout` |
| Client authentication method | **`client_secret_post`** (ASP.NET Core sends the secret in the body, and ThunderID enforces the registered method) |
| Login flow | A flow with an **SSO check and a session step**. Without a session there's no `sid` and nothing to log out |
| Allowed user types | `Person` (this fills the attribute list in the scope mapper) |
| Scope claims | `profile` releases `given_name`, `email` releases `email`, and both are allowed in the ID token |

Create a user to sign in with.

To try the API too, create a resource server with identifier `https://localhost:7102`, a resource
`billing` with an action `read` (the permission is `billing:read`), and a role that grants it.
Assign the role to your user.

### 4. Configure the samples

Set your client ID and secret. Configuration keys use ASP.NET Core's usual sources, so either
user-secrets or environment variables work (`ThunderID:ClientId` becomes `ThunderID__ClientId`).

```powershell
dotnet user-secrets set "ThunderID:ClientId" "<client id>" --project samples/WebApp
dotnet user-secrets set "ThunderID:ClientSecret" "<client secret>" --project samples/WebApp
```

| Key | Project | Default in `appsettings.json` |
|---|---|---|
| `ThunderID:Authority` | WebApp, Api | `https://localhost:8090` |
| `ThunderID:ClientId` | WebApp | empty; the app won't start until you set yours |
| `ThunderID:ClientSecret` | WebApp | none, use user-secrets or an environment variable |
| `BillingApi:BaseUrl` | WebApp | `https://localhost:7102`, also sent as the `resource` |
| `ThunderID:Audience` | Api | `https://localhost:7102` |

### 5. Run

```powershell
dotnet run --project samples/Api
dotnet run --project samples/WebApp
```

Open `https://localhost:7101`, sign in, and look at **Claims** and **Call API**. Then end the
session at ThunderID from somewhere else, for example another tab in the same browser opening:

```text
https://localhost:8090/oauth2/logout?client_id=<client id>&post_logout_redirect_uri=https://localhost:7101/signout-callback-oidc
```

Refresh the first tab: you're signed out.

### Tests

```powershell
dotnet test
```

250 tests, no network access. They cover every logout token rejection rule, the session store,
the endpoint (status codes, content type, body cap, `no-store`, cookie revocation) and its
callback, sign-out (revocation before the cookie is cleared, and each way revocation can fail),
token refresh (timing, one refresh for concurrent requests, refused and unreachable), token
exchange, decoding, configuration reload, every error code, the scope policy, the discovery issuer
check, and the configuration checks at startup.

### End-to-end tests

`tests/ThunderID.AspNetCore.E2E` signs in, signs up, signs out, receives back-channel logout,
refreshes tokens and exchanges them against a real ThunderID in Docker, with a Playwright browser. The ThunderID is built from a pinned
commit and set up entirely from the files in `tests/e2e/thunderid`; its
[README](tests/e2e/thunderid/README.md) has the steps. The credentials in those files are fixed
**test-only** values for that container; never reuse them.

They run every night in CI (`.github/workflows/nightly-e2e.yml`) and on demand, not on pull
requests.

## Configuration

`AddThunderID` and `AddThunderIDApi` check their settings when the app starts, before any call to
ThunderID, so a mistake stops the app from starting rather than failing the first sign-in. It
throws a `ThunderIDRuntimeException` with code `ASPNETCORE-CONFIG-VAL-IV01` whose message lists
every failed setting by name, never its value, for example `The ThunderID settings are invalid:
Authority must be an absolute https URL. ClientId is required.`

- `Authority` must be an absolute `https` URL, and `ClientId` (web app) or `Audience` (API) must be
  set.
- The security checks can't be turned off, including through ASP.NET Core's own options (for
  example `PostConfigure`): PKCE, the `code` response type, the nonce, and issuer, audience,
  lifetime and signature validation. A weakened setting fails startup with the same error.
- `RefreshBeforeExpiry` can't be negative.
- The discovery document's `issuer` must equal `Authority` exactly, or none of its endpoints or
  keys are used. The comparison is exact, so `https://localhost:8090/` and `https://localhost:8090`
  don't match. Use the value ThunderID's discovery document reports.

**Default scopes:** `openid profile email`, plus anything in `Scopes`. The specification's default
is `openid` alone. This package asks for `profile` and `email` because most apps show the signed-in
user's name and email, and without those scopes ThunderID releases neither.

The specification's configuration keys, and what this package does with each:

| Spec key | Here |
|---|---|
| `baseUrl` | `Authority`, ASP.NET Core's name for it |
| `clientId`, `clientSecret`, `scopes` | `ClientId`, `ClientSecret`, `Scopes` |
| `backchannelLogout` | `app.MapThunderIDBackchannelLogout(path)`, with the store from `ILogoutSessionStore` |
| `afterSignInUrl`, `afterSignOutUrl` | ASP.NET Core's `AuthenticationProperties.RedirectUri` on `Challenge` and `SignOut` |
| `signInOptions` | ASP.NET Core's `OpenIdConnectOptions.AdditionalAuthorizationParameters`. Parameters the SDK sets itself (`client_id`, `redirect_uri`, `code_challenge`, `code_challenge_method`, `state`) are ignored, and a warning at startup names them |
| `http`, `tokenRequest` | ASP.NET Core's `BackchannelHttpHandler` and `BackchannelTimeout` |
| `storage` | ASP.NET Core's cookie. Supply an `ITicketStore` through `CookieAuthenticationOptions.SessionStore` to keep sessions on the server. The cookie's Data Protection encryption covers the tokens only while they're in the cookie: with an `ITicketStore`, they're protected only as well as that store protects them |
| `tokenValidation` | Not configurable: validation is always on |
| `discovery`, `endpoints` | Not supported: endpoints always come from `Authority`'s discovery document |
| `mode`, `applicationId` | Not supported: redirect mode only |
| `grantType` | Not supported: authorization code only |
| `instanceId` | Not supported: one ThunderID sign-in scheme per app (a second `AddThunderID` throws) |
| `tokenLifecycle` | `RefreshBeforeExpiry`, default 60 seconds (see [Tokens](#tokens)) |
| `signInUrl`, `signUpUrl`, `signOutOptions`, `signUpOptions`, `authorizationDetails` | Not supported |
| `allowedExternalUrls` | Not applicable: the SDK never attaches tokens to outbound requests; your code does |
| `organizationHandle`, `organizationChain` | Not supported |
| `session`, `preferences`, `components`, `extensions` | Not applicable: browser and UI SDKs only |

## Changing settings without a restart

This is the specification's `reInitialize`. Pass a configuration section instead of a callback:

```csharp
builder.Services.AddThunderID(builder.Configuration.GetSection("ThunderID"));
```

```json
{
  "ThunderID": {
    "Authority": "https://localhost:8090",
    "ClientId": "<client id>",
    "Scopes": [ "billing:read" ],
    "RefreshBeforeExpiry": "00:02:00"
  }
}
```

Keep `ClientSecret` out of `appsettings.json`: user-secrets, an environment variable
(`ThunderID__ClientSecret`) or a secret store fill in the same key.

When the configuration reloads, for example after `appsettings.json` is edited or a secret store
rotates the secret, the new values apply without a restart:

- `ClientSecret` from the next call to ThunderID's token endpoint;
- `Scopes` and `Resource` from the next sign-in;
- `RefreshBeforeExpiry` from the next request.

A reload applies whole or not at all. In these cases nothing changes, and a warning names the
setting, never its value:

| Reload | Code |
|---|---|
| `Authority` or `ClientId` changed. Sessions, the issuer check and back-channel logout depend on them, so restart the app to change them | `ASPNETCORE-CONFIG-RLD-IV01` |
| An invalid value, such as a negative or unreadable `RefreshBeforeExpiry` | `ASPNETCORE-CONFIG-VAL-IV01` |

`Authority` is compared as written, so adding or removing a trailing slash counts as a change. A
reload that leaves ThunderID's settings as they were does nothing. Invalid settings at startup fail
the same way as with the callback (see [Configuration](#configuration)).

## Sign-out

`SignOutOfThunderIDAsync` does, in order:

1. Revokes the refresh token at ThunderID (RFC 7009), or the access token when there's no
   refresh token. The revocation endpoint comes from the same discovery document as sign-in, so
   the issuer check covers it too. It gives up after 10 seconds.
2. Clears the session cookie, whatever happened in step 1.
3. Redirects to ThunderID's end-session endpoint, which ends the ThunderID session and returns to
   `redirectUri`.

With no session, it revokes nothing and redirects to `redirectUri`, and the result reports no failure.

If revocation fails, `RevocationFailed` is true and `RevocationError` is a `ThunderIDException`
saying why (see [Errors](#errors)). Sign-out itself never throws for it. The user is still signed
out locally, but the token stays valid at ThunderID until it expires, so tell the user or log it:

```csharp
app.MapPost("/signout", async (HttpContext context, ILogger<Program> logger) =>
{
    var result = await context.SignOutOfThunderIDAsync("/");
    if (result.RevocationError is { } error)
    {
        logger.LogWarning(error, "Signed out locally, but ThunderID didn't revoke the token ({Code})", error.Code);
    }
});
```

Don't write to the response after calling it: it has already set the redirect.

ThunderID issues a refresh token only when the app's grant types include `refresh_token`. Without
one, sign-out revokes the access token.

## Back-channel logout callback

To act when ThunderID ends a session, for example to clear a server-side cache for that user,
pass a callback:

```csharp
app.MapThunderIDBackchannelLogout("/backchannel-logout", context =>
{
    // context.SessionId is the ended sid, context.Subject the sub; either may be null.
    return Task.CompletedTask;
});
```

It runs after the logout is recorded, and only for a valid token. If it throws, the exception is
logged and ThunderID still gets `200`, because the session has already ended. It doesn't say how
many sessions ended: cookie sessions end on their next request, so the count isn't known.

## Tokens

### Refresh

On each request with a session, `AddThunderID` checks when the access token expires. Within
`RefreshBeforeExpiry` of that (default 60 seconds), it sends the refresh token to ThunderID and
rewrites the cookie with the new tokens before your code runs, so `GetTokenAsync("access_token")`
and `GetThunderIDAccessTokenAsync()` return the new access token.

- ThunderID issues a refresh token only when the app's grant types include `refresh_token`.
  Without one, the session keeps its access token until it expires.
- ThunderID rotates the refresh token on each use, and treats an old one sent again as a replay:
  it revokes all the session's tokens. So each refresh token is sent once. Requests that arrive
  together share one refresh, and for 60 seconds afterwards a request that still carries the old
  cookie gets the same new tokens instead of sending the old refresh token again.
- **ThunderID refuses the refresh** (a 4xx, such as `invalid_grant` after the session was
  revoked): the local session ends. The cookie is cleared and the request continues signed out,
  so a protected page sends the user to sign in. Logged as a warning with `JS-AUTH_CORE-RAT2-HE04`.
- **ThunderID can't be reached**, doesn't answer within 10 seconds, or answers with a 5xx: the
  session keeps its current tokens and the next request tries again. Logged as a warning with the
  code.
- Back-channel logout is checked first, so a session ThunderID has ended is never refreshed.

### Access token

```csharp
// Null without a session, or after a refused refresh ended it.
var accessToken = await HttpContext.GetThunderIDAccessTokenAsync();
```

When ThunderID couldn't be reached to refresh it, this is the current token, which may be close to
expiry.

### Token exchange

```csharp
var exchanged = await HttpContext.ExchangeThunderIDTokenAsync(new ThunderIDTokenExchangeRequest
{
    Resource = "https://billing.example.com",
});
// exchanged.AccessToken has "https://billing.example.com" as its audience.
```

- The app's grant types in ThunderID must include `urn:ietf:params:oauth:grant-type:token-exchange`.
- `Resource` must be a resource server registered in ThunderID. Otherwise ThunderID answers `400`
  `invalid_target`, thrown as a `ThunderIDApiException` with code `JS-AUTH_CORE-RCG-HE03`.
- By default it exchanges the signed-in user's access token, refreshed first if due. Set
  `SubjectToken` to exchange another token.
- ThunderID leaves out scopes the user isn't allowed, without an error, so check
  `exchanged.Scopes`. It doesn't use `Audience` (set `Resource` instead), and it doesn't issue a
  refresh token through an exchange.
- The request is checked before anything is sent, and every problem is reported at once, by field
  name, with `ASPNETCORE-TOKEN_EXCHANGE-EXC-IV01`.
- The session's own tokens never change.

### Reading a token's claims

```csharp
var claims = ThunderIDJwt.DecodeUnverified(accessToken);
var audience = claims["aud"];
```

**It doesn't verify anything:** not the signature, the issuer, the audience or the expiry. Use it
to show or log what a token says, never to decide what a caller may do; an API validates tokens
with `AddThunderIDApi`. A value that isn't a JWT with a JSON payload throws a
`ThunderIDRuntimeException` with code `JS-CRYPTO_UTIL-DIT-IV02`, and the message never quotes it.

## Errors

Every error this package raises is a `ThunderIDException`, so one `catch` covers them all:

| Type | When | Adds |
|---|---|---|
| `ThunderIDException` | The base type | `Code`, which never changes meaning, and `Origin`, always `"ThunderID.AspNetCore"` |
| `ThunderIDApiException` | ThunderID answered with an HTTP error | `StatusCode` and `StatusText`, for example `400` and `"Bad Request"` |
| `ThunderIDRuntimeException` | Anything else: invalid settings or arguments, a check that failed, ThunderID unreachable | |

The codes are constants in `ThunderIDErrorCodes`, so you can `switch` on them. Where ThunderID's
JavaScript SDKs have a code for the same condition, it's the same string here. When the failure
came from something else, such as a network error or the framework's own exception, that is the
`InnerException`. Messages never contain a token, an authorization code or a secret.

Where each kind of error reaches your code:

| Operation | How you get the error |
|---|---|
| Startup | Thrown when the app starts |
| `AddScopePolicy`, `LogoutTokenValidator`, `InMemoryLogoutSessionStore` | Thrown by the call, for an invalid argument |
| `MapThunderIDBackchannelLogout`, `SignOutOfThunderIDAsync`, `GetThunderIDAccessTokenAsync` or `ExchangeThunderIDTokenAsync` without `AddThunderID` | Thrown by the call |
| Fetching ThunderID's discovery document or keys, during sign-in or an API request | Thrown from the request; ASP.NET Core may wrap it, so look along `InnerException` |
| The sign-in callback | ASP.NET Core's `AuthenticationFailureException`, with the `ThunderIDException` as its `InnerException`; inside your `OnRemoteFailure`, it's `context.Failure` itself |
| Sign-out | `ThunderIDSignOutResult.RevocationError`; sign-out doesn't throw |
| Token refresh | Logged as a warning. A refusal ends the session, so the request continues signed out |
| `ExchangeThunderIDTokenAsync`, `ThunderIDJwt.DecodeUnverified` | Thrown by the call |
| A configuration reload | Logged as a warning; the previous settings stay |
| Back-channel logout | The endpoint answers `400` and logs the code; `LogoutTokenValidator.ValidateAsync` returns it in `Error` |

To send the user somewhere useful when sign-in fails, handle `OnRemoteFailure`. Your handler runs
after this package has set `context.Failure` to the ThunderID error:

```csharp
builder.Services.Configure<OpenIdConnectOptions>(OpenIdConnectDefaults.AuthenticationScheme, options =>
{
    options.Events.OnRemoteFailure = context =>
    {
        if (context.Failure is ThunderIDException error)
        {
            context.Response.Redirect("/sign-in-failed?code=" + Uri.EscapeDataString(error.Code));
            context.HandleResponse();
        }

        return Task.CompletedTask;
    };
});
```

Two limits on sign-in callback errors: if you set `options.Backchannel` yourself, a refused
authorization code is reported as a `ThunderIDRuntimeException` without ThunderID's status, and if
you use `options.EventsType`, your events replace this package's, so `context.Failure` is
ASP.NET Core's own exception.

Every code:

| Code | `ThunderIDErrorCodes` | Type | Raised when |
|---|---|---|---|
| `ASPNETCORE-CONFIG-VAL-IV01` | `InvalidSettings` | Runtime | A setting is missing, invalid or weakened, at startup |
| `ASPNETCORE-CONFIG-REG-NF01` | `NotRegistered` | Runtime | An operation is used without `AddThunderID` |
| `ASPNETCORE-SCOPE_POLICY-ASP-IV01` | `ScopePolicyHasNoScopes` | Runtime | `AddScopePolicy` is given no scopes |
| `ASPNETCORE-LOGOUT_TOKEN-CTOR-IV01` | `ValidatorHasNoClientId` | Runtime | `LogoutTokenValidator` is given no client ID |
| `ASPNETCORE-SESSION_STORE-CTOR-IV01` | `SessionStoreRetentionInvalid` | Runtime | `InMemoryLogoutSessionStore` is given a retention that isn't positive |
| `ASPNETCORE-DISCOVERY-GC-IV01` | `DiscoveryIssuerMismatch` | Runtime | The discovery document's issuer isn't `Authority` |
| `ASPNETCORE-DISCOVERY-GC-HE01` | `DiscoveryRejected` | API | ThunderID answered the request for its discovery document or keys with an error |
| `ASPNETCORE-DISCOVERY-GC-NE01` | `DiscoveryUnavailable` | Runtime | The discovery document or keys couldn't be fetched |
| `ASPNETCORE-SIGN_IN-CB-HE01` | `SignInTokenRequestRejected` | API (Runtime with your own `Backchannel`) | ThunderID's token endpoint refused the authorization code |
| `ASPNETCORE-SIGN_IN-CB-IV01` | `SignInErrorResponse` | Runtime | ThunderID sent an error to the callback, such as `access_denied` |
| `ASPNETCORE-SIGN_IN-CB-IV02` | `SignInCallbackInvalid` | Runtime | The callback failed a check: state, correlation, nonce or ID token |
| `ASPNETCORE-SIGN_OUT-REV-HE01` | `RevocationRejected` | API | ThunderID's revocation endpoint answered with an error |
| `ASPNETCORE-SIGN_OUT-REV-NE01` | `RevocationUnreachable` | Runtime | The revocation endpoint couldn't be reached |
| `ASPNETCORE-SIGN_OUT-REV-NE02` | `RevocationTimedOut` | Runtime | The revocation endpoint didn't answer within 10 seconds |
| `ASPNETCORE-SIGN_OUT-REV-NF01` | `RevocationEndpointMissing` | Runtime | The discovery document has no `revocation_endpoint` |
| `JS-AUTH_CORE-RAT2-HE04` | `RefreshRejected` | API | ThunderID's token endpoint refused the refresh token (a 4xx), so the local session ends |
| `ASPNETCORE-REFRESH-RAT-HE01` | `RefreshServerError` | API | ThunderID's token endpoint answered the refresh with a 5xx; the session is kept |
| `ASPNETCORE-REFRESH-RAT-IV01` | `RefreshResponseInvalid` | Runtime | The refresh answer isn't a token response; the session is kept |
| `JS-AUTH_CORE-RAT2-NR03` | `RefreshUnreachable` | Runtime | The token endpoint couldn't be reached to refresh; the session is kept |
| `ASPNETCORE-REFRESH-RAT-NE01` | `RefreshTimedOut` | Runtime | The token endpoint didn't answer the refresh within 10 seconds; the session is kept |
| `JS-AUTH_CORE-RAT2-NF02` | `RefreshEndpointMissing` | Runtime | The discovery document has no `token_endpoint` to refresh with |
| `ASPNETCORE-TOKEN_EXCHANGE-EXC-IV01` | `TokenExchangeInvalid` | Runtime | The token exchange request is invalid, so it wasn't sent |
| `ASPNETCORE-TOKEN_EXCHANGE-EXC-NF01` | `TokenExchangeNoSubject` | Runtime | No subject token was given and no user is signed in |
| `JS-AUTH_CORE-RCG-NF01` | `TokenExchangeEndpointMissing` | Runtime | The discovery document has no `token_endpoint` to exchange at |
| `JS-AUTH_CORE-RCG-HE03` | `TokenExchangeRejected` | API | ThunderID's token endpoint refused the exchange |
| `JS-AUTH_CORE-RCG-NE02` | `TokenExchangeUnreachable` | Runtime | The token endpoint couldn't be reached for the exchange |
| `ASPNETCORE-TOKEN_EXCHANGE-EXC-NE01` | `TokenExchangeTimedOut` | Runtime | The token endpoint didn't answer the exchange within 10 seconds |
| `ASPNETCORE-TOKEN_EXCHANGE-EXC-IV02` | `TokenExchangeResponseInvalid` | Runtime | The exchange answer has no access token |
| `JS-CRYPTO_UTIL-DIT-IV02` | `JwtMalformed` | Runtime | `ThunderIDJwt.DecodeUnverified` was given something that isn't a JWT with a JSON payload |
| `ASPNETCORE-CONFIG-RLD-IV01` | `ReloadImmutableSetting` | Runtime | A configuration reload changed `Authority` or `ClientId`; the previous settings stay |
| `ASPNETCORE-BCL_ENDPOINT-HBL-IV01` | `BackchannelContentType` | Runtime | The logout request isn't `application/x-www-form-urlencoded` |
| `ASPNETCORE-BCL_ENDPOINT-HBL-IV02` | `BackchannelBodyTooLarge` | Runtime | The logout request body is over the size cap |
| `ASPNETCORE-BCL_ENDPOINT-HBL-IV03` | `BackchannelTokenCount` | Runtime | The logout request doesn't carry exactly one `logout_token` |
| `NODE-AUTH_CLIENT-HBL-IV01` | `LogoutTokenReplayed` | Runtime | The logout token's `jti` was already used |
| `ASPNETCORE-LOGOUT_TOKEN-VLT-IV01` | `LogoutTokenMissing` | Runtime | The logout token is missing |
| `ASPNETCORE-LOGOUT_TOKEN-VLT-IV02` | `LogoutTokenTooLarge` | Runtime | The logout token is too large |
| `JS-AUTH_HELPER-VLT-IV01` | `LogoutTokenMalformed` | Runtime | The logout token isn't a signed JWT |
| `JS-LOGOUT_TOKEN-VLTC-IV02` | `LogoutTokenType` | Runtime | The logout token's `typ` isn't `logout+jwt` |
| `JS-LOGOUT_TOKEN-VLTC-IV03` | `LogoutTokenAlgorithm` | Runtime | The logout token's signing algorithm isn't one ThunderID lists |
| `JS-LOGOUT_TOKEN-VLTC-IV04` | `LogoutTokenNonce` | Runtime | The logout token carries a `nonce` |
| `JS-LOGOUT_TOKEN-VLTC-IV05` | `LogoutTokenEvent` | Runtime | The logout token's `events` has no back-channel logout member |
| `JS-LOGOUT_TOKEN-VLTC-IV06` | `LogoutTokenIssuer` | Runtime | The logout token's issuer isn't ThunderID's |
| `JS-LOGOUT_TOKEN-VLTC-IV07` | `LogoutTokenAudience` | Runtime | The logout token's audience doesn't include the client ID |
| `JS-LOGOUT_TOKEN-VLTC-IV08` | `LogoutTokenIssuedAt` | Runtime | The logout token's `iat` is missing or in the future |
| `JS-LOGOUT_TOKEN-VLTC-IV09` | `LogoutTokenExpired` | Runtime | The logout token has expired, or has no `exp` |
| `ASPNETCORE-LOGOUT_TOKEN-VLT-IV03` | `LogoutTokenNotYetValid` | Runtime | The logout token's `nbf` is in the future |
| `JS-LOGOUT_TOKEN-VLTC-IV11` | `LogoutTokenNoSessionOrSubject` | Runtime | The logout token has neither `sid` nor `sub` |
| `JS-LOGOUT_TOKEN-VLTC-IV12` | `LogoutTokenJwtIdMissing` | Runtime | The logout token has no `jti` |
| `JS-CRYPTO_HELPER-VLTS-IV01` | `LogoutTokenSignature` | Runtime | The logout token's signature is invalid |
| `ASPNETCORE-LOGOUT_TOKEN-VLT-IV04` | `LogoutTokenSigningKeyUnknown` | Runtime | The logout token's key isn't in ThunderID's JWKS, even after a re-fetch |
| `ASPNETCORE-LOGOUT_TOKEN-VLT-IV05` | `LogoutTokenInvalid` | Runtime | The logout token failed a check not listed above |

## Protecting routes

ThunderID's Express SDK protects a route with `protect()`. In ASP.NET Core you use the framework's
own authorization, with the schemes this package sets up:

| Express | ASP.NET Core | Without a valid session or token |
|---|---|---|
| `protect()` on a page | `.RequireAuthorization()` with `AddThunderID` | Redirects to ThunderID to sign in (Express answers `401`) |
| `protect(onUnauthenticated)` | `.RequireAuthorization()`, plus `options.Events.OnRedirectToIdentityProvider` calling `context.HandleResponse()` and writing your own response | Your response |
| (no equivalent) | `.RequireAuthorization()` with `AddThunderIDApi` | `401` with `WWW-Authenticate: Bearer` |
| (no equivalent) | `.RequireAuthorization("policy")` with `AddScopePolicy` | `401` without a token, `403` with a token that lacks the scope |

A session ended by back-channel logout counts as no session. A protected route used without
`AddThunderID` or `AddThunderIDApi` fails with ASP.NET Core's own `InvalidOperationException`, at
startup or on the first request, and is never let through.

## Running in production

- **Protect and share the Data Protection keys.** The session cookie, the tokens inside it, and the
  sign-in `state` are encrypted with ASP.NET Core Data Protection. On Windows its keys are
  protected with DPAPI; on Linux they aren't encrypted at rest by default. With more than one
  instance, every instance needs the same keys, or a cookie issued by one can't be read by another.
  See Microsoft's [Data Protection configuration](https://learn.microsoft.com/aspnet/core/security/data-protection/configuration/overview).
- **Keep request logs below Information for the callback path.** ASP.NET Core's request logging
  writes the full `/signin-oidc?code=...` URL at Information level, authorization code included.
  The project templates don't turn it on, but if you do, filter that path.
- **Register back-channel logout.** Besides logging users out when their ThunderID session ends,
  it ends copies of a session cookie: the cookie holds the whole session, so deleting it in the
  browser doesn't invalidate a copy, but once ThunderID sends the logout token, any cookie for that
  session is refused.
- **Use a shared `ILogoutSessionStore`** with more than one instance (see [Limits](#limits)).

## Why these defaults

Where ASP.NET Core and ThunderID don't fit together out of the box, and what handles each case:

| Area | Finding | Handled by |
|---|---|---|
| PAR | .NET 9 uses PAR automatically because ThunderID advertises it, and sends the secret in the body | Register the app as `client_secret_post` |
| `response_mode` | ASP.NET Core defaults to `form_post`; ThunderID accepts only `query`, and discovery doesn't say so | `AddThunderID` |
| Nonce | ASP.NET Core's nonce is 115 characters; ThunderID's limit is 64 | `AddThunderID` (62-character nonce) |
| Claim names | `sub` arrives as `.../claims/nameidentifier` and `User.Identity.Name` is null | `AddThunderID` |
| `sid` | Missing unless the app's login flow has a session step | Console configuration |
| Profile claims | Scopes release nothing until the app has scope mappings, ID token attributes and allowed user types | Console configuration |
| Access token `aud` | Comes from the `resource` parameter (RFC 8707) | `ThunderIDOptions.Resource` |
| `scope` claim | One space-delimited string, so `RequireClaim("scope", "billing:read")` always fails | `AddScopePolicy` |
| Back-channel logout | ThunderID delivers a correct, signed `logout+jwt` within a second. ASP.NET Core has no receiver, so the user stays signed in | `MapThunderIDBackchannelLogout` |
| Delivery logs | ThunderID logs a successful delivery only at debug level | Check the receiver's log |

## Limits

- **The default store is in memory and per process.** With more than one instance, a logout
  received by one instance isn't seen by the others, and a restart forgets every logout. Register
  your own `ILogoutSessionStore` backed by a shared cache or database.
- **Logout takes effect on the next request.** The server can't delete a browser's cookie, so the
  cookie is refused the next time it's sent.
- **One refresh per refresh token holds within one process.** With more than one instance and
  no sticky sessions, two instances can refresh the same session at once; ThunderID then treats
  the second as a replay and ends the session.
- **Access tokens already issued stay valid** until they expire. Back-channel logout ends the
  web app's session; APIs aren't notified.
- **Signature algorithms**: logout tokens are verified with the algorithms ThunderID lists in
  `id_token_signing_alg_values_supported`. This setup was tested with RS256 only.
  Microsoft.IdentityModel 8.19 includes the ML-DSA algorithms, but ML-DSA logout tokens haven't
  been tested.
- **Not supported**: encrypted (JWE) logout tokens, so back-channel logout doesn't work for a
  client configured for ID token encryption. Also not supported: front-channel logout, and
  embedded (app-native) login.

## Versioning

From 1.0.0, ThunderID.AspNetCore follows [semantic versioning](https://semver.org):

- **Within 1.x, nothing public is removed or changed incompatibly.** Minor versions add API;
  patch versions fix bugs. The public API is compared against the previous release's tag before
  every release.
- **Error codes keep their meaning.** A code in `ThunderIDErrorCodes` never changes what it
  reports. Minor versions can add codes, so a `switch` on `Code` needs a default case.
- **Defaults change only in a major version**: the scopes requested, `RefreshBeforeExpiry`, the
  cookie settings, and the checks made at startup.
- **Supported .NET versions are dropped only in a major version.** A minor version can add one.
- **Security fixes are the exception.** If a vulnerability can only be fixed by refusing
  something that was accepted before, the fix ships in a minor or patch version, and its release
  notes say what is now refused.

Each release's notes are in [docs/release-notes](docs/release-notes).

## Repository layout

| Path | Contents |
|---|---|
| `src/ThunderID.AspNetCore` | The library |
| `samples/WebApp` | Razor Pages app: profile, claims, call API, sign-out, back-channel logout |
| `samples/Api` | Minimal API: `/public`, `/me`, `/billing` (needs `billing:read`) |
| `tests/ThunderID.AspNetCore.Tests` | xUnit tests |
| `tests/ThunderID.AspNetCore.E2E` | Playwright end-to-end tests |
| `tests/e2e/thunderid` | The end-to-end ThunderID: compose file, configuration and test resources |
| `docs/backchannel-logout.png` | The sequence diagram above (`.drawio` source alongside) |
| `docs/release-notes` | Release notes for each version |
| `SECURITY.md` | How to report a vulnerability privately |
