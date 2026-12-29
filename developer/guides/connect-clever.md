# How to connect Clever to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/clever.md`](https://github.com/iblai/ontology/blob/main/docs/systems/clever.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/clever.svg" alt="Clever logo" width="56" height="56">

ibl.ai/ontology serves Clever as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Clever with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The Clever tile picked under Systems, beside the HTTP API form it fills: name `clever`, base URL `https://api.clever.com/v3.0`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/clever.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_districts` | `GET /districts` | Returns the district this token belongs to. |
| `list_schools` | `GET /schools` | Lists the district’s schools. |
| `get_school` | `GET /schools/{id}` | Returns one school. |
| `list_school_users` | `GET /schools/{id}/users` | Lists a school’s staff, students and teachers; role picks one kind. |
| `list_users` | `GET /users` | Lists users: students, teachers, staff, district admins and contacts; role picks one kind. |
| `get_user` | `GET /users/{id}` | Returns one user. |
| `list_user_sections` | `GET /users/{id}/sections` | Lists the sections (classes) a student or teacher is in. |
| `list_students_of` | `GET /users/{id}/mystudents` | Lists the students of a teacher or a contact. |
| `list_teachers_of` | `GET /users/{id}/myteachers` | Lists a student’s teachers. |
| `list_sections` | `GET /sections` | Lists sections (classes). |
| `get_section` | `GET /sections/{id}` | Returns one section. |
| `list_section_users` | `GET /sections/{id}/users` | Lists a section’s students and teachers; role picks one kind. |
| `list_courses` | `GET /courses` | Lists courses. |
| `list_terms` | `GET /terms` | Lists terms. |

In a deployment each tool's name starts with the system's, e.g. `clever_list_districts`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `clever_list_districts`

`GET /districts` · reads

Returns the district this token belongs to.

It takes no parameters.

### `clever_list_schools`

`GET /schools` · reads

Lists the district’s schools.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_get_school`

`GET /schools/{id}` · reads

Returns one school.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |

### `clever_list_school_users`

`GET /schools/{id}/users` · reads

Lists a school’s staff, students and teachers; role picks one kind.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |
| `role` | query | no | — |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_list_users`

`GET /users` · reads

Lists users: students, teachers, staff, district admins and contacts; role picks one kind.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `role` | query | no | — |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_get_user`

`GET /users/{id}` · reads

Returns one user.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |

### `clever_list_user_sections`

`GET /users/{id}/sections` · reads

Lists the sections (classes) a student or teacher is in.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_list_students_of`

`GET /users/{id}/mystudents` · reads

Lists the students of a teacher or a contact.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_list_teachers_of`

`GET /users/{id}/myteachers` · reads

Lists a student’s teachers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_list_sections`

`GET /sections` · reads

Lists sections (classes).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_get_section`

`GET /sections/{id}` · reads

Returns one section.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |

### `clever_list_section_users`

`GET /sections/{id}/users` · reads

Lists a section’s students and teachers; role picks one kind.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | — |
| `role` | query | no | — |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_list_courses`

`GET /courses` · reads

Lists courses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

### `clever_list_terms`

`GET /terms` · reads

Lists terms.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | — |
| `starting_after` | query | no | — |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A district-app token from your Clever App Dashboard.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `CLEVER_API_KEY`; the stored definition keeps only `Authorization: Bearer ${CLEVER_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `clever_list_districts` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/clever/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"clever_list_districts","arguments":{}}}'
```

The server makes `GET /districts` on Clever with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Clever's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Clever's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A district-app token,** created when a district authorizes the app. Two ways to get it:
  - **From the App Dashboard:** take it from the district's overview.
  - **Programmatically (Clever recommends this):**
    - `GET https://clever.com/oauth/tokens` with the app's client ID and secret lists every district token granted to the app.
    - `?district=<id>` picks one district.
  - Source: https://dev.clever.com/docs/onboarding
- **Secure Sync.** Without it, a district token reaches only `/districts` and related endpoints. Section data needs Secure Sync. Source: https://dev.clever.com/docs/api-overview

## How sign-in works

