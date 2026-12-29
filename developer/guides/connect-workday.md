# How to connect Workday to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/workday.md`](https://github.com/iblai/ontology/blob/main/docs/systems/workday.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/workday.svg" alt="Workday logo" width="56" height="56">

ibl.ai/ontology serves Workday as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Workday with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Workday tile picked under Systems, beside the HTTP API form it fills: name `workday`, a base URL of the shape `https://wd2-impl-services1.workday.com/ccx/api/staffing/v7/acme`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/workday.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_workers` | `GET /workers` | Lists workers with their current job; search matches a name. |
| `get_worker` | `GET /workers/{ID}` | Returns one worker and their current staffing information. |
| `list_service_dates` | `GET /workers/{ID}/serviceDates` | Lists a worker’s service dates: hire date, continuous service and the like. |
| `list_worker_skills` | `GET /workers/{ID}/skillItems` | Lists a worker’s skills. |
| `list_supervisory_orgs` | `GET /supervisoryOrganizations` | Lists supervisory organizations. |
| `get_supervisory_org` | `GET /supervisoryOrganizations/{ID}` | Returns one supervisory organization. |
| `list_org_members` | `GET /supervisoryOrganizations/{ID}/members` | Lists the members of a supervisory organization. |
| `get_org_chart` | `GET /supervisoryOrganizations/{ID}/orgChart` | Returns the organization chart under a supervisory organization. |
| `list_jobs` | `GET /jobs` | Lists jobs. |
| `get_job` | `GET /jobs/{ID}` | Returns one job. |
| `list_job_profiles` | `GET /jobProfiles` | Lists job profiles. |
| `get_job_profile` | `GET /jobProfiles/{ID}` | Returns one job profile. |
| `list_job_families` | `GET /jobFamilies` | Lists job families. |

In a deployment each tool's name starts with the system's, e.g. `workday_list_workers`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `workday_list_workers`

`GET /workers` · reads

Lists workers with their current job; search matches a name.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search` | query | no | Searches workers by name or worker ID. The search is case-insensitive. You can include space-delimited search strings for an OR search. |
| `email` | query | no | Only return workers whose email matches. |
| `includeTerminatedWorkers` | query | no | Include terminated workers in the output |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_get_worker`

`GET /workers/{ID}` · reads

Returns one worker and their current staffing information.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Employee_ID, Contingent_Worker_ID - **Named entry**: Valid values: `me`. |

### `workday_list_service_dates`

`GET /workers/{ID}/serviceDates` · reads

Lists a worker’s service dates: hire date, continuous service and the like.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Employee_ID, Contingent_Worker_ID - **Named entry**: Valid values: `me`. |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_list_worker_skills`

`GET /workers/{ID}/skillItems` · reads

Lists a worker’s skills.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Employee_ID, Contingent_Worker_ID - **Named entry**: Valid values: `me`. |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_list_supervisory_orgs`

`GET /supervisoryOrganizations` · reads

Lists supervisory organizations.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_get_supervisory_org`

`GET /supervisoryOrganizations/{ID}` · reads

Returns one supervisory organization.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Organization_Reference_ID |

### `workday_list_org_members`

`GET /supervisoryOrganizations/{ID}/members` · reads

Lists the members of a supervisory organization.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Organization_Reference_ID |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_get_org_chart`

`GET /supervisoryOrganizations/{ID}/orgChart` · reads

Returns the organization chart under a supervisory organization.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Organization_Reference_ID |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_list_jobs`

`GET /jobs` · reads

Lists jobs.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_get_job`

`GET /jobs/{ID}` · reads

Returns one job.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Position_ID |

### `workday_list_job_profiles`

`GET /jobProfiles` · reads

Lists job profiles.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

### `workday_get_job_profile`

`GET /jobProfiles/{ID}` · reads

Returns one job profile.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The Workday ID of the resource. Accepts: - **Workday ID**: Workday ID (32-character lowercase hexadecimal string). - **Reference ID**: Workday reference ID (Type=Value). Valid types: Job_Profile_ID |

### `workday_list_job_families`

`GET /jobFamilies` · reads

Lists job families.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | The maximum number of objects in a single response. The default is 20. The maximum is 100. |
| `offset` | query | no | The zero-based index of the first object in a response collection. The default is 0. Use offset with the limit parameter to control paging of a response collection. Example: If limit is 5 and offset is 9, the response returns a collection of 5 objects starting with the 10th object. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `the customer's own`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An API client for integrations and its refresh token; View API Clients in Workday shows both addresses.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**: the customer's own, of the shape `https://wd2-impl-services1.workday.com/ccx/oauth2/acme/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `WORKDAY_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `WORKDAY_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `workday_list_workers` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/workday/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"workday_list_workers","arguments":{}}}'
```

The server makes `GET /workers` on Workday with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Workday's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Workday's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **Register an API client.** A Workday security administrator runs the **Register API Client for Integrations** task:
  - Leave **Non-Expiring Refresh Tokens** ticked; it is the default and "Prevents the refresh token from timing out".
  - Choose the functional areas to cover as the scope. Staffing is the one these tools use.
  - Workday recommends **Include Workday Owned Scope**.
