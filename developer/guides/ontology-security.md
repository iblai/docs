# Security

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`SECURITY.md`](https://github.com/iblai/ontology/blob/main/SECURITY.md). This page is generated — edit it in the repository, not here.

How ibl.ai/ontology is built to be run safely: who it serves, what stands between the internet and your data, and what each layer checks. Every statement here describes the code in this repository; the file that implements each one is named beside it.

- [One deployment, one customer](#one-deployment-one-customer)
- [The network around the server](#the-network-around-the-server)
- [The layers at a glance](#the-layers-at-a-glance)
- [Layer 1: the network edge](#layer-1-the-network-edge)
- [Layer 2: the console and its management calls](#layer-2-the-console-and-its-management-calls)
- [Layer 3: the MCP gateway](#layer-3-the-mcp-gateway)
- [Layer 4: what a caller can reach](#layer-4-what-a-caller-can-reach)
- [Layer 5: secrets](#layer-5-secrets)
- [Layer 6: the systems behind it](#layer-6-the-systems-behind-it)
- [Layer 7: files and documents](#layer-7-files-and-documents)
- [Layer 8: the record of what happened](#layer-8-the-record-of-what-happened)
- [Layer 9: the process, the image and the build](#layer-9-the-process-the-image-and-the-build)
- [What leaves your network](#what-leaves-your-network)
- [What stays with you](#what-stays-with-you)
- [Reporting a vulnerability](#reporting-a-vulnerability)

## One deployment, one customer

**ibl.ai/ontology is not multi-tenant. Each customer runs a deployment of their own, on a server of their own.** There is no shared instance that holds several customers' connections, credentials or files side by side.

| What                                    | How it is kept to one customer                                                                                                                                        | Where                                                          |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| The server serves one platform          | `ONTOLOGY_PLATFORM` names it. A call for any other platform is refused with 403 before ibl.ai is asked anything                                                       | `lib/host/platform.ts`, `lib/host/guard.ts`                    |
| It will not start without knowing which | With an engine configured and no `ONTOLOGY_PLATFORM`, the server refuses to start, and Docker Compose refuses to come up                                              | `lib/host/env.ts`, `instrumentation.ts`, `deploy/compose.yaml` |
| Its data is on its own disk             | Connections, credentials, servers and logs live under `$ONTOLOGY_HOME` on that server. ibl.ai/ontology keeps no database of its own elsewhere                         | `lib/host/files.ts`                                            |
| Filesystems need a dedicated server     | A folder of files can only be shared from a server that serves one platform                                                                                           | `lib/host/local.ts`                                            |
| What is shared                          | Only sign-in: the server asks the ibl.ai platform who a caller is and what they may reach. It sends the caller's own credential and holds no ibl.ai secret of its own | `lib/host/dm.ts`                                               |

```mermaid
flowchart LR
  subgraph A["Customer A's server"]
    A1["ibl.ai/ontology<br/>ONTOLOGY_PLATFORM = a"] --- A2[("A's credentials,<br/>servers, files, logs")]
  end
  subgraph B["Customer B's server"]
    B1["ibl.ai/ontology<br/>ONTOLOGY_PLATFORM = b"] --- B2[("B's credentials,<br/>servers, files, logs")]
  end
  A1 -- "who is this caller?" --> I["ibl.ai platform<br/>sign-in and roles"]
  B1 -- "who is this caller?" --> I
  A1 x--x B1
```

Nothing connects one customer's server to another's. Compromising, misconfiguring or overloading one deployment does not reach a second.

## The network around the server

**Application checks are the second line. The first is the network: deploy the server in an isolated network segment, behind a firewall that denies everything by default and admits only the parties that consume it, by address.**

Nothing should be able to open a connection to the server unless it is on the allowlist. A caller that is admitted still has to pass every layer below.

| Direction | Allow                                                                                     | Port                   | Everything else |
| --------- | ----------------------------------------------------------------------------------------- | ---------------------- | --------------- |
| Inbound   | The ibl.ai platform's agents, by their egress addresses (ask ibl.ai for the current list) | 443                    | Denied          |
| Inbound   | Your admins, from your VPN or office network                                              | 443                    | Denied          |
| Inbound   | Any other MCP client you have approved, by its address                                    | 443                    | Denied          |
| Inbound   | The people who operate the server, from your VPN or a bastion                             | 22                     | Denied          |
| Outbound  | The ibl.ai platform, for sign-in checks                                                   | 443                    | Denied          |
| Outbound  | Your own data sources and systems that tools call                                         | Each system's own port | Denied          |
| Outbound  | Your model provider, only if you set a model key                                          | 443                    | Denied          |
| Outbound  | A certificate authority, if the server obtains its own certificate                        | 443                    | Denied          |

```mermaid
flowchart LR
  subgraph out["Not on the allowlist"]
    x(["Anyone else<br/>on the internet"])
  end
  subgraph ok["On the allowlist"]
    a(["ibl.ai agents<br/>(egress addresses)"])
    b(["Your admins<br/>(VPN or office)"])
    c(["Approved MCP clients"])
  end
  fw{{"Firewall or security group<br/>deny by default"}}
  x -. "dropped" .-x fw
  a -- "443" --> fw
  b -- "443" --> fw
  c -- "443" --> fw
  subgraph seg["Isolated network segment"]
    fw --> s["Your ibl.ai/ontology server"]
    s -- "read-only login" --> d[("Your databases<br/>and systems")]
  end
```

- **Put the server in its own subnet or VPC,** with no route to parts of your network it has no reason to reach. On a cloud provider this is a security group or firewall rule set attached to that one server.
- **Allow the server's address, and only it, at your databases and systems.** Their firewalls should admit the server on the one port it uses.
- **Keep the internal ports internal.** The console, the tool runtime, the engine and its database listen on the server's own loopback address ([Layer 1](#layer-1-the-network-edge)), so a firewall rule never needs to mention them. Do not publish them.
- **Certificates on a closed server.** A server that obtains its own certificate needs port 80 reachable for the certificate authority's check. Where you would rather not open it, put the server behind your own TLS proxy with a certificate you supply ([network and deployment](/developer/guides/ontology-network#inbound-to-one-host-on-a-vpn)).
- **Review the list when a consumer changes.** Remove an address when a client is retired, and re-check ibl.ai's addresses when ibl.ai announces a change.

Every rule, port and host is listed in [network and deployment](/developer/guides/ontology-network#firewall-rules).

## The layers at a glance

A call from an agent passes every layer below, in order, before any of your data is read. Each layer refuses on its own, so a mistake in one is not enough.

```mermaid
flowchart TB
  agent(["Agent or MCP client"]) --> fw["0 · Firewall<br/>only allowlisted addresses reach the server"]
  fw --> edge
  subgraph server["Your server"]
    edge["1 · Network edge<br/>Caddy: TLS, the only open ports"]
    edge --> gw["3 · MCP gateway<br/>origin, host, TLS, credential, rate limit"]
    edge --> console["2 · Console<br/>admin sign-in for every management call"]
    gw --> scope["4 · Scope<br/>toolsets the caller's grant reaches;<br/>writes only when named"]
    scope --> secrets["5 · Secrets<br/>added on the server, masked in every answer"]
    secrets --> tools["Tool runtime<br/>loopback only"]
    tools --> sys["6 · Your systems<br/>databases, HTTP APIs"]
    scope --> files["7 · Files and documents<br/>one folder, read-only, parsed in isolation"]
    gw -.-> log["8 · Log<br/>every call and refusal"]
  end
```

## Layer 1: the network edge

One program faces the internet, and everything else listens on the server's own loopback address.

| Provision                                                                                                                      | Where                                                      |
| ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| Caddy is the only listener on public ports (80 and 443), with a certificate it obtains and renews itself; its admin API is off | `deploy/compose.yaml`                                      |
| The console, the tool runtime, the engine and its database all bind to `127.0.0.1`. No container publishes a port              | `deploy/compose.yaml`, `Dockerfile`, `lib/host/toolbox.ts` |
| The engine's own sign-in and internal routes are not routed from outside (404)                                                 | `deploy/compose.yaml`                                      |
| The engine's API answers are served with `Content-Security-Policy: sandbox` and `X-Content-Type-Options: nosniff`              | `deploy/compose.yaml`                                      |
| The engine's own pages are reached only through an SSH tunnel, never from the internet                                         | [docs/network.md](/developer/guides/ontology-network)                         |
| The container that writes the generated secrets has no network at all                                                          | `deploy/compose.yaml`                                      |

```mermaid
flowchart LR
  net(["Internet"]) -- "443 (TLS)" --> caddy["Caddy"]
  subgraph loop["127.0.0.1 only"]
    caddy --> c["Console and MCP gateway :3000"]
    c --> t["Tool runtime"]
    c --> e["Engine :3100"]
    e --> pg[("Engine database :5434")]
  end
```

More: [network and deployment](/developer/guides/ontology-network), including every outbound host.

## Layer 2: the console and its management calls

Everything that changes the deployment (adding a system, saving a credential, building or deploying a server) goes through `/api/host/*`.

| Provision                                                                                                                                          | Where               |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| Every management route but the health check and the platform's name starts with the same guard                                                     | `lib/host/guard.ts` |
| The guard needs a signed-in ibl.ai session (`Authorization: Token …`). A platform API key is refused here, whatever its scheme                     | `lib/host/guard.ts` |
| The session is checked with ibl.ai on the caller's own credential; the server holds no ibl.ai secret that could be stolen from it                  | `lib/host/dm.ts`    |
| The caller must be an admin of this platform, or hold the console grant. Anyone else gets 403                                                      | `lib/host/guard.ts` |
| If ibl.ai cannot be reached, the answer is a refusal (503), never a pass                                                                           | `lib/host/dm.ts`    |
| A console hosted elsewhere only forwards: three named headers, no private addresses, no redirects followed. The gateway does not exist there (404) | `lib/host/relay.ts` |

More: [authentication](/developer/guides/ontology-auth).

## Layer 3: the MCP gateway

Every agent call arrives at `https://<host>/<platform>/<server>/mcp`. The gateway runs these checks in this order, and stops at the first that fails.

```mermaid
flowchart TB
  r(["POST …/mcp"]) --> m{"POST or OPTIONS?"}
  m -- no --> x405["405"]
  m -- yes --> p{"This server's platform,<br/>and the server exists?"}
  p -- no --> x403a["403 / 404"]
  p -- yes --> o{"Origin on the<br/>allowed list?"}
  o -- no --> x403b["403, logged"]
  o -- yes --> h{"Host on the<br/>allowed list?"}
  h -- no --> x403c["403, logged"]
  h -- yes --> tls{"Credential sent<br/>over TLS?"}
  tls -- no --> x403d["403"]
  tls -- yes --> who{"ibl.ai confirms<br/>the caller?"}
  who -- no --> x401["401"]
  who -- yes --> rate{"Within the<br/>rate limit?"}
  rate -- no --> x429["429"]
  rate -- yes --> scope{"Tool in a toolset<br/>the caller holds?"}
  scope -- no --> x32003["refused, logged"]
  scope -- yes --> run(["Tool runs"])
```

| Provision                                                                                                                                                            | Where                                          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Only `POST` and `OPTIONS` are answered                                                                                                                               | `app/[platform]/[slug]/mcp/route.ts`           |
| Origin and Host are checked against each server's own lists **before** the credential is looked at, and a refusal is logged                                          | `lib/host/mcp.ts`                              |
| A credential sent over cleartext is refused                                                                                                                          | `app/[platform]/[slug]/mcp/route.ts`           |
| The caller is confirmed by ibl.ai: a session token or a platform API key. OIDC tokens (Microsoft Entra ID, Google, a custom issuer) are verified by the tool runtime | `lib/host/dm.ts`, [docs/auth.md](/developer/guides/ontology-auth) |
| Rate limits per caller: 120 requests a minute and 30 tool calls a minute; each call in a batch counts                                                                | `lib/host/mcp.ts`                              |

## Layer 4: what a caller can reach

Being signed in is not enough. Each caller reaches only the toolsets their grant names.

| Provision                                                                                                                                                                                                         | Where                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| One ibl.ai policy per toolset. A caller with no toolset is refused (403)                                                                                                                                          | `lib/host/grants.ts`                                     |
| A general grant reaches read-only toolsets only. A toolset that writes is reached only by a grant that names it, or by a platform admin                                                                           | `lib/host/grants.ts`                                     |
| What counts as a write is decided conservatively: SQL that is not a single `SELECT`/`WITH`, any templated SQL, and any HTTP method other than `GET`/`HEAD`; and every tool on a source that any writing tool uses | `lib/host/toolbox-config.ts`                             |
| An API key can be limited to named toolsets. The header `x-ontology-toolsets` can narrow a call further and can never widen it                                                                                    | `lib/host/mcp.ts`                                        |
| A certified term becomes a tool with a fixed definition and fixed SQL: an agent can pick it, and cannot rewrite it                                                                                                | [docs/guides/permissions.md](/developer/guides/ontology-permissions) |
| A call to a tool outside the caller's scope is refused and logged                                                                                                                                                 | `lib/host/mcp.ts`                                        |

More: [permissions](/developer/guides/ontology-permissions), including row-level restriction.

## Layer 5: secrets

Credentials for your systems stay on your server. An agent uses them without ever holding them.

```mermaid
flowchart LR
  admin(["Admin, in the console"]) -- "saves a credential" --> env[("Per-platform env file<br/>mode 0600, in a 0700 folder")]
  env --> gw["Gateway and tool runtime"]
  mem["OAuth access tokens<br/>memory only"] --> gw
  gw -- "adds the credential<br/>to the outgoing call" --> up(["Your system"])
  gw -- "answer, with every secret<br/>value masked" --> agent(["Agent"])
  browser(["Browser"]) -. "names only,<br/>never values" .- env
```

| Provision                                                                                                                                               | Where                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| Database passwords, API keys, OAuth client secrets and refresh tokens are written to one file per platform, mode `0600`, in a `0700` folder, atomically | `lib/host/files.ts`             |
| OAuth access tokens are held in memory only and renewed by the server                                                                                   | `lib/host/oauth.ts`             |
| The server adds the credential to each outgoing call. A caller cannot supply or override it, and it is not part of any tool's parameters                | `lib/host/mcp.ts`               |
| Every string in a tool listing, a tool's answer and an error has stored secret values and OAuth tokens replaced with `********`                         | `lib/host/mcp.ts`               |
| The browser is given the names of stored values, never the values                                                                                       | `app/api/host/systems/route.ts` |
| A tool definition may only refer to a secret by name (`${NAME}`); a literal secret in a definition is refused                                           | `lib/host/toolbox-config.ts`    |
| The tool runtime is started with its own small environment: it never receives the console's environment or the engine's key                             | `lib/host/toolbox.ts`           |
| Install-time secrets are 32 random bytes each, written read-only and mounted read-only                                                                  | `deploy/compose.yaml`           |
| Your model key never reaches the engine: the engine's model calls go through a loopback route on the console, which adds the key                        | `lib/host/models.ts`            |

## Layer 6: the systems behind it

**Databases.** Use a read-only database role for every SQL connection, so that no agent can change your data through it whatever it asks; this is the operator's setting to make, in the database. Writes, where you want them, go through separately defined actions with their own login, toolset and policy ([permissions](/developer/guides/ontology-permissions)).

**HTTP APIs.** The address of every system and every OAuth token URL is checked before it is saved or called.

| Provision                                                                                                                | Where                 |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------- |
| Only `http` and `https`, a restricted character set, no user or password in the address                                  | `lib/host/address.ts` |
| The name is resolved, and link-local, unspecified and multicast addresses are refused; loopback is refused in production | `lib/host/address.ts` |
| Plain `http` is accepted only for private addresses                                                                      | `lib/host/address.ts` |
| Token requests follow no redirect, and their answers are size-capped                                                     | `lib/host/oauth.ts`   |
| A credential is sent only to the origin of the system's own base address                                                 | `lib/host/apis.ts`    |
| Ready-made systems arrive with only their reads ticked; changes are left for an admin to tick                            | `lib/library/`        |
| No secret is ever a tool parameter in the ready-made library                                                             | `lib/library/`        |

## Layer 7: files and documents

A shared folder becomes four tools, all of them reads. There is no write, move, rename or delete.

| Provision                                                                                                          | What it stops                                                      |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Nothing outside one configured root folder is listed, found, searched or read; the whole disk is refused as a root | A share that reaches the rest of the server                        |
| A path cannot leave its folder: `..`, absolute paths and links that lead out are refused, on every call            | An agent, or text injected into its prompt, asking for other files |
| Links are never followed; pipes, devices and sockets are never opened                                              | A link planted in the folder                                       |
| A name that starts with a dot is never shared                                                                      | `.env`, `.ssh`, `.git` leaking                                     |
| The server's own data folder is refused                                                                            | Stored credentials read through the server's own tool              |
| A search query is plain text, never a pattern, and every walk has fixed limits on names, depth, bytes and time     | A query written to run for minutes                                 |
| In Docker the folder is mounted read-only                                                                          | Any write, even from a bug                                         |
| Errors name the path as the caller gave it, never the real path                                                    | The server's layout leaking                                        |

PDF, Word, Excel, PowerPoint and OpenDocument files are read as text. A parser that opens files other people wrote is treated as the riskiest part, so every document is assumed hostile.

```mermaid
flowchart LR
  call(["read_file / search_files"]) --> rules["Folder rules<br/>no link, no dot name,<br/>nothing outside"]
  rules --> size{"Under 32 MiB,<br/>and the bytes match<br/>the file's name?"}
  size -- no --> refuse["Refused in one line"]
  size -- yes --> worker
  subgraph worker["Separate worker · 384 MB ceiling · 10 second clock · one at a time"]
    w["Gets the bytes only:<br/>no environment, no path, no network"]
    w --> pdf["PDF: Mozilla pdf.js,<br/>script evaluation off"]
    pdf --> ocr["Pictures: Tesseract,<br/>bare pixels only, on the processor"]
    w --> zip["Office and OpenDocument:<br/>bounded unzip, one-pass XML,<br/>no entity expanded"]
  end
  worker -- "text, at most 4 MiB,<br/>control characters dropped" --> out(["Answer"])
  worker -. "too slow or too big" .-> refuse
```

Nothing a document carries is ever run: no macro, no PDF script, no formula, no embedded file. The pictures inside a PDF (scanned pages) are read on the server's own processor with the open-source Tesseract engine: no page is sent to any service, the engine is given decoded pixels and never an image file to parse, oversized pictures are not decoded, and the pictures of one PDF get a fixed amount of time. A zip's claimed sizes are never trusted, which is what stops a zip bomb. Every rule, limit and test is in [serving a folder of files over MCP](/developer/guides/ontology-filesystem-mcp).

## Layer 8: the record of what happened

| Provision                                                                                           | Where                              |
| --------------------------------------------------------------------------------------------------- | ---------------------------------- |
| Every tool call is written to the server's log: time, tool, origin, duration, status and who called | `lib/host/mcp.ts`                  |
| Refusals are logged too: a call outside the caller's scope, a refused origin, a refused host        | `lib/host/mcp.ts`                  |
| Tool arguments are not logged, and an API key appears only as a short hash                          | `lib/host/dm.ts`                   |
| A log line cannot be forged from a request: each entry is collapsed to one bounded line             | `lib/host/log.ts`                  |
| Each server keeps its revisions, and Roll Back puts the previous one back                           | `lib/host/servers.ts`              |
| The Activity tab of each server shows the calls and refusals beside the runtime's own log           | [docs/console.md](/developer/guides/ontology-console) |

ibl.ai keeps its own audit trail of sign-ins and policy changes on the platform side.

## Layer 9: the process, the image and the build

| Provision                                                                                                                                | Where                               |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| The server is built from this source, on your server or as an image you build                                                            | [docs/install.md](/developer/guides/ontology-install)  |
| Under systemd it runs as its own unprivileged user with `NoNewPrivileges`, `PrivateTmp` and `ProtectSystem=full`                         | `deploy/iblai-ontology.service`     |
| In Docker it runs as an unprivileged user (uid 1000) on a slim base image                                                                | `Dockerfile`                        |
| Secrets, the shared folder and seed files are mounted read-only                                                                          | `deploy/compose.yaml`               |
| The build keeps `.env` files, keys and the Git history out of the image                                                                  | `.dockerignore`                     |
| Dependencies install from a lockfile, exactly (`--frozen-lockfile`); install scripts are switched off for packages that do not need them | `Dockerfile`, `pnpm-workspace.yaml` |
| Known-vulnerable versions pulled in by other packages are raised to fixed ones by explicit overrides                                     | `pnpm-workspace.yaml`               |
| Release automation runs with no permissions by default, pins every action to a commit, and installs without running scripts              | `.github/workflows/release.yml`     |

## What leaves your network

| Destination                       | What is sent                                                               | When                                             |
| --------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------ |
| The ibl.ai platform               | The caller's own credential, to learn who they are and what they may reach | Every sign-in check (answers are cached briefly) |
| Your model provider               | The engine's chat and embedding calls                                      | Only when you have set a model key               |
| Your own data sources and systems | The queries and API calls your tools make                                  | When a tool runs                                 |
| A certificate authority           | The server's host name                                                     | Issuing and renewing the TLS certificate         |

Without a model key, nothing is sent to a model provider. Your database passwords, API keys and files are not sent to ibl.ai. The full list of hosts, including those used only at install, is in [network and deployment](/developer/guides/ontology-network).

## What stays with you

The deployment is yours, so these decisions are too.

- **Give each SQL connection a read-only role.** It is the strongest guarantee that an agent cannot change data, and it is set in the database.
- **Grant the narrowest toolsets.** Give an agent's key only the toolsets it needs, and name a writing toolset only where a change is intended.
- **Share the narrowest folder, and keep write access to it with its owners.** Everything readable in a shared folder is readable by any caller granted its toolset.
- **Treat text from your systems and files as untrusted input to a model.** A record or a document can hold text written to steer an agent; share sources whose authors you trust.
- **Keep the firewall's allowlist current.** It is yours to maintain: only the parties that consume the server should be able to reach it.
- **Keep the server patched and its logs rotated,** and restrict SSH to the people who run it ([operations](/developer/guides/ontology-operations)).
- **Review personal data before you certify.** The engine tags columns it believes are personal; a person decides what is exposed ([permissions](/developer/guides/ontology-permissions)).
- **Upgrade when a release is published,** so dependency fixes reach your server.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately through this repository's **Security** tab ("Report a vulnerability"), or through [ibl.ai/contact](https://ibl.ai/contact), with the version you run and the steps to reproduce it. We will confirm receipt, keep you informed, and credit you when the fix is released if you wish.
