# How to connect Everlaw to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/everlaw.md`](https://github.com/iblai/ontology/blob/main/docs/systems/everlaw.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/everlaw.png" alt="Everlaw logo" width="56" height="56">

ibl.ai/ontology serves Everlaw as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Everlaw with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Everlaw tile picked under Systems, beside the HTTP API form it fills: name `everlaw`, a base URL of the shape `https://api.everlaw.com/v1`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/everlaw.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_me` | `GET /me` | Returns the user the API key belongs to; a check that the sign-in works. |
| `list_projects` | `GET /projects` | Lists the projects the key's user has access to, with each one's id, name, database and owning organization; page with after and limit. |
| `get_project` | `GET /projects/{projectId}` | Returns one project by id. |
| `search_documents` | `POST /projects/{projectId}/search` | Runs a search on a project and returns the number of matching documents and a search id for get_search_results. Body: {"term": "CONTENTS", "query": {"value": "merger"}}; terms combine with {"term": "LOGICAL", "query": {"operator": "AND", "operands": [...]}}. |
| `get_search_results` | `GET /projects/{projectId}/searchResult/{searchId}` | Returns a page of the documents a search matched, sorted by document id: Bates or control number, document id and review URL, and on request metadata and a link to the text. |
| `get_document` | `GET /projects/{projectId}/document/{documentId}` | Returns one document of a project, optionally with its project, semantic and source metadata and a link to its text that expires in 24 hours. |
| `list_metadata_fields` | `GET /projects/{projectId}/metadataFields` | Lists the searchable metadata fields of a project, for building METADATA search terms. |
| `list_codes` | `GET /projects/{projectId}/codes` | Lists the coding categories of a project and the codes in each, for CODED search terms. |
| `list_binders` | `GET /projects/{projectId}/binders` | Lists the binders of a project with their names, ids, owners and document counts. |
| `list_productions` | `GET /projects/{projectId}/productions` | Lists the productions of a project with each one's id, name and creation time, and its shares if you can view production details. |
| `list_bates_prefixes` | `GET /projects/{projectId}/batesPrefixes` | Lists the Bates number prefixes used on a project. |
| `list_search_term_reports` | `GET /projects/{projectId}/searchTermReports` | Lists the search term reports of a project with their names, owners, search counts and last update. |
| `list_project_users` | `GET /projects/{projectId}/users` | Lists the users with explicit permissions on a project (org admins with implied access are not included). |

In a deployment each tool's name starts with the system's, e.g. `everlaw_get_me`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `everlaw_get_me`

`GET /me` · reads

Returns the user the API key belongs to; a check that the sign-in works.

It takes no parameters.

### `everlaw_list_projects`

`GET /projects` · reads

Lists the projects the key's user has access to, with each one's id, name, database and owning organization; page with after and limit.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `after` | query | no | The id of the element after which to start this page |
| `limit` | query | no | Max records to return |

### `everlaw_get_project`

`GET /projects/{projectId}` · reads

Returns one project by id.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |

### `everlaw_search_documents`

`POST /projects/{projectId}/search` · reads (a question sent as a POST, ticked as a read)

Runs a search on a project and returns the number of matching documents and a search id for get_search_results. Body: {"term": "CONTENTS", "query": {"value": "merger"}}; terms combine with {"term": "LOGICAL", "query": {"operator": "AND", "operands": [...]}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |
| `body` | body | yes | The JSON body to send, as one object. |

### `everlaw_get_search_results`

`GET /projects/{projectId}/searchResult/{searchId}` · reads

Returns a page of the documents a search matched, sorted by document id: Bates or control number, document id and review URL, and on request metadata and a link to the text.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |
| `searchId` | path | yes | The search result id, which may be from either a search run in the API with `PostProjectSearch`, or a search ID available in the URL of a user created search. |
| `after` | query | no | The id of the element after which to start this page |
| `limit` | query | no | Max records to return |
| `includeMetadata` | query | no | Whether to include each document's metadata in the response, default false. |
| `includeText` | query | no | Whether to include a download link to the document text, default false. |
| `includeExtractedValues` | query | no | Whether to include AI-extracted values for each document, default false. |

### `everlaw_get_document`

`GET /projects/{projectId}/document/{documentId}` · reads

Returns one document of a project, optionally with its project, semantic and source metadata and a link to its text that expires in 24 hours.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |
| `documentId` | path | yes | The document id |
| `includeText` | query | no | Whether to include a download link to the document text, default false. |
| `includeMetadata` | query | no | Whether to include each document's metadata in the response, default false. |
| `includeExtractedValues` | query | no | Whether to include AI-extracted values for each document, default false. |

### `everlaw_list_metadata_fields`

`GET /projects/{projectId}/metadataFields` · reads

Lists the searchable metadata fields of a project, for building METADATA search terms.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |

### `everlaw_list_codes`

`GET /projects/{projectId}/codes` · reads

Lists the coding categories of a project and the codes in each, for CODED search terms.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |

### `everlaw_list_binders`

`GET /projects/{projectId}/binders` · reads

Lists the binders of a project with their names, ids, owners and document counts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |
| `after` | query | no | The id of the element after which to start this page |
| `limit` | query | no | Max records to return |

### `everlaw_list_productions`

`GET /projects/{projectId}/productions` · reads

Lists the productions of a project with each one's id, name and creation time, and its shares if you can view production details.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |
| `after` | query | no | The id of the element after which to start this page |
| `limit` | query | no | Max records to return |

### `everlaw_list_bates_prefixes`

`GET /projects/{projectId}/batesPrefixes` · reads

Lists the Bates number prefixes used on a project.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |

### `everlaw_list_search_term_reports`

`GET /projects/{projectId}/searchTermReports` · reads

Lists the search term reports of a project with their names, owners, search counts and last update.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |
| `after` | query | no | The id of the element after which to start this page |
| `limit` | query | no | Max records to return |

### `everlaw_list_project_users`

`GET /projects/{projectId}/users` · reads

Lists the users with explicit permissions on a project (org admins with implied access are not included).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectId` | path | yes | The project id |
| `after` | query | no | The id of the element after which to start this page |
| `limit` | query | no | Max records to return |
| `expired` | query | no | Whether to include expired users, default false. |
| `removed` | query | no | Whether to include removed users, default false. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: Your region's API address (api.everlaw.com in the US, api.everlaw.co.uk in the UK; Everlaw's API docs give the other regions') and an API key an Organization Admin makes on the API keys tab of the Organizations page, granted only the read permissions of the endpoints the agent should call.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `EVERLAW_API_KEY`; the stored definition keeps only `Authorization: Bearer ${EVERLAW_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `everlaw_get_me` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/everlaw/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"everlaw_get_me","arguments":{}}}'
```

The server makes `GET /me` on Everlaw with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Everlaw's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Everlaw's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The API address of the region** the organization is hosted in: `https://api.everlaw.com/v1` in the US (the OpenAPI document's server is `/v1` under the docs host https://api.everlaw.com/docs/ ). A UK host, https://api.everlaw.co.uk , serves the same docs; the other regions were not looked up.
- **An Everlaw API key.** Organization Admins view and manage keys on the API keys tab of the Organizations page. Each endpoint has its own permission and a key can call only the endpoints it was granted (e.g. `GetProjects`, `PostProjectSearch`, `GetProjectSearchResult`), so the key should get only the read permissions of the tools used. Source: the "Authentication" and "API Key Permissions" sections of the OpenAPI document's description, https://api.everlaw.com/docs/everlaw-openapi.yaml

