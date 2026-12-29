# How to connect Microsoft Sentinel to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/microsoft-sentinel.md`](https://github.com/iblai/ontology/blob/main/docs/systems/microsoft-sentinel.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/microsoft-sentinel.png" alt="Microsoft Sentinel logo" width="56" height="56">

ibl.ai/ontology serves Microsoft Sentinel as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Microsoft Sentinel with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Microsoft Sentinel tile picked under Systems, beside the HTTP API form it fills: name `microsoft-sentinel`, a base URL of the shape `https://management.azure.com/subscriptions/your-subscription-id/resourceGroups/your-resource-group/providers/Microsoft.OperationalInsights/workspaces/your-workspace-name/providers/Microsoft.SecurityInsights`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/microsoft-sentinel.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_incidents` | `GET /incidents?api-version=2025-09-01` | Lists the workspace's Microsoft Sentinel incidents with title, severity, status, owner, classification, labels and alert and comment counts; filter and sort with OData on properties, e.g. properties/severity eq 'High'. |
| `get_incident` | `GET /incidents/{incidentId}?api-version=2025-09-01` | Returns one incident: title, description, severity, status, owner, classification, labels, tactics, related analytic rules and its link in the portal. |
| `list_incident_alerts` | `POST /incidents/{incidentId}/alerts?api-version=2025-09-01` | Returns the security alerts grouped into an incident, each with its product, severity, tactics and time; it changes nothing. Body: {} (none needed). |
| `list_incident_entities` | `POST /incidents/{incidentId}/entities?api-version=2025-09-01` | Returns the entities of an incident (accounts, hosts, IPs, files, URLs and others) with their properties; it changes nothing. Body: {} (none needed). |
| `list_incident_comments` | `GET /incidents/{incidentId}/comments?api-version=2025-09-01` | Lists the comments on an incident, with author, message and time. |
| `list_incident_tasks` | `GET /incidents/{incidentId}/tasks?api-version=2025-09-01` | Lists the tasks on an incident (title, description, status New or Completed, who created and last changed each). |
| `list_alert_rules` | `GET /alertRules?api-version=2025-09-01` | Lists the workspace's analytics (alert) rules: kind (Scheduled, NRT, Fusion, MicrosoftSecurityIncidentCreation and others), name, enabled state, severity, KQL query and schedule. |
| `get_alert_rule` | `GET /alertRules/{ruleId}?api-version=2025-09-01` | Returns one analytics rule with its query, schedule, thresholds, entity mappings and incident settings. |
| `list_automation_rules` | `GET /automationRules?api-version=2025-09-01` | Lists the automation rules: their trigger, conditions, order, actions (change status, assign owner, add tags, run playbook) and expiry. |
| `list_watchlists` | `GET /watchlists?api-version=2025-09-01` | Lists the workspace's watchlists (without their items): alias, display name, provider, search key and item count. |
| `list_watchlist_items` | `GET /watchlists/{watchlistAlias}/watchlistItems?api-version=2025-09-01` | Lists the rows of a watchlist, each as its key-value pairs. |
| `query_threat_indicators` | `POST /threatIntelligence/main/queryIndicators?api-version=2025-09-01` | Searches the workspace's threat intelligence indicators by keywords, confidence, validity, source, pattern or threat type; it changes nothing. Body: {"keywords": ["evil.example.com"], "minConfidence": 50, "sources": ["Microsoft Threat Intelligence"], "pageSize": 100, "sortBy": [{"itemKey": "lastUpdatedTimeUtc", "sortOrder": "descending"}], "skipToken"}. |
| `list_data_connectors` | `GET /dataConnectors?api-version=2025-09-01` | Lists the workspace's data connectors, each with its kind (e.g. AzureActiveDirectory, Office365, MicrosoftDefenderAdvancedThreatProtection) and the data types it ingests. |
| `list_bookmarks` | `GET /bookmarks?api-version=2025-09-01` | Lists hunting bookmarks: name, the saved query and its result, notes, labels, created by and the incident a bookmark is linked to. |
| `add_incident_comment` | `PUT /incidents/{incidentId}/comments/{incidentCommentId}?api-version=2025-09-01` | Adds a comment to an incident, under a new GUID the caller makes up for incidentCommentId (the same GUID again would edit that comment). Body: {"properties": {"message": "Checked the host; no further activity."}}. |

In a deployment each tool's name starts with the system's, e.g. `microsoft_sentinel_list_incidents`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `microsoft_sentinel_list_incidents`

`GET /incidents?api-version=2025-09-01` · reads

Lists the workspace's Microsoft Sentinel incidents with title, severity, status, owner, classification, labels and alert and comment counts; filter and sort with OData on properties, e.g. properties/severity eq 'High'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. properties/status eq 'New' and properties/severity eq 'High'. |
| `$orderby` | query | no | e.g. properties/createdTimeUtc desc. |
| `$top` | query | no | The most incidents to return. |
| `$skipToken` | query | no | The skipToken from the previous page's nextLink. |

### `microsoft_sentinel_get_incident`

`GET /incidents/{incidentId}?api-version=2025-09-01` · reads

Returns one incident: title, description, severity, status, owner, classification, labels, tactics, related analytic rules and its link in the portal.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incidentId` | path | yes | The incident's ID, the GUID in the name field list_incidents returns (not its incidentNumber). |

