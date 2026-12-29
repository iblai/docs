# Authentication: the ibl.ai session, exactly as iblai/os does it

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/auth.md`](https://github.com/iblai/ontology/blob/main/docs/auth.md). This page is generated — edit it in the repository, not here.

The console issues no tokens and keeps no sessions. It reuses the ibl.ai sign-in that os.ibl.ai
uses, with the same storage keys and the same header schemes, so a person signed in to the OS is
signed in here. This is the model, taken from `github.com/iblai/os` (`providers/index.tsx`,
`features/utils.ts`, `lib/auth-storage.ts`, `app/sso-login/page.tsx`). An ended session is the one
difference: the OS renews it, the console signs out (section 4).

## 1. Sign-in

1. An unauthenticated visit redirects to the auth app:
   `https://<auth host>/login?app=custom&redirect-to=<this origin>`. The console pins no platform,
   so the auth app signs the person in to their own. The auth app is `login.<domain>` (hosted) or
   whatever `NEXT_PUBLIC_AUTH_URL` points at.
2. The auth app authenticates the person with the institution's SSO (Entra, Google, Shibboleth,
   whatever the platform configured on ibl.ai) and, through ibl.ai's consolidated-token proxy, mints
   the **app token pair** for that platform.
3. It returns to this origin at `/sso-login` (the OS route; the Vibe starter calls it
   `/sso-login-complete`) carrying the session. The page is the SDK's `SsoLogin` component; it writes
   the session to storage and continues to the saved `redirect-to` path.

## 2. What is stored, and where

The SDK's per-tab auth storage, mirrored by the app (`lib/auth-storage.ts`):

| Key                                                      | Content                                                                                                                          | Lifetime                               |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| `axd_token`, `axd_token_expires`                         | token for the analytics/AXD service                                                                                              | short-lived; expiry stored as ISO date |
| `dm_token`, `dm_token_expires`                           | token for the data-manager service (`…/dm/api/…`, which is where MCP servers, RBAC, api-tokens, org metadata and analytics live) | short-lived                            |
| `edx_jwt_token`                                          | LMS JWT; **not used by this console**: its LMS calls go through the DM (section 3)                                               | —                                      |
| `userData`, `user_metadata`                              | the signed-in user and their metadata                                                                                            | session                                |
| `current_tenant`, `tenant`, `tenants`, `visiting_tenant` | the active platform (`current_tenant`, an object; `tenant`, its key), memberships                                                | session                                |

Default is plain `localStorage`. With `NEXT_PUBLIC_IBL_PER_TAB_AUTH=true` the SDK keeps
`sessionStorage` as the per-tab source of truth and `localStorage` as the most-recent-login seed, so
two tabs can sit in two platforms. We keep the default.

Tokens never leave the browser except to ibl.ai and to the console's route handlers over TLS, which
run on the platform's own server. On a console hosted elsewhere (the pages-only build) those
handlers forward the `dm_token` to the platform's own server, so it reaches two places besides
ibl.ai: that console, in passing, and the server. Neither stores it.

## 3. Which header goes to which service

From `features/utils.ts` in the OS:

| Service                                           | Header                             |
| ------------------------------------------------- | ---------------------------------- |
| DM (`config.dmUrl()`, `…/dm/api/…`)               | `Authorization: Token <dm_token>`  |
| AXD (`config.axdUrl()`)                           | `Authorization: Token <axd_token>` |
| LMS, through the DM's edX proxy (`…/dm/v1/lms/…`) | `Authorization: Token <dm_token>`  |
| anything else                                     | `Authorization: Token <dm_token>`  |

Two things follow for this console:

- Every ibl.ai call the console makes (MCP servers, API keys, RBAC, agents) is a DM call, so the
  browser sends `Token <dm_token>` to `https://ext.ibl.ai/dm/api/…`. What the SDK sends to
  the LMS, such as saving its Profile dialog, takes the DM's edX proxy, which needs DM 4.444.0 or
  later.
- The scheme is `Token`, not `Bearer`. The DM API answers `Bearer` with `401`. Platform API keys
  (the long-lived ones created under **API** or by the console) use a third scheme, `Api-Token`, and
  are what agents and CLIs present to the gateway. The DM endpoints that manage API keys accept
  only a session `Token`, never an `Api-Token`.

## 4. Expiry, 401

An ended session is signed out, as in the CRM, and never renewed. The browser goes to the auth app's
`/login?app=custom&redirect-to=<origin>&tenant=<key>&logout=1`, which ends the person's ibl.ai session
and always shows its form. Signing in brings them back to the same page. The other ibl.ai apps in that
browser ask for a sign-in too, and what was typed on the page and not saved is lost.

The console signs out when:

