# How to connect Microsoft Defender & Sentinel to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/microsoft-security.md`](https://github.com/iblai/ontology/blob/main/docs/systems/microsoft-security.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/microsoft-security.png" alt="Microsoft Defender & Sentinel logo" width="56" height="56">

ibl.ai/ontology serves Microsoft Defender & Sentinel as 9 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Microsoft Defender & Sentinel with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Microsoft Defender & Sentinel tile picked under Systems, beside the HTTP API form it fills: name `microsoft-security`, base URL `https://graph.microsoft.com/v1.0`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/microsoft-security.png)

![The steps behind the form's question mark for Microsoft Defender & Sentinel, opened beside the sign-in fields](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/microsoft-security-setup.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_incidents` | `GET /security/incidents` | Lists Microsoft Defender XDR incidents, newest first, including Microsoft Sentinel’s once Sentinel is onboarded to the Defender portal; filter on status, severity, classification, determination, assignedTo, createdDateTime or lastUpdateDateTime, e.g. status eq 'active'; expand=alerts brings each incident’s alerts. |
| `get_incident` | `GET /security/incidents/{incident_id}` | Returns one incident: severity, status, classification, assignee, tags and its incidentWebUrl in the Defender portal; expand=alerts brings its alerts. |
| `list_alerts` | `GET /security/alerts_v2` | Lists alerts from the Defender products, and Sentinel once onboarded to the Defender portal, newest first; filter on status, severity, classification, determination, serviceSource, assignedTo, createdDateTime or lastUpdateDateTime, e.g. severity eq 'high'. |
| `get_alert` | `GET /security/alerts_v2/{alert_id}` | Returns one alert with its evidence (devices, users, files, IPs, mailboxes), MITRE techniques and recommended actions. |
| `run_hunting_query` | `POST /security/microsoft.graph.security.runHuntingQuery` | Runs an advanced hunting query in KQL over the Defender XDR tables, and a Sentinel workspace’s tables given workspaceId; it changes nothing. Body: {"Query": "DeviceProcessEvents \| where InitiatingProcessFileName =~ 'powershell.exe' \| take 10", "Timespan": "P7D", "workspaceId"}; Timespan defaults to 30 days. |
| `list_secure_scores` | `GET /security/secureScores` | Lists the tenant’s daily Microsoft Secure Score snapshots, each with its current and maximum score and every control’s score. |
| `list_secure_score_controls` | `GET /security/secureScoreControlProfiles` | Lists the Secure Score controls: what each checks, its maximum score, the threats it mitigates and how to implement it. |
| `list_attack_simulations` | `GET /security/attackSimulation/simulations` | Lists attack simulation training campaigns (simulated phishing) with their technique, status and launch and completion dates. |
| `update_incident` | `PATCH /security/incidents/{incident_id}` | Updates an incident’s triage fields, e.g. to assign or resolve it. Body: {"status": "active" \| "resolved" \| "redirected", "assignedTo", "classification": "truePositive" \| "falsePositive" \| "informationalExpectedActivity", "determination", "customTags": [], "resolvingComment"}. |

In a deployment each tool's name starts with the system's, e.g. `microsoft_security_list_incidents`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `microsoft_security_list_incidents`

`GET /security/incidents` · reads

Lists Microsoft Defender XDR incidents, newest first, including Microsoft Sentinel’s once Sentinel is onboarded to the Defender portal; filter on status, severity, classification, determination, assignedTo, createdDateTime or lastUpdateDateTime, e.g. status eq 'active'; expand=alerts brings each incident’s alerts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | Filter items by property values |
| `$top` | query | no | Show only the first n items |
| `$skip` | query | no | Skip the first n items |
| `$count` | query | no | Include count of items |
| `$expand` | query | no | Expand related entities |

### `microsoft_security_get_incident`

`GET /security/incidents/{incident_id}` · reads

Returns one incident: severity, status, classification, assignee, tags and its incidentWebUrl in the Defender portal; expand=alerts brings its alerts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incident_id` | path | yes | The unique identifier of incident |
| `$expand` | query | no | Expand related entities |

### `microsoft_security_list_alerts`

`GET /security/alerts_v2` · reads

Lists alerts from the Defender products, and Sentinel once onboarded to the Defender portal, newest first; filter on status, severity, classification, determination, serviceSource, assignedTo, createdDateTime or lastUpdateDateTime, e.g. severity eq 'high'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | Filter items by property values |
| `$top` | query | no | Show only the first n items |
| `$skip` | query | no | Skip the first n items |
| `$count` | query | no | Include count of items |

### `microsoft_security_get_alert`

`GET /security/alerts_v2/{alert_id}` · reads

Returns one alert with its evidence (devices, users, files, IPs, mailboxes), MITRE techniques and recommended actions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `alert_id` | path | yes | The unique identifier of alert |
| `$select` | query | no | Select properties to be returned |
| `$expand` | query | no | Expand related entities |

### `microsoft_security_run_hunting_query`

`POST /security/microsoft.graph.security.runHuntingQuery` · reads (a question sent as a POST, ticked as a read)

Runs an advanced hunting query in KQL over the Defender XDR tables, and a Sentinel workspace’s tables given workspaceId; it changes nothing. Body: {"Query": "DeviceProcessEvents | where InitiatingProcessFileName =~ 'powershell.exe' | take 10", "Timespan": "P7D", "workspaceId"}; Timespan defaults to 30 days.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `microsoft_security_list_secure_scores`

`GET /security/secureScores` · reads

Lists the tenant’s daily Microsoft Secure Score snapshots, each with its current and maximum score and every control’s score.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$top` | query | no | Show only the first n items |
| `$skip` | query | no | Skip the first n items |
| `$filter` | query | no | Filter items by property values |

### `microsoft_security_list_secure_score_controls`

`GET /security/secureScoreControlProfiles` · reads

Lists the Secure Score controls: what each checks, its maximum score, the threats it mitigates and how to implement it.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$top` | query | no | Show only the first n items |
| `$filter` | query | no | Filter items by property values |

### `microsoft_security_list_attack_simulations`

`GET /security/attackSimulation/simulations` · reads

Lists attack simulation training campaigns (simulated phishing) with their technique, status and launch and completion dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | Filter items by property values |
| `$top` | query | no | Show only the first n items |
| `$orderby` | query | no | Order items by property values |
| `$count` | query | no | Include count of items |
| `$select` | query | no | Select properties to be returned |

### `microsoft_security_update_incident`

`PATCH /security/incidents/{incident_id}` · writes: left unticked when the tile fills the form

Updates an incident’s triage fields, e.g. to assign or resolve it. Body: {"status": "active" | "resolved" | "redirected", "assignedTo", "classification": "truePositive" | "falsePositive" | "informationalExpectedActivity", "determination", "customTags": [], "resolvingComment"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incident_id` | path | yes | The unique identifier of incident |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An app registration in Microsoft Entra with these application permissions, admin-consented: SecurityAlert.Read.All, SecurityIncident.Read.All, ThreatHunting.Read.All, SecurityEvents.Read.All, AttackSimulation.Read.All, and SecurityIncident.ReadWrite.All for the write; the token address holds your directory ID.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://login.microsoftonline.com/your-directory-id/oauth2/v2.0/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `MICROSOFT_SECURITY_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `https://graph.microsoft.com/.default`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `microsoft_security_list_incidents` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/microsoft-security/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"microsoft_security_list_incidents","arguments":{}}}'
```

The server makes `GET /security/incidents` on Microsoft Defender & Sentinel with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Microsoft Defender & Sentinel's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Microsoft Defender & Sentinel's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An app registration in Microsoft Entra** (https://entra.microsoft.com, App registrations, New registration) with a client secret, and these **application** permissions on Microsoft Graph, granted admin consent:
  - `SecurityAlert.Read.All` (alerts)
  - `SecurityIncident.Read.All` (incidents)
  - `ThreatHunting.Read.All` (advanced hunting)
  - `SecurityEvents.Read.All` (Secure Score)
  - `AttackSimulation.Read.All` (attack simulation training)
  - `SecurityIncident.ReadWrite.All` only if the agent may update incidents; leave it out for a read-only connection, and `update_incident` will then be refused by Graph.
- **The directory (tenant) ID**, which goes in the token address.
- **Sentinel data needs onboarding.** Graph returns Microsoft Sentinel alerts and incidents only once the Sentinel workspace is connected to the Microsoft Defender portal. Source: https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview

## How sign-in works

- `client_credentials` grant at `https://login.microsoftonline.com/<directory-id>/oauth2/v2.0/token`, client ID and secret in the body, scope `https://graph.microsoft.com/.default`, the same as the other Microsoft Graph definitions here. The token goes in `Authorization: Bearer`.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Microsoft Defender & Sentinel** tile.
2. Enter the address (`https://graph.microsoft.com/v1.0` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "microsoft-security",
    "tokenUrl": "https://login.microsoftonline.com/your-directory-id/oauth2/v2.0/token",
    "clientId": "…",
    "clientSecret": "${MICROSOFT_SECURITY_SECRET}"
  }
]
```

```bash
ONTOLOGY_URL=https://ontology.school.edu ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<admin token> \
  node scripts/seed.mjs systems.json