## How sign-in works

One fixed header, which the host supports: `Authorization: Bearer everlaw-api.XXXX.YYYYYYYY` (OpenAPI document, "API Key Authentication", and its `ApiKeyAuth` security scheme). Unauthenticated calls to `/v1/status`, `/v1/me` and `/v1/projects` answered 403 `{"status":403,"title":"Not authorized."}` (2026-12-26).

Everlaw also supports OAuth2 (authorization code with PKCE, and client credentials for an organization service account: `POST https://<your-everlaw-domain>/oauth2/token`, `client_id` and `client_secret` in the body, no refresh token). Its discovery document at https://app.everlaw.com/.well-known/openid-configuration answered 200 and names `https://app.everlaw.com/oauth2/token` with `client_secret_post` and `client_secret_basic`. The host could use that grant, but it works only for organizations that have enabled OAuth2, so the definition uses the API key, which every organization can issue.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Everlaw** tile.
2. Enter the address, of the shape `https://api.everlaw.com/v1` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "everlaw",
    "baseUrl": "https://api.everlaw.com/v1",
    "key": "${EVERLAW_KEY}"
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

## Connect Everlaw to Claude, ChatGPT, Gemini, Copilot and Grok

Once Everlaw's tools are in a deployed server (here named `everlaw`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/everlaw/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `everlaw_get_me` and so on, only those in the toolsets the key reaches.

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