- **Make a refresh token.**
  1. From the client's related actions, choose API Client > **Manage Refresh Tokens for Integrations**.
  2. Pick the Workday account (an integration system user).
  3. Click **Generate New Refresh Token** and copy it.
  - Workday notes "You can't perform these steps as an Integration System User".
  - Source: https://doc.workday.com/admin-guide/en-us/workday-studio/integration-design/common-components/the-prismanalytics-subassembly/tzr1533120600898.html
  - Another example of the same flow: https://doc.workday.com/admin-guide/en-us/workday-data-cloud/data-out/workday-data-lake/register-api-client-for-data-lake--refresh-token-g.html
- **Find the addresses.** The **View API Clients** report shows the "Workday REST API Endpoint" and the token endpoint. Source: https://doc.workday.com/admin-guide/en-us/workday-studio/integration-design/common-components/the-prismanalytics-subassembly/qjw1533213809425.html
- **Hand over** to us:
  - the client ID and secret;
  - the refresh token;
  - the token endpoint;
  - the Staffing REST base, e.g. `https://<host>/ccx/api/staffing/v7/<tenant>`.

## How sign-in works

- **The token request:** OAuth 2.0 refresh-token grant at the tenant's token endpoint, client ID and secret in HTTP Basic.
- **Token rotation:** with non-expiring refresh tokens, the same refresh token keeps working.
- **Access token lifetime:** not stated on a public page I found for integration clients. The host renews when a token is near expiry, or on a 401.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Workday** tile.
2. Enter the address, of the shape `https://wd2-impl-services1.workday.com/ccx/api/staffing/v7/acme` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "workday",
    "baseUrl": "https://wd2-impl-services1.workday.com/ccx/api/staffing/v7/acme",
    "tokenUrl": "https://wd2-impl-services1.workday.com/ccx/oauth2/acme/token",
    "clientId": "…",
    "clientSecret": "${WORKDAY_SECRET}",
    "refreshToken": "${WORKDAY_REFRESH_TOKEN}"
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

## Connect Workday to Claude, ChatGPT, Gemini, Copilot and Grok

Once Workday's tools are in a deployed server (here named `workday`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/workday/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `workday_list_workers` and so on, only those in the toolsets the key reaches.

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

### How to connect Workday to Claude

#### Claude Code

```bash
claude mcp add --transport http workday https://ontology.school.edu/<platform>/workday/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"workday": {"type": "http", "url": "https://ontology.school.edu/<platform>/workday/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Workday` and the URL `https://ontology.school.edu/<platform>/workday/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "workday": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/workday/mcp",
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
      "content": "Which tools do you have from Workday?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/workday/mcp",
      "name": "workday",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "workday"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Workday to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Workday today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Workday?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "workday",
      "server_url": "https://ontology.school.edu/<platform>/workday/mcp",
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
[mcp_servers.workday]
url = "https://ontology.school.edu/<platform>/workday/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Workday to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "workday": {
      "httpUrl": "https://ontology.school.edu/<platform>/workday/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" workday https://ontology.school.edu/<platform>/workday/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Workday?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "workday",
      "url": "https://ontology.school.edu/<platform>/workday/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Workday that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Workday to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "workday": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/workday/mcp",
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
copilot mcp add --transport http workday https://ontology.school.edu/<platform>/workday/mcp \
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
    "workday": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/workday/mcp",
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
    "workday": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/workday/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Workday`, a description and the URL `https://ontology.school.edu/<platform>/workday/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Workday to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Workday?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/workday/mcp",
      "server_label": "workday",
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
    server_url="https://ontology.school.edu/<platform>/workday/mcp",
    server_label="workday",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http workday https://ontology.school.edu/<platform>/workday/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.workday]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Workday that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Workday to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "workday": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/workday/mcp",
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
    "workday": {
      "url": "https://ontology.school.edu/<platform>/workday/mcp",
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

- **Paging:**
  - `limit` defaults to 20, maximum 100; `offset` defaults to 0.
  - Answers carry `data` and `total`.
  - Source: https://developer.workday.com/documentation/GUID-85810465-bcfb-4fdf-a26d-55eaff3968a8-enHYPHENus/WorkdayRESTAPIFundamentals
- **Throttling:** Workday may answer 429 under load; back off and retry. Source: https://developer.workday.com/documentation/dan1370797408285/ReferenceIntegrationsEIBandWebServiceLimits
- **Versions in the URL:**
  - The service and its version are in the base address (`staffing/v7`).
  - The tenant name is the last segment.
  - Hosts differ by data centre and environment, e.g. `wd2-impl-services1` for an implementation tenant.
- **Results are scoped.** What comes back depends on the security groups of the Workday account the refresh token belongs to.

## What was verified and how

- **Built from Workday's published OpenAPI document**, the source the pick file names: the Staffing v7 OAS2 file at https://community.workday.com/sites/default/files/file-hosting/restapi/staffing_v7_20261121_oas2.json.
- **No live read was made this round.**

## Not verified

- **No live call.**
- **The token endpoint path** `/ccx/oauth2/<tenant>/token` used as the example is not confirmed on a public Workday page.
- **Access token lifetime** for integration clients.

## Free test access

- **No public sandbox.** Workday's documentation assumes a customer tenant; customers test in their implementation or sandbox tenants. No self-service developer tenant was found.

## Vendor documents the tools were cut from

- https://community.workday.com/sites/default/files/file-hosting/restapi/staffing_v7_20261121_oas2.json (version v7)