```

It then shows under **Systems** beside every other system. More in [seeding systems](/developer/guides/ontology-systems#seeding-systems-into-a-deployment).

## Connect an agent on os.ibl.ai

Open the deployed server in the console and press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent a question only this system can answer. The call shows under the server's **Activity** tab. Steps, and the same from the agent's own settings: [connecting agents](/developer/guides/ontology-connect-agents).

![A deployed server's page, the demo's `institution` server: its endpoint, its tool count and the Connect tab's snippets](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/_deployed-server.png)

![A tool run in the demo server's Playground, with the same sign-in a client would use](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/_playground.png)

## Connect Microsoft Defender & Sentinel to Claude, ChatGPT, Gemini, Copilot and Grok

Once Microsoft Defender & Sentinel's tools are in a deployed server (here named `microsoft-security`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/microsoft-security/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `microsoft_security_list_incidents` and so on, only those in the toolsets the key reaches.

The examples use the host `ontology.school.edu`; put your own host, platform and key in their place, and keep the key in an environment variable where the client allows it. Each statement about an assistant is from its vendor's public documentation, linked beside it; the local run of this repository was proven with a real client in [connecting opencode](/developer/guides/ontology-connect-opencode).

| Assistant | Product | Sends the key | Reaches a localhost server | Fits |
| --- | --- | --- | --- | --- |
| Claude | Claude Code | yes, any header | yes | yes |
| Claude | claude.ai, Claude Desktop and mobile (custom connector) | yes, as an API key | no: Anthropic's cloud connects | yes, on a public HTTPS address on port 443 |
| Claude | Claude Desktop (local config, through `mcp-remote`) | yes | yes | yes |
| Claude | Claude API (MCP connector) | a token only, no custom header | no | yes, with the key as the token |
| ChatGPT | ChatGPT (custom MCP server) | no: OAuth or no sign-in only | no | no |
| ChatGPT | OpenAI Responses API (`mcp` tool) | yes, in `headers` | no: OpenAI connects | yes, on a public HTTPS address |
| ChatGPT | Codex CLI | yes, in `http_headers` | yes | yes |
| Gemini | Gemini CLI | yes, in `headers` | yes | yes |
| Gemini | Gemini API (`mcp_server` tool) | yes, in `headers` | no: Google connects | yes, on a public HTTPS address |
| Gemini | Gemini app (custom app) | not documented: dynamic registration or credentials | no | not confirmed |
| Gemini | Gemini Enterprise (custom MCP data store) | no: OAuth 2.0 or no sign-in only | no | no |
| Copilot | GitHub Copilot in VS Code, Copilot CLI | yes, in `headers` | yes | yes |
| Copilot | GitHub Copilot coding agent | yes, from a `COPILOT_MCP_` secret | no: GitHub connects | yes, on a public HTTPS address |
| Copilot | Microsoft Copilot Studio, and Microsoft 365 Copilot through it | yes, as an API key in a header you name | no: Microsoft connects | yes, on a public HTTPS address |
| Copilot | Microsoft 365 Copilot (declarative-agent MCP plugin) | no: OAuth, Entra SSO or none | no | no |
| Grok | xAI API (remote MCP tool) | yes, in `headers` | no: xAI connects | yes, on a public HTTPS address |
| Grok | Grok Build CLI | yes, `--header` | yes | yes |
| Grok | grok.com (custom connector) | not documented | no | not confirmed |

### How to connect Microsoft Defender & Sentinel to Claude

#### Claude Code

```bash
claude mcp add --transport http microsoft-security https://ontology.school.edu/<platform>/microsoft-security/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"microsoft-security": {"type": "http", "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Microsoft Defender & Sentinel` and the URL `https://ontology.school.edu/<platform>/microsoft-security/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "microsoft-security": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/microsoft-security/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Source: https://github.com/geelen/mcp-remote