- **A page opens and a stored `*_token_expires` has passed.**
- **ibl.ai answers one of the SDK's calls `401`.**
- **A call is refused and the session is what ended.** A `403` from ibl.ai, or a `401` or `403` from the
  host, can be about a permission instead, so the console asks ibl.ai for one read that answers an
  ended session `401`. On any other answer the refusal is shown as it came. ibl.ai still answers an
  ended session `403` on some calls, such as credentials and search, and before DM 6.24.1 on most.

A sign-out takes only the tokens out of storage, because a console hosted elsewhere keeps each
platform's server address there. While another tab switches platform, which clears the session, the
console waits and then opens again with the new one: a sign-out would end it.

The OS inside an iframe asks its host for a fresh session instead. The console is not embedded.

Logout: clear storage, redirect to `<auth>/logout?redirect-to=<origin>&tenant=<key>`.

## 5. Platform

`current_tenant` selects the platform; the console keeps no platform of its own. Every DM call
carries `platform_key=<platform key>` (query or body). The platform menu in our header lists the
platforms the person belongs to and is the SDK's switch; switching mints tokens for the new
platform through the auth app's `/login/complete`. Every call to the host carries the same
platform as `x-ontology-platform: <platform key>`, and every check below is made against the
platform the call names. One ontology per platform follows from this: the host keeps each
platform's files apart and gives each platform its own engine ([network.md](/developer/guides/ontology-network)). On a
console hosted elsewhere (the pages-only build) each platform has its own server: the browser keeps
its address per platform and names it in `x-ontology-server` beside the platform.

A server that names its platform (`ONTOLOGY_PLATFORM`) takes the session there. After the sign-in and
before anything else, `providers/platform-gate.tsx` asks `GET /api/host/platform` for the platform and
ibl.ai for the person's platforms:

- **They belong to it and are signed in to another**: the session is switched to it through
  `/login/complete`, with no form shown.
- **They do not belong to it**: they are signed out, as with Logout, and ibl.ai's form opens for the
  served platform. This ends their ibl.ai session, so the other ibl.ai apps in that browser ask for
  a sign-in too. The SDK would try to join them to the platform instead, so the gate comes first.
- **A second switch is needed within a minute**: the console stops and says so instead of looping.

The platform menu then lists that platform only. A server that names none, the pages-only build and
demo mode follow the sign-in as before.

## 6. How this host checks a caller

The host holds no ibl.ai secret. On every call it asks ibl.ai, with the caller's own credential:

1. **Who it belongs to**, and whether they administer the platform. An ended credential is refused
   here. An API key limited to its own policies belongs to no one.
2. **For an administrator, whether ibl.ai confirms it.**
   `GET /api/core/rbac/student-mentor-creation/status/?platform_key=<platform>` answers only that
   platform's administrators, with a credential of that platform. They need no grant. It also passes
   an owner's API key once the owner is no administrator, so step 1 always comes first.
3. **For anyone else, what the credential is granted** under `/custom/ontology/` there:
   `GET /v1/rbac/permissions/` with `iblai-org: <platform>`. It also decides for an administrator
   whom step 2 does not confirm. ibl.ai refuses a credential of another platform.