### How to connect Everlaw to Claude

#### Claude Code

```bash
claude mcp add --transport http everlaw https://ontology.school.edu/<platform>/everlaw/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"everlaw": {"type": "http", "url": "https://ontology.school.edu/<platform>/everlaw/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Everlaw` and the URL `https://ontology.school.edu/<platform>/everlaw/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "everlaw": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/everlaw/mcp",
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
      "content": "Which tools do you have from Everlaw?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/everlaw/mcp",
      "name": "everlaw",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "everlaw"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Everlaw to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Everlaw today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Everlaw?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "everlaw",
      "server_url": "https://ontology.school.edu/<platform>/everlaw/mcp",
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
[mcp_servers.everlaw]
url = "https://ontology.school.edu/<platform>/everlaw/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Everlaw to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "everlaw": {
      "httpUrl": "https://ontology.school.edu/<platform>/everlaw/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" everlaw https://ontology.school.edu/<platform>/everlaw/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Everlaw?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "everlaw",
      "url": "https://ontology.school.edu/<platform>/everlaw/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Everlaw that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Everlaw to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "everlaw": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/everlaw/mcp",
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
copilot mcp add --transport http everlaw https://ontology.school.edu/<platform>/everlaw/mcp \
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
    "everlaw": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/everlaw/mcp",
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
    "everlaw": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/everlaw/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Everlaw`, a description and the URL `https://ontology.school.edu/<platform>/everlaw/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Everlaw to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Everlaw?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/everlaw/mcp",
      "server_label": "everlaw",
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
    server_url="https://ontology.school.edu/<platform>/everlaw/mcp",
    server_label="everlaw",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http everlaw https://ontology.school.edu/<platform>/everlaw/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.everlaw]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Everlaw that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Everlaw to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "everlaw": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/everlaw/mcp",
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
    "everlaw": {
      "url": "https://ontology.school.edu/<platform>/everlaw/mcp",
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

- **OAuth2-only endpoints were left out.** Deep Dive (`/deepDive/availableProjects`, `POST /projects/{projectId}/deepDive/questions`, `GET .../deepDive/questions/{id}`) and the homepage search list (`GET /projects/{projectId}/searches`) say API-key callers are rejected with 403. With the client-credentials sign-in they could be added.
- **Search is two steps.** `search_documents` (a POST that only reads, so it is in `ask`) returns counts and a search id; `get_search_results` pages the matching documents. Results may be stale if documents or the search change after the first page is read (operation description).
- **Search body.** `{"term": "...", "query": {...}}`, with terms such as `CONTENTS` (`{"value": "Cow"}` or `{"hasAnyText": true}`), `METADATA`, `CODED`, `BINDER`, `BATES` and `LOGICAL` to combine (`operator` AND/OR, `operands`). From the request body schema and the "Contents term" section of the document.
- **Paging** is cursor-style: `after` (an id) and `limit`.
- **Document text** comes as a link (an S3 link that expires in 24 hours on `get_document`), not inline.
- **Rate limit:** 25 requests per second per authenticating account, and keys unused for 90 days are disabled, per Everlaw's support article https://support.everlaw.com/hc/en-us/articles/360053498791 (as quoted by a search result; the article itself was not opened).
- **No writes.** The API has writes (metadata edits, text and image overlays, users, invitations); none was included.

## What was verified and how

- **Source:** all 13 tools are cut from Everlaw's own OpenAPI document, https://api.everlaw.com/docs/everlaw-openapi.yaml , which the docs page https://api.everlaw.com/docs/ loads (`spec-url="everlaw-openapi.yaml"`). Each `says` was checked against the operation's description and response schema (Project, Binder and Production properties, the search body schema).
- `node scripts/library.mjs everlaw --check` passes (13 endpoints).
- **Live:** only the unauthenticated 403s above and the OpenID discovery document. 0 of 13 tools returned data.

## Not verified

- Every tool's response with a real key.
- The API hosts of regions other than the US and UK.
- The exact permission names each tool's key needs beyond those shown in the descriptions.

## Free test access

The OpenAPI examples use `api.sandbox.everlaw.com`, but no page read says how to get a sandbox or a free developer account. API keys are made by an Organization Admin of an Everlaw customer.

## Host support needed

None.

## Vendor documents the tools were cut from

- https://api.everlaw.com/docs/everlaw-openapi.yaml (version 1.alpha)