#### Claude API (the Messages API's MCP connector)

The connector takes one `authorization_token` and no custom headers, and the server must be public. Anthropic documents the token as an OAuth token and does not say how it is put on the wire; this server accepts the key as a bearer token, so pass the key alone. Send one beta header, `anthropic-beta: mcp-client-2026-11-21`:

```json
{
  "model": "<model>",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Which tools do you have from Microsoft Defender & Sentinel?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "name": "microsoft-security",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "microsoft-security"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Microsoft Defender & Sentinel to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Microsoft Defender & Sentinel today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Microsoft Defender & Sentinel?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "microsoft_security",
      "server_url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      },
      "require_approval": "always"
    }
  ]
}
```

`require_approval` is `always` by default; `never`, or a list of tool names, relaxes it, and `allowed_tools` keeps the model to some tools. Sources: https://developers.openai.com/api/docs/guides/tools-connectors-mcp and https://developers.openai.com/api/reference/resources/responses/methods/create

#### Codex CLI

`~/.codex/config.toml`, or `.codex/config.toml` in a trusted project. `env_http_headers` names the environment variable that holds a header's whole value, so set `ONTOLOGY_AUTH` to `Api-Token <key>`. It runs on your machine, so a localhost server works:

```toml
[mcp_servers.microsoft_security]
url = "https://ontology.school.edu/<platform>/microsoft-security/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Microsoft Defender & Sentinel to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "microsoft-security": {
      "httpUrl": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" microsoft-security https://ontology.school.edu/<platform>/microsoft-security/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Microsoft Defender & Sentinel?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "microsoft_security",
      "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Microsoft Defender & Sentinel that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Microsoft Defender & Sentinel to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "microsoft-security": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "headers": {
        "Authorization": "Api-Token ${ONTOLOGY_TOKEN}"
      },
      "tools": [
        "*"
      ]
    }
  }
}
```

