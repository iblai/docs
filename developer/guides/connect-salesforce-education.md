# How to connect Salesforce Education Cloud to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/salesforce-education.md`](https://github.com/iblai/ontology/blob/main/docs/systems/salesforce-education.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/salesforce-education.png" alt="Salesforce Education Cloud logo" width="56" height="56">

ibl.ai/ontology serves Salesforce Education Cloud as 7 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Salesforce Education Cloud with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The Salesforce Education Cloud tile picked under Systems, beside the HTTP API form it fills: name `salesforce-education`, a base URL of the shape `https://school.my.salesforce.com/services/data/v62.0`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/salesforce-education.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `query` | `GET /query` | Runs a SOQL query and returns the matching records, e.g. Contact, LearnerProfile, AcademicTermEnrollment or CourseOfferingParticipant. |
| `query_more` | `GET /query/{locator}` | Returns the next page of a query, by the locator at the end of its nextRecordsUrl. |
| `search` | `GET /search` | Runs a SOSL search across objects. |
| `list_objects` | `GET /sobjects` | Lists every object the org holds, with its name and label. |
| `describe_object` | `GET /sobjects/{object}/describe` | Returns an object's fields, their types and its relationships. |
| `get_record` | `GET /sobjects/{object}/{id}` | Returns one record by its ID. |
| `get_limits` | `GET /limits` | Returns the org's API limits and what is left of each. |

In a deployment each tool's name starts with the system's, e.g. `salesforce_education_query`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `salesforce_education_query`

`GET /query` · reads

Runs a SOQL query and returns the matching records, e.g. Contact, LearnerProfile, AcademicTermEnrollment or CourseOfferingParticipant.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | The SOQL, e.g. SELECT Id, Name, Email FROM Contact WHERE LastName = 'Rivera' LIMIT 20. |

### `salesforce_education_query_more`

`GET /query/{locator}` · reads

Returns the next page of a query, by the locator at the end of its nextRecordsUrl.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `locator` | path | yes | The last part of nextRecordsUrl from the page before. |

### `salesforce_education_search`

`GET /search` · reads

Runs a SOSL search across objects.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | The SOSL, e.g. FIND {Rivera} IN NAME FIELDS RETURNING Contact(Id, Name, Email). |

### `salesforce_education_list_objects`

`GET /sobjects` · reads

Lists every object the org holds, with its name and label.

It takes no parameters.

### `salesforce_education_describe_object`

`GET /sobjects/{object}/describe` · reads

Returns an object's fields, their types and its relationships.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `object` | path | yes | The object's API name, e.g. Contact or LearnerProfile. |

### `salesforce_education_get_record`

`GET /sobjects/{object}/{id}` · reads

Returns one record by its ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `object` | path | yes | The object's API name. |
| `id` | path | yes | The record's 15- or 18-character ID. |
| `fields` | query | no | The fields to return, separated by commas; leave out for all. |

### `salesforce_education_get_limits`

`GET /limits` · reads

Returns the org's API limits and what is left of each.

It takes no parameters.

## How does the server sign in?

OAuth 2.0 client credentials; token address `/services/oauth2/token`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An External Client App or Connected App with the client credentials flow turned on and a run-as user; its consumer key is the client ID and its consumer secret the client secret.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `/services/oauth2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `SALESFORCE_EDUCATION_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `salesforce_education_query` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/salesforce-education/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"salesforce_education_query","arguments":{"q":"SELECT Id, Name, IsActive FROM User ORDER BY Name LIMIT 5"}}}'
```

The server makes `GET /query` on Salesforce Education Cloud with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Salesforce Education Cloud's JSON answer, as text>"
      }
    ]
  }
}
```