The platform is `x-ontology-platform` for the route handlers and the first part of the address for
the gateway (the part after `/iblai` on the server's second address). The answers are kept in
memory, keyed by a hash of the credential and the platform, and never written to disk: step 1 for
300 seconds, steps 2 and 3 for 60. Revoking a key or removing a policy on ibl.ai takes effect within
a minute; removing an administrator within five.

A server with an engine of its own (`AO_URL`) serves one platform, the one its `ONTOLOGY_PLATFORM`
setting names, and checks that before it asks ibl.ai anything: a host call or a gateway call for
another platform answers `403` “This server serves another platform.” A server installed as
[install.md](/developer/guides/ontology-install) says always has an engine of its own, and its operator names the platform
in its `.env`. With `AO_URL` and no `ONTOLOGY_PLATFORM` the server refuses to
start, and every host call and gateway call answers `503` naming the setting. A server with
neither serves any platform, each through the `engine.json` its operator writes in the platform's
folder; a platform with none answers `503` “No engine is connected” ([network.md](/developer/guides/ontology-network)).

| Presented                            | Accepted by                               | Checked as                                                                                               |
| ------------------------------------ | ----------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `Authorization: Token <dm_token>`    | the console's route handlers, the gateway | a session                                                                                                |
| `Authorization: Api-Token <key>`     | the gateway                               | a platform API key                                                                                       |
| `Authorization: Bearer <credential>` | the gateway                               | tried as a session, then as an API key                                                                   |
| an OIDC ID token (Entra, Google, …)  | the gateway, beside one of the above      | not checked by the gateway; passed to the runtime, which verifies issuer, audience, signature and expiry |

- **Route handlers** (`/api/host/*`) take a session `Token` only, with `x-ontology-platform`, and
  only from an admin of that platform or a holder of the console grant there
  (`/custom/ontology/console/`). A session of another platform is refused. `GET /api/host/health`
  takes no sign-in and answers `{ "ok": true }`. `GET /api/host/platform` takes none either and
  answers `{ "platform": "<platform key>" }`, or `null` on a server that serves any.
- **The gateway** (`/<platform>/<slug>/mcp`, and under `/iblai` on the server's second address)
  answers `401` without a usable credential and `403` when the credential reaches no toolset. What
  a grant reaches is in [guides/permissions.md](/developer/guides/ontology-permissions).
- When ibl.ai does not answer (a 5xx or a 429), or a firewall in front of it blocks the call, the host
  answers `503`, says which, and keeps nothing. A firewall's `403` is told from ibl.ai's own, which
  says why in `detail` or is `{}`. Any other refusal from ibl.ai is passed on in ibl.ai's own words.
- When a firewall blocks step 3 alone, an administrator still gets in through step 2, and so does an
  API key an administrator made with Owner permissions, the kind the console makes. An API key
  limited to toolsets, or a member with a grant, does not until ibl.ai lets the call through.

## 7. As implemented in this console

Sign-in is wired with the iblai/base starter's provider chain (`/iblai-vibe-auth`), on the
platform of the sign-in:

| File                                                         | Role                                                                                                                                                                                                                                      |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `providers/iblai-providers.tsx`                              | `initializeDataLayer` → Redux store → `AuthProvider` → `PlatformGate` → `TenantProvider`. Redirects to the auth app when there is no valid session, and signs out an ended one (section 4); persists re-minted tokens on platform switch. |
| `providers/platform-gate.tsx`                                | Switches the session to the server's `ONTOLOGY_PLATFORM`, or signs out a person who does not belong to it (section 5).                                                                                                                    |
| `app/(auth)/sso-login-complete/page.tsx`                     | The SDK `SsoLogin` callback. Lives outside the providers so it can store the tokens before `AuthProvider` checks them. Lands only on a path of this origin.                                                                               |
| `lib/iblai/config.ts`                                        | Service URLs. Defaults to the hosted platform; `NEXT_PUBLIC_API_BASE_URL` / `NEXT_PUBLIC_AUTH_URL` point it elsewhere (e.g. `https://ext.ibl.ai`).                                                                                        |
| `lib/iblai/auth-utils.ts`, `tenant.ts`, `storage-service.ts` | Redirect to the auth app, the sign-out of an ended session, logout, the platform of the sign-in (`current_tenant` / `tenant`), the storage adapter the SDK expects.                                                                       |
| `lib/iblai/session-check.ts`                                 | After a refusal, asks ibl.ai whether the session has ended (section 4). From iblai/base.                                                                                                                                                  |
| `lib/iblai/session.tsx`                                      | Reads the stored session (user, email, tenants, `is_admin`) for the shell. Holds the User/Admin switch state. Stores nothing.                                                                                                             |
| `store/iblai-store.ts`                                       | The SDK's RTK Query slices.                                                                                                                                                                                                               |

Configuration (`.env.local`, not committed; template in `.env.example`):

```bash
# NEXT_PUBLIC_API_BASE_URL=https://ext.ibl.ai  # closed deployment
```

No setting names the platform of the sign-in: it is the one the person signs in to. A server with an
engine of its own still serves only the platform its `ONTOLOGY_PLATFORM` names (section 6).

Verified on 2026-11-16, while the platform was still set in the environment: an unauthenticated
visit to `http://localhost:3000` redirected to
`https://login.iblai.app/login?app=custom&redirect-to=http://localhost:3000&tenant=<platform key>`.
Sign-in without a platform has not been run yet. After sign-in the auth app returns to
`/sso-login-complete`. **Every origin the console's pages are served from (`http://localhost:3000`,
`https://<host>` on the platform's own server, a console hosted elsewhere) must be on the platform's
allowed redirect origins on ibl.ai**, or the auth app will not return to it. The platform's own
server serves the pages, so its `https://<host>` is one of them.

Access rules in the shell:

- Signed in but not an admin of the platform → an "Administrators only" page. The console
  manages data sources and servers; members have nothing to do here.
- Admins get the OS User/Admin switch. In User mode the admin items in the sidebar footer
  (Invites, Management, API, Secrets, Advanced) and the Billing icon are hidden, as in the OS.

Demo mode: `NEXT_PUBLIC_DEMO=1` skips sign-in and serves a fixed "Demo Admin" session so the UI can
be reviewed and screenshotted without an account. SDK panels (Management, API, Secrets, Advanced,
Billing, Invites, Notifications) then show a sign-in notice instead of calling ibl.ai.