From the Copilot CLI:

```bash
copilot mcp add --transport http microsoft-security https://ontology.school.edu/<platform>/microsoft-security/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN"
```

VS Code's older `.vscode/mcp.json` (`servers`, with `inputs` that ask for the key once) still works and is now marked deprecated:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "ontology-token",
      "description": "ibl.ai platform token",
      "password": true
    }
  ],
  "servers": {
    "microsoft-security": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "headers": {
        "Authorization": "Api-Token ${input:ontology-token}"
      }
    }
  }
}
```

Sources: https://code.visualstudio.com/docs/agents/reference/mcp-configuration and https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers

#### GitHub Copilot coding agent

In the repository: **Settings > Copilot > MCP servers**, the **MCP configuration** JSON. Add an Agents secret named `COPILOT_MCP_ONTOLOGY_AUTH` holding `Api-Token <key>`. The coding agent does not support OAuth servers, so a header is the fit; it runs tools without asking, so issue the key for read toolsets only. GitHub makes the call, so the server must be public:

```json
{
  "mcpServers": {
    "microsoft-security": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "headers": {
        "Authorization": "$COPILOT_MCP_ONTOLOGY_AUTH"
      },
      "tools": [
        "*"
      ]
    }
  }
}
```

Source: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/extend-coding-agent-with-mcp

#### Microsoft Copilot Studio and Microsoft 365 Copilot

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Microsoft Defender & Sentinel`, a description and the URL `https://ontology.school.edu/<platform>/microsoft-security/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Microsoft Defender & Sentinel to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Microsoft Defender & Sentinel?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "server_label": "microsoft_security",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

With the `xai-sdk` Python package the same tool is:

```python
import os
from xai_sdk.tools import mcp