Recorded answer: 5 records, against a Developer Edition org on 2026-12-26, as recorded below.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An External Client App with the client credentials flow.** This is the setup proven live on 2026-12-26 (a Connected App was not needed):
  - In Setup, External Client App Manager: create the app and enable OAuth.
  - OAuth scope: "Manage user data via APIs (api)" is enough for every tool.
  - Tick **Enable Client Credentials Flow** twice: in the app's OAuth settings, and again in its OAuth policies, where the run-as ("Run As") user is chosen.
  - Source (read only as a search summary; the page renders by JavaScript): https://help.salesforce.com/s/articleView?id=xcloud.configure_client_credentials_flow_for_external_client_apps.htm&type=5
- **A run-as user.** The admin selects an execution ("Run As") user. Every call acts as that user, so give it only the object and field access the tools need.
- **Scopes:** set on the app. The token request carries none, and `refresh_token`/`offline_access` are dropped for this flow.
- **Hand over** to us:
  - the consumer key (client ID) and consumer secret;
  - the org's **My Domain** address, e.g. `https://school.my.salesforce.com`. `login.salesforce.com` and `test.salesforce.com` do not serve this flow.
  - Source (search summary): https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.remoteaccess_oauth_client_credentials_flow.htm&type=5

## How sign-in works

- **The token request:** POST `/services/oauth2/token` on the My Domain host with `grant_type=client_credentials`, client ID and secret in the form body.
- **No refresh token.** The host asks again when the token expires or a call answers 401.
- **Lifetime** follows the org's session settings and is not returned as a fixed number.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Salesforce Education Cloud** tile.
2. Enter the address, of the shape `https://school.my.salesforce.com/services/data/v62.0` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "salesforce-education",
    "baseUrl": "https://school.my.salesforce.com/services/data/v62.0",
    "clientId": "…",
    "clientSecret": "${SALESFORCE_EDUCATION_SECRET}"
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

## Connect Salesforce Education Cloud to Claude, ChatGPT, Gemini, Copilot and Grok

Once Salesforce Education Cloud's tools are in a deployed server (here named `salesforce-education`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/salesforce-education/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `salesforce_education_query` and so on, only those in the toolsets the key reaches.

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

### How to connect Salesforce Education Cloud to Claude

#### Claude Code