### `microsoft_sentinel_list_incident_alerts`

`POST /incidents/{incidentId}/alerts?api-version=2025-09-01` · reads (a question sent as a POST, ticked as a read)

Returns the security alerts grouped into an incident, each with its product, severity, tactics and time; it changes nothing. Body: {} (none needed).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incidentId` | path | yes | The incident's ID, the GUID in the name field list_incidents returns (not its incidentNumber). |
| `body` | body | yes | The JSON body to send, as one object. |

### `microsoft_sentinel_list_incident_entities`

`POST /incidents/{incidentId}/entities?api-version=2025-09-01` · reads (a question sent as a POST, ticked as a read)

Returns the entities of an incident (accounts, hosts, IPs, files, URLs and others) with their properties; it changes nothing. Body: {} (none needed).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incidentId` | path | yes | The incident's ID, the GUID in the name field list_incidents returns (not its incidentNumber). |
| `body` | body | yes | The JSON body to send, as one object. |

### `microsoft_sentinel_list_incident_comments`

`GET /incidents/{incidentId}/comments?api-version=2025-09-01` · reads

Lists the comments on an incident, with author, message and time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incidentId` | path | yes | The incident's ID, the GUID in the name field list_incidents returns (not its incidentNumber). |
| `$filter` | query | no | — |
| `$orderby` | query | no | e.g. properties/createdTimeUtc desc. |
| `$top` | query | no | The most comments to return. |
| `$skipToken` | query | no | The skipToken from the previous page's nextLink. |

### `microsoft_sentinel_list_incident_tasks`

`GET /incidents/{incidentId}/tasks?api-version=2025-09-01` · reads

Lists the tasks on an incident (title, description, status New or Completed, who created and last changed each).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incidentId` | path | yes | The incident's ID, the GUID in the name field list_incidents returns (not its incidentNumber). |

### `microsoft_sentinel_list_alert_rules`

`GET /alertRules?api-version=2025-09-01` · reads

Lists the workspace's analytics (alert) rules: kind (Scheduled, NRT, Fusion, MicrosoftSecurityIncidentCreation and others), name, enabled state, severity, KQL query and schedule.

It takes no parameters.

### `microsoft_sentinel_get_alert_rule`

`GET /alertRules/{ruleId}?api-version=2025-09-01` · reads

Returns one analytics rule with its query, schedule, thresholds, entity mappings and incident settings.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ruleId` | path | yes | The rule's ID, the name field list_alert_rules returns. |

### `microsoft_sentinel_list_automation_rules`

`GET /automationRules?api-version=2025-09-01` · reads

Lists the automation rules: their trigger, conditions, order, actions (change status, assign owner, add tags, run playbook) and expiry.

It takes no parameters.

### `microsoft_sentinel_list_watchlists`

`GET /watchlists?api-version=2025-09-01` · reads

Lists the workspace's watchlists (without their items): alias, display name, provider, search key and item count.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$skipToken` | query | no | The skipToken from the previous page's nextLink. |