- **A fixed header:** `Authorization: Bearer <district-app token>`.
- **No refresh.** The token stays valid until rotated or revoked.
- **Tokens can be rotated.** Clever advises storing the district ID, because `/oauth/tokens` "always returns the active token". Sources:
  - https://dev.clever.com/docs/onboarding
  - https://dev.clever.com/docs/build-district-roster-sync-events
- **A 401 means the token is invalid.** Fix it; do not retry. Source: https://dev.clever.com/docs/error-messages

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Clever** tile.
2. Enter the address (`https://api.clever.com/v3.0` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "clever",
    "key": "${CLEVER_KEY}"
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

## Connect Clever to Claude, ChatGPT, Gemini, Copilot and Grok

Once Clever's tools are in a deployed server (here named `clever`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/clever/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `clever_list_districts` and so on, only those in the toolsets the key reaches.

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

### How to connect Clever to Claude

#### Claude Code

```bash
claude mcp add --transport http clever https://ontology.school.edu/<platform>/clever/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"clever": {"type": "http", "url": "https://ontology.school.edu/<platform>/clever/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Clever` and the URL `https://ontology.school.edu/<platform>/clever/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "clever": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/clever/mcp",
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
      "content": "Which tools do you have from Clever?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/clever/mcp",
      "name": "clever",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "clever"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Clever to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Clever today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Clever?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "clever",
      "server_url": "https://ontology.school.edu/<platform>/clever/mcp",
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
[mcp_servers.clever]
url = "https://ontology.school.edu/<platform>/clever/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Clever to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "clever": {
      "httpUrl": "https://ontology.school.edu/<platform>/clever/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" clever https://ontology.school.edu/<platform>/clever/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Clever?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "clever",
      "url": "https://ontology.school.edu/<platform>/clever/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Clever that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Clever to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "clever": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/clever/mcp",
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
copilot mcp add --transport http clever https://ontology.school.edu/<platform>/clever/mcp \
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
    "clever": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/clever/mcp",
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
    "clever": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/clever/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Clever`, a description and the URL `https://ontology.school.edu/<platform>/clever/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Clever to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Clever?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/clever/mcp",
      "server_label": "clever",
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
    server_url="https://ontology.school.edu/<platform>/clever/mcp",
    server_label="clever",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http clever https://ontology.school.edu/<platform>/clever/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.clever]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Clever that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Clever to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "clever": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/clever/mcp",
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
    "clever": {
      "url": "https://ontology.school.edu/<platform>/clever/mcp",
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
  - `limit` defaults to 100, maximum 10,000.
  - Pages run by `starting_after` and `ending_before` in ascending ID order. Follow `links` `rel: next` until it is absent; a `next` page can be empty.
  - Paging works only with Secure Sync district tokens.
  - Source: https://dev.clever.com/docs/paging-and-limits
- **Users:**
  - v3 has one `/users` endpoint filtered by `role`: `student`, `teacher`, `staff` or `district_admin`.
  - Read the record's `roles` object.
  - Source: https://dev.clever.com/docs/api-v3-upgrade-guide
  - `list_students_of` needs a teacher's ID.
- **Rate limits:**
  - 1,200 requests per minute per token. Clever's example header shows 1,800, so the figure is inconsistent in its docs.
  - Over the limit you get an empty 429, with `X-RateLimit-*` headers.
  - Source: https://dev.clever.com/docs/error-messages

## What was verified and how

- **All 14 tools returned 200** against Clever's live API, using the public demo token Clever documents.
- **`list_students_of` needs a teacher's ID.**

## Not verified

- **District data.** Behaviour with a real district's token, as opposed to sandbox data, including which fields a district shares.
- **Token expiry.** Whether district tokens ever expire on their own; Clever's pages describe rotation, not expiry.

## Free test access

- **The sandbox district:**
  - Every developer app gets a sandbox district, "{app name} Sandbox". Source: https://dev.clever.com/docs/sync-testing
  - Its token is in App Dashboard > Data Sources > Sandbox District > API Token. Source: https://dev.clever.com/docs/secure-sync-rostering
- **Custom "#DEMO" districts** come from Clever Support: https://dev.clever.com/docs/custom-sandbox-districts
- **Sign-up:** developer sign-up at https://www.clever.com/developer-signup.
- **Live districts** need Clever certification.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/Clever/swagger-api/master/v3.0.yml (version 3.0.0)