tool = mcp(
    server_url="https://ontology.school.edu/<platform>/microsoft-security/mcp",
    server_label="microsoft_security",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http microsoft-security https://ontology.school.edu/<platform>/microsoft-security/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.microsoft_security]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Microsoft Defender & Sentinel that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Microsoft Defender & Sentinel to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "microsoft-security": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Api-Token {env:ONTOLOGY_TOKEN}"
        }
      }
    }
  }
}
```

Source: https://opencode.ai/docs/mcp-servers/

#### Cursor

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (this project):

```json
{
  "mcpServers": {
    "microsoft-security": {
      "url": "https://ontology.school.edu/<platform>/microsoft-security/mcp",
      "headers": {
        "Authorization": "Api-Token ${env:ONTOLOGY_TOKEN}"
      }
    }
  }
}
```

Source: https://cursor.com/docs/mcp

More, with ibl.ai agents and your own code: [connecting agents and clients](/developer/guides/ontology-connect-agents).
A worked run with a real client, with screenshots: [connecting opencode](/developer/guides/ontology-connect-opencode).

## Quirks

- **Paging.** Lists take `$top` and `$skip` and return `@odata.nextLink` when there are more; attack simulations page with a skip token instead.
- **Filters.** `$filter` takes OData, e.g. `status eq 'active'` on incidents or `severity eq 'high'` on alerts. `$expand=alerts` on incidents brings each incident's alerts.
- **Advanced hunting** is a POST that only reads, listed in `ask`. The body is `Query` (KQL), optional `Timespan` (ISO 8601, 30 days by default; the shorter of it and the query's own time filter applies) and optional `workspaceId` (a Log Analytics workspace; without it the caller's primary workspace). The spec names the action `/security/microsoft.graph.security.runHuntingQuery`; Microsoft's page shows the short form `/security/runHuntingQuery`. Graph accepts the qualified name for any action, so the spec's path is used.
- **Incident updates** take `status` (active, resolved, redirected), `assignedTo`, `classification`, `determination`, `customTags`, `resolvingComment`, `severity`, `displayName`, `description` and `summary`.

## What was verified and how

- **All 9 operations, paths and query parameters** come from Microsoft's Graph OpenAPI document for the security area, https://raw.githubusercontent.com/microsoftgraph/msgraph-sdk-powershell/main/openApiDocs/v1.0/Security.yml, filtered with the builder. `node scripts/library.mjs microsoft-security --check` passes with 9 endpoints.
- **Each permission** was read from the operation's page on Microsoft Learn, for example https://learn.microsoft.com/en-us/graph/api/security-list-incidents, https://learn.microsoft.com/en-us/graph/api/security-list-alerts_v2, https://learn.microsoft.com/en-us/graph/api/security-security-runhuntingquery, https://learn.microsoft.com/en-us/graph/api/security-list-securescores, https://learn.microsoft.com/en-us/graph/api/attacksimulationroot-list-simulations and https://learn.microsoft.com/en-us/graph/api/security-incident-update.
- **One write:** `update_incident` (PATCH). It changes triage fields only; no tool isolates a device, deletes anything or changes a policy.
- `lib/library/setup.ts` has a `microsoft-security` entry listing the five read permissions and the one write permission, each named in the hint.
- **No live read was made.** No Microsoft tenant or token was used.

## Not verified

- That `$expand=alerts` works on a single incident: the spec lists it, but Microsoft's page for getting one incident documents no query parameters.
- That the qualified action path answers the same as `/security/runHuntingQuery`.
- Graph throttling limits for the security endpoints were not read.

## Free test access

- The Microsoft 365 Developer Program (https://developer.microsoft.com/en-us/microsoft-365/dev-program) has offered a sandbox tenant to qualifying members; whether it includes Defender data was not checked. Microsoft Sentinel and Defender trials are otherwise per-tenant. The sign-up flow itself was not opened.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/microsoftgraph/msgraph-sdk-powershell/main/openApiDocs/v1.0/Security.yml (version v1.0)