### `microsoft_sentinel_list_watchlist_items`

`GET /watchlists/{watchlistAlias}/watchlistItems?api-version=2025-09-01` · reads

Lists the rows of a watchlist, each as its key-value pairs.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `watchlistAlias` | path | yes | The watchlist's alias, as list_watchlists returns it. |
| `$skipToken` | query | no | The skipToken from the previous page's nextLink. |

### `microsoft_sentinel_query_threat_indicators`

`POST /threatIntelligence/main/queryIndicators?api-version=2025-09-01` · reads (a question sent as a POST, ticked as a read)

Searches the workspace's threat intelligence indicators by keywords, confidence, validity, source, pattern or threat type; it changes nothing. Body: {"keywords": ["evil.example.com"], "minConfidence": 50, "sources": ["Microsoft Threat Intelligence"], "pageSize": 100, "sortBy": [{"itemKey": "lastUpdatedTimeUtc", "sortOrder": "descending"}], "skipToken"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `microsoft_sentinel_list_data_connectors`

`GET /dataConnectors?api-version=2025-09-01` · reads

Lists the workspace's data connectors, each with its kind (e.g. AzureActiveDirectory, Office365, MicrosoftDefenderAdvancedThreatProtection) and the data types it ingests.

It takes no parameters.

### `microsoft_sentinel_list_bookmarks`

`GET /bookmarks?api-version=2025-09-01` · reads

Lists hunting bookmarks: name, the saved query and its result, notes, labels, created by and the incident a bookmark is linked to.

It takes no parameters.

### `microsoft_sentinel_add_incident_comment`

`PUT /incidents/{incidentId}/comments/{incidentCommentId}?api-version=2025-09-01` · writes: left unticked when the tile fills the form