```bash
claude mcp add --transport http salesforce-education https://ontology.school.edu/<platform>/salesforce-education/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"salesforce-education": {"type": "http", "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Salesforce Education Cloud` and the URL `https://ontology.school.edu/<platform>/salesforce-education/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "salesforce-education": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/salesforce-education/mcp",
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
      "content": "Which tools do you have from Salesforce Education Cloud?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
      "name": "salesforce-education",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "salesforce-education"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Salesforce Education Cloud to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Salesforce Education Cloud today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Salesforce Education Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "salesforce_education",
      "server_url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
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
[mcp_servers.salesforce_education]
url = "https://ontology.school.edu/<platform>/salesforce-education/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Salesforce Education Cloud to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "salesforce-education": {
      "httpUrl": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" salesforce-education https://ontology.school.edu/<platform>/salesforce-education/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Salesforce Education Cloud?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "salesforce_education",
      "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Salesforce Education Cloud that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Salesforce Education Cloud to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "salesforce-education": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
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
copilot mcp add --transport http salesforce-education https://ontology.school.edu/<platform>/salesforce-education/mcp \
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
    "salesforce-education": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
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
    "salesforce-education": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Salesforce Education Cloud`, a description and the URL `https://ontology.school.edu/<platform>/salesforce-education/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Salesforce Education Cloud to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Salesforce Education Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
      "server_label": "salesforce_education",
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
    server_url="https://ontology.school.edu/<platform>/salesforce-education/mcp",
    server_label="salesforce_education",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http salesforce-education https://ontology.school.edu/<platform>/salesforce-education/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.salesforce_education]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Salesforce Education Cloud that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Salesforce Education Cloud to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "salesforce-education": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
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
    "salesforce-education": {
      "url": "https://ontology.school.edu/<platform>/salesforce-education/mcp",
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

- **Query paging:**
  - A SOQL `query` returns up to 2,000 records (live at v62.0: 1,972 a batch for a 21,922-row query, so do not count on exactly 2,000).
  - `done: false` with `nextRecordsUrl` means more; `query_more` fetches the locator.
  - The `Sforce-Query-Options: batchSize=` header accepts 200–2,000.
  - Sources:
    - https://developer.salesforce.com/docs/platform/api-rest/guide/resources-query.html
    - https://developer.salesforce.com/docs/platform/api-rest/guide/headers-queryoptions.html
- **Daily limits:**
  - `/limits` returns `DailyApiRequests`, among others. It needs the View Setup and Configuration permission. Source: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-limits.html
  - Past the daily cap, calls return 403 `REQUEST_LIMIT_EXCEEDED`. Source: https://developer.salesforce.com/docs/platform/api/guide/implementation-considerations.html
- **Search lags writes.** SOSL reads a search index: a new record was not found by `search` for about a minute, while `query` found it at once.
- **The version is in the path.** The API version sits in the base address (`/services/data/v62.0`). Education Cloud objects, such as the ones under its data model, are queried like any other object through `query` and `describe_object`.

## What was verified and how

- **Live, on 2026-12-26, against a Developer Edition org** (not an Education Cloud org), through the host's own path (the console's save, a server with `salesforce-education-reads`, the gateway's `tools/list` and `tools/call`), with `lib/library/live.e2e.test.ts`. Base address `https://<my-domain>/services/data/v62.0`; `GET /services/data` listed 39 versions, 31.0 to 68.0, so **v62.0 is served**.
  - **Sign-in:** the save's token request to `/services/oauth2/token` (client credentials, ID and secret in the form) answered 200 (checked directly too); the token carried scope `api`. The secret was in the env file only, and neither it nor the token was in any other file or answer.
  - Every call below answered 2xx (the runtime turns any other status into an error, which the test fails on) with JSON.
  - **`tools/list`** listed exactly the 7 tools, none with a credential parameter.
  - **`list_objects`:** `sobjects` of 1,481 at v62.0. **`describe_object`** Contact: 67 fields. **`get_limits`:** the limits object.
  - **`query`:** `SELECT Id, Name FROM Account WHERE Name LIKE 'ibl.ai ontology live test%'` 2 records; `SELECT Id, Name, IsActive FROM User ORDER BY Name LIMIT 5` 5 records; `SELECT Id, Field FROM FieldPermissions` 1,972 of 21,922 with `done: false` and `nextRecordsUrl`.
  - **`query_more`** with that URL's last segment: the next 1,972 and a further locator.
  - **`get_record`** Account by the ID the query returned, `fields=Id,Name,Industry`: the record.
  - **`search`** `FIND {ontology live test} IN NAME FIELDS RETURNING Account(Id, Name)`: 2 records (0 right after the records were created).
- **Paths:** the 7 paths also match the simple-salesforce client library, which is third-party.

## Not verified

- **Education Cloud objects.** The org is a plain Developer Edition: `LearnerProfile`, `AcademicTerm`, `AcademicTermEnrollment`, `CourseOffering`, `CourseOfferingParticipant` and `LearningProgram` are not in its `list_objects`. The tools are generic, so in an Education Cloud org they are queried like any other object, but no such call was made.
- **Setup steps for a Connected App**, and whether the run-as user needs the "API Only User" permission: only an External Client App was tried.

## Free test access

- **Developer Edition:** free, and it expires if not logged into. Source: https://developer.salesforce.com/docs/platform/connect-rest-api/guide/quickstart_dev_org.html
- **Education Cloud trials:** 30 days, from Salesforce's developer free-trials page: https://developer.salesforce.com/free-trials/comparison/education-cloud. That page answered 403 to the fetcher, so the detail is from its search summary.
- **Trailhead:** its Education Cloud module uses a Developer Edition org with sample data: https://trailhead.salesforce.com/content/learn/modules/education-cloud-basics/see-education-cloud-in-action