Adds a comment to an incident, under a new GUID the caller makes up for incidentCommentId (the same GUID again would edit that comment). Body: {"properties": {"message": "Checked the host; no further activity."}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `incidentId` | path | yes | The incident's ID, the GUID in the name field list_incidents returns (not its incidentNumber). |
| `incidentCommentId` | path | yes | A new GUID for this comment, e.g. 4bb36b7b-26ff-4d1c-9cbe-0d8ab3da0014. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An app registration in Microsoft Entra with a client secret, given the Microsoft Sentinel Reader role (Microsoft Sentinel Responder for the comment tool) on the workspace's resource group; the address holds your subscription ID, resource group and workspace name, and the token address your directory ID.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://login.microsoftonline.com/your-directory-id/oauth2/v2.0/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `MICROSOFT_SENTINEL_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `https://management.azure.com/.default`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `microsoft_sentinel_list_incidents` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/microsoft-sentinel/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"microsoft_sentinel_list_incidents","arguments":{}}}'
```

The server makes `GET /incidents` on Microsoft Sentinel with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Microsoft Sentinel's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Microsoft Sentinel's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An app registration in Microsoft Entra** (https://entra.microsoft.com, App registrations, New registration) with a client secret.
- **An Azure role for it on the Sentinel workspace**, assigned on the workspace's resource group (Microsoft's recommendation) or on the workspace itself: **Microsoft Sentinel Reader** ("View data, incidents, workbooks, recommendations and other resources") for a read-only connection, or **Microsoft Sentinel Responder** ("All Reader permissions, plus manage incidents") if the agent may add incident comments. Source: https://learn.microsoft.com/en-us/azure/sentinel/roles
- **The directory (tenant) ID**, which goes in the token address.
- **The base address with three names filled in**: `https://management.azure.com/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.OperationalInsights/workspaces/<workspace-name>/providers/Microsoft.SecurityInsights`. All three are on the Log Analytics workspace's Overview page in the Azure portal. Every Sentinel operation in Microsoft's spec sits under that prefix, so putting it in the address keeps the subscription, resource group and workspace out of every tool call.

## How sign-in works

- `client_credentials` grant at `https://login.microsoftonline.com/<directory-id>/oauth2/v2.0/token`, client ID and secret in the body, scope `https://management.azure.com/.default` (the resource's identifier with `.default`, per https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow). The token goes in `Authorization: Bearer`. Same shape as the Microsoft Graph definitions here, with Azure Resource Manager's scope.
- Azure RBAC, not Graph application permissions, decides what the token may do: no API permission or admin consent is needed on the app registration, only the role assignment.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Microsoft Sentinel** tile.
2. Enter the address, of the shape `https://management.azure.com/subscriptions/your-subscription-id/resourceGroups/your-resource-group/providers/Microsoft.OperationalInsights/workspaces/your-workspace-name/providers/Microsoft.SecurityInsights` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "microsoft-sentinel",
    "baseUrl": "https://management.azure.com/subscriptions/your-subscription-id/resourceGroups/your-resource-group/providers/Microsoft.OperationalInsights/workspaces/your-workspace-name/providers/Microsoft.SecurityInsights",
    "tokenUrl": "https://login.microsoftonline.com/your-directory-id/oauth2/v2.0/token",
    "clientId": "…",
    "clientSecret": "${MICROSOFT_SENTINEL_SECRET}"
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

## Connect Microsoft Sentinel to Claude, ChatGPT, Gemini, Copilot and Grok

Once Microsoft Sentinel's tools are in a deployed server (here named `microsoft-sentinel`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/microsoft-sentinel/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `microsoft_sentinel_list_incidents` and so on, only those in the toolsets the key reaches.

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

### How to connect Microsoft Sentinel to Claude

#### Claude Code

```bash
claude mcp add --transport http microsoft-sentinel https://ontology.school.edu/<platform>/microsoft-sentinel/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"microsoft-sentinel": {"type": "http", "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Microsoft Sentinel` and the URL `https://ontology.school.edu/<platform>/microsoft-sentinel/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "microsoft-sentinel": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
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
      "content": "Which tools do you have from Microsoft Sentinel?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
      "name": "microsoft-sentinel",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "microsoft-sentinel"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Microsoft Sentinel to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Microsoft Sentinel today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Microsoft Sentinel?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "microsoft_sentinel",
      "server_url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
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
[mcp_servers.microsoft_sentinel]
url = "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Microsoft Sentinel to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "microsoft-sentinel": {
      "httpUrl": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" microsoft-sentinel https://ontology.school.edu/<platform>/microsoft-sentinel/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Microsoft Sentinel?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "microsoft_sentinel",
      "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Microsoft Sentinel that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Microsoft Sentinel to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "microsoft-sentinel": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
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
copilot mcp add --transport http microsoft-sentinel https://ontology.school.edu/<platform>/microsoft-sentinel/mcp \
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
    "microsoft-sentinel": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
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
    "microsoft-sentinel": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Microsoft Sentinel`, a description and the URL `https://ontology.school.edu/<platform>/microsoft-sentinel/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Microsoft Sentinel to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Microsoft Sentinel?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
      "server_label": "microsoft_sentinel",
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
    server_url="https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
    server_label="microsoft_sentinel",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http microsoft-sentinel https://ontology.school.edu/<platform>/microsoft-sentinel/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.microsoft_sentinel]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Microsoft Sentinel that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Microsoft Sentinel to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "microsoft-sentinel": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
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
    "microsoft-sentinel": {
      "url": "https://ontology.school.edu/<platform>/microsoft-sentinel/mcp",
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

- **Relation to `microsoft-security`.** That definition reads incidents and alerts through Microsoft Graph, which returns Sentinel's only once the workspace is onboarded to the Microsoft Defender portal (https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview), and runs KQL hunting queries. This one reads the workspace directly through Azure Resource Manager, onboarded or not, and adds what Graph does not have: incident entities, comments and tasks, analytics rules, automation rules, watchlists, threat intelligence indicators, data connectors and bookmarks. It has no KQL query tool (log queries go through the separate Log Analytics API, not included); `microsoft-security`'s `run_hunting_query` covers that for onboarded workspaces.
- **Portal change.** Microsoft's overview says: "After March 31, 2027, Microsoft Sentinel will no longer be supported in the Azure portal and will be available only in the Microsoft Defender portal" (https://learn.microsoft.com/en-us/azure/sentinel/overview). That is about the portal; the spec read here is the current stable `2025-09-01` version of the Resource Manager API.
- **api-version** is required on every Resource Manager call; each tool sends `api-version=2025-09-01` as a fixed value.
- **Incident IDs.** Paths take the incident's `name` (a GUID), not the `incidentNumber` shown in the portal.
- **Read-only POSTs.** `list_incident_alerts`, `list_incident_entities` and `query_threat_indicators` are POSTs that only read, listed in `ask`. The first two take no body.
- **Adding a comment is a PUT** to `/incidents/{incidentId}/comments/{incidentCommentId}` with a GUID the caller makes up; reusing an existing comment's GUID edits that comment. Body `{"properties": {"message": "..."}}` (example `CreateIncidentComment.json` in the spec's examples folder).
- **Paging.** Lists answer `nextLink`; the `$skipToken` in it is passed back on the next call.
- **Filters.** OData on `properties/...` fields; Microsoft's own example (`GetIncidents.json`) uses `$orderby=properties/createdTimeUtc desc` and `$top=1`.

## What was verified and how

- **Every path, method and query parameter** comes from Microsoft's spec in its own repository, https://raw.githubusercontent.com/Azure/azure-rest-api-specs/main/specification/securityinsights/resource-manager/Microsoft.SecurityInsights/SecurityInsights/stable/2025-09-01/openapi.json (info.version `2025-09-01`). The file is listed under `sources`, and `node scripts/library.mjs microsoft-sentinel --list` reads all its operations. The tools are written as `extra` only because the pick file cannot strip the `/subscriptions/{subscriptionId}/.../Microsoft.SecurityInsights` prefix that the address now holds; each path is the spec's path with that prefix removed, and each query list is the spec's parameters for that operation (operation IDs `Incidents_List`, `Incidents_Get`, `Incidents_ListAlerts`, `Incidents_ListEntities`, `IncidentComments_List`, `IncidentTasks_List`, `AlertRules_List`, `AlertRules_Get`, `AutomationRules_List`, `Watchlists_List`, `WatchlistItems_List`, `ThreatIntelligenceIndicator_QueryIndicators`, `DataConnectors_List`, `Bookmarks_List`, `IncidentComments_CreateOrUpdate`).
- The `query_threat_indicators` body keys come from the spec's `ThreatIntelligenceFilteringCriteria` definition (`pageSize`, `minConfidence`, `maxConfidence`, `minValidUntil`, `maxValidUntil`, `includeDisabled`, `sortBy`, `sources`, `patternTypes`, `threatTypes`, `ids`, `keywords`, `skipToken`) and Microsoft's example `QueryThreatIntelligence.json`.
- `node scripts/library.mjs microsoft-sentinel --check` passes with 15 endpoints.
- **Live, no credentials, 2026-12-26:** `GET https://management.azure.com/providers/Microsoft.SecurityInsights/operations?api-version=2025-09-01` answered **401** `AuthenticationFailed` ("The 'Authorization' header is missing"), which shows the host and the resource provider. A workspace-scoped path with a made-up subscription answered **404** `SubscriptionNotFound` before any sign-in check, so the workspace paths themselves could not be shown to exist without a subscription.
- **No call returned data.** No Azure tenant or token was used.

## Not verified

- Any response body or call with a token.
- That Microsoft Sentinel Reader is enough for `query_threat_indicators` and `list_data_connectors` (Microsoft's role page describes the roles in general terms only).
- Example field values in the descriptions (data connector kinds, alert rule kinds) were read from the spec's enums, not from a live workspace.

## Free test access

There is no public sandbox. Microsoft offers an Azure free account (https://azure.microsoft.com/free/); Sentinel's pricing page (https://azure.microsoft.com/en-us/pricing/details/microsoft-sentinel/) was fetched but no free-trial terms could be read from its server-rendered text. Nothing was signed up for. The owner would need an Azure subscription with a Log Analytics workspace that has Sentinel enabled.

## Host support needed

None. Client credentials with the client in the body is supported, and the address carries the workspace path.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/Azure/azure-rest-api-specs/main/specification/securityinsights/resource-manager/Microsoft.SecurityInsights/SecurityInsights/stable/2025-09-01/openapi.json (version 2025-09-01)
