# How to connect Relativity to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/relativity.md`](https://github.com/iblai/ontology/blob/main/docs/systems/relativity.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/relativity.png" alt="Relativity logo" width="56" height="56">

ibl.ai/ontology serves Relativity as 12 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Relativity with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Relativity tile picked under Systems, beside the HTTP API form it fills: name `relativity`, a base URL of the shape `https://yourfirm.relativity.one/Relativity.REST/api`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/relativity.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `query_objects` | `POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/query` | Queries documents or other objects in a workspace (workspaceID -1 for admin-level objects such as workspaces, artifact type 8). Body: {"request": {"objectType": {"artifactTypeID": 10}, "fields": [{"Name": "Control Number"}], "condition": "'Extracted Text' LIKE 'merger'", "sorts": []}, "start": 1, "length": 100}. |
| `query_objects_slim` | `POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/queryslim` | Runs the same query as query_objects but returns each object's field values as a plain array in the order the fields were asked for. Body as query_objects: {"request": {...}, "start": 1, "length": 100}. |
| `read_object` | `POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/read` | Reads the named fields of one object, such as a document, by its Artifact ID. Body: {"request": {"Object": {"ArtifactID": 1048519}, "Fields": [{"Name": "Control Number"}, {"Name": "Email Subject"}]}}. |
| `stream_long_text` | `POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/streamlongtext` | Returns the full text of one long text field of a document, such as Extracted Text, as a text stream (UTF-16 for Unicode fields). Body: {"exportObject": {"ArtifactID": 1048519}, "longTextField": {"ArtifactID": 1003668}}. |
| `get_workspace` | `GET /relativity-environment/v1/workspace/{workspaceID}` | Returns one workspace's settings: name, matter, status, resource pool, file repository, cache location, SQL server and production restrictions. |
| `get_workspace_summary` | `GET /relativity-environment/v1/workspace/{workspaceID}/summary` | Returns a workspace's document count and the total size of its files in bytes. |
| `list_saved_searches` | `POST /relativity-environment/v1/workspace/{workspaceID}/query-eligible-saved-searches` | Lists the saved searches in a workspace that may be used as production restrictions. Body: {"request": {"Fields": [{"Name": "*"}], "Condition": ""}, "start": 1, "length": 1000}. |
| `get_matter` | `GET /relativity-environment/v1/workspaces/-1/matters/{matterID}` | Returns one matter: its name, number, client, status and notes. |
| `list_workspace_users` | `GET /Relativity-Identity/v1/workspaces/{workspaceID}/users` | Lists all users of a workspace with their information. |
| `query_workspace_users` | `POST /Relativity-Identity/v1/workspaces/{workspaceID}/query-users` | Lists a workspace's users with filtering, ordering and paging. Body: {"query": {"Condition": "'Email Address' LIKE 'smith'", "Sorts": []}, "start": 1, "length": 50}. |
| `get_my_workspace_user` | `GET /Relativity-Identity/v1/workspaces/{workspaceID}/users/me` | Returns the user this sign-in acts as within a workspace; the user's Artifact ID can differ from one workspace to another. |
| `check_workspace_access` | `GET /Relativity-Identity/v1/workspaces/{workspaceArtifactID}/has-access` | Says whether the user this sign-in acts as has access to a workspace. |

In a deployment each tool's name starts with the system's, e.g. `relativity_query_objects`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `relativity_query_objects`

`POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/query` · reads (a question sent as a POST, ticked as a read)

Queries documents or other objects in a workspace (workspaceID -1 for admin-level objects such as workspaces, artifact type 8). Body: {"request": {"objectType": {"artifactTypeID": 10}, "fields": [{"Name": "Control Number"}], "condition": "'Extracted Text' LIKE 'merger'", "sorts": []}, "start": 1, "length": 100}.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | — |
| `body` | body | yes | The JSON body to send, as one object. |

### `relativity_query_objects_slim`

`POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/queryslim` · reads (a question sent as a POST, ticked as a read)

Runs the same query as query_objects but returns each object's field values as a plain array in the order the fields were asked for. Body as query_objects: {"request": {...}, "start": 1, "length": 100}.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | — |
| `body` | body | yes | The JSON body to send, as one object. |

### `relativity_read_object`

`POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/read` · reads (a question sent as a POST, ticked as a read)

Reads the named fields of one object, such as a document, by its Artifact ID. Body: {"request": {"Object": {"ArtifactID": 1048519}, "Fields": [{"Name": "Control Number"}, {"Name": "Email Subject"}]}}.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | — |
| `body` | body | yes | The JSON body to send, as one object. |

### `relativity_stream_long_text`

`POST /Relativity.ObjectManager/v1/workspace/{workspaceID}/object/streamlongtext` · reads (a question sent as a POST, ticked as a read)

Returns the full text of one long text field of a document, such as Extracted Text, as a text stream (UTF-16 for Unicode fields). Body: {"exportObject": {"ArtifactID": 1048519}, "longTextField": {"ArtifactID": 1003668}}.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | — |
| `body` | body | yes | The JSON body to send, as one object. |

### `relativity_get_workspace`

`GET /relativity-environment/v1/workspace/{workspaceID}` · reads

Returns one workspace's settings: name, matter, status, resource pool, file repository, cache location, SQL server and production restrictions.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | — |

### `relativity_get_workspace_summary`

`GET /relativity-environment/v1/workspace/{workspaceID}/summary` · reads

Returns a workspace's document count and the total size of its files in bytes.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | — |

### `relativity_list_saved_searches`

`POST /relativity-environment/v1/workspace/{workspaceID}/query-eligible-saved-searches` · reads (a question sent as a POST, ticked as a read)

Lists the saved searches in a workspace that may be used as production restrictions. Body: {"request": {"Fields": [{"Name": "*"}], "Condition": ""}, "start": 1, "length": 1000}.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | — |
| `body` | body | yes | The JSON body to send, as one object. |

### `relativity_get_matter`

`GET /relativity-environment/v1/workspaces/-1/matters/{matterID}` · reads

Returns one matter: its name, number, client, status and notes.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `matterID` | path | yes | — |

### `relativity_list_workspace_users`

`GET /Relativity-Identity/v1/workspaces/{workspaceID}/users` · reads

Lists all users of a workspace with their information.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | The ArtifactID of the workspace used to retrieve a list of all users. Use -1 to retrieve users from the admin-level context. |

### `relativity_query_workspace_users`

`POST /Relativity-Identity/v1/workspaces/{workspaceID}/query-users` · reads (a question sent as a POST, ticked as a read)

Lists a workspace's users with filtering, ordering and paging. Body: {"query": {"Condition": "'Email Address' LIKE 'smith'", "Sorts": []}, "start": 1, "length": 50}.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | The ArtifactID of the workspace used to retrieve a list of all users. Use -1 to retrieve users from the admin-level context. |
| `body` | body | yes | The JSON body to send, as one object. |

### `relativity_get_my_workspace_user`

`GET /Relativity-Identity/v1/workspaces/{workspaceID}/users/me` · reads

Returns the user this sign-in acts as within a workspace; the user's Artifact ID can differ from one workspace to another.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceID` | path | yes | The ArtifactID of the workspace used to retrieve a list of all users. Use -1 to retrieve users from the admin-level context. |

### `relativity_check_workspace_access`

`GET /Relativity-Identity/v1/workspaces/{workspaceArtifactID}/has-access` · reads

Says whether the user this sign-in acts as has access to a workspace.

Sent on every call: `X-CSRF-Header: ontology`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workspaceArtifactID` | path | yes | Workspace ArtifactID. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `/Relativity/Identity/connect/token`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: Your instance's address followed by /Relativity.REST/api, the client ID and secret of an OAuth2 client with the Client Credentials flow (Authentication > OAuth2 Client Manager) whose context user may see only what the agent should read.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `/Relativity/Identity/connect/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `RELATIVITY_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `SystemUserInfo`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `relativity_get_workspace` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/relativity/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"relativity_get_workspace","arguments":{"workspaceID":"<workspaceID>"}}}'
```

The server makes `GET /relativity-environment/v1/workspace/{workspaceID}` on Relativity with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Relativity's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Relativity's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The instance address** followed by `/Relativity.REST/api`, e.g. `https://yourfirm.relativity.one/Relativity.REST/api`. Every REST page writes URLs as `<host>/Relativity.Rest/api/<service>/...` (Object Manager REST page, https://platform.relativity.com/RelativityaiR/Content/BD_Object_Manager/Object_Manager_service.md ), and each OpenAPI document names `/Relativity.REST/api` as its server prefix.
- **An OAuth2 client with the Client Credentials flow.** In Relativity: Home > Authentication > OAuth2 Client Manager > New OAuth2 Client, Flow Grant Type **Client Credentials**, and a **Context User** whose permissions the calls run under (Relativity suggests a member of the Relativity Administrators group; for an agent, a user who may see only the workspaces it should read is safer). Relativity recommends a 60-minute access token lifetime. Source: https://platform.relativity.com/RelativityOne/Content/REST_API/REST_API_authentication.htm

## How sign-in works

- **Client credentials, secret in the body**, which the host supports: `POST <host>/Relativity/Identity/connect/token`, `application/x-www-form-urlencoded`, with `grant_type=client_credentials`, `scope=SystemUserInfo`, `client_id` and `client_secret` in the form; the answer is a bearer token sent as `Authorization: Bearer <token>` (REST API authentication page above). The definition's `tokenUrl` is `/Relativity/Identity/connect/token`, which the host resolves on the base URL's origin.
- **X-CSRF-Header.** Relativity's HTTP headers page says the CSRF header "must be included in requests", set "to any value except an empty string", and that a request without it fails; its example value is `-` (https://platform.relativity.com/RelativityOne/Content/REST_API/HTTP_headers.htm ). The definition sends it itself as a fixed header on every tool (`X-CSRF-Header: ontology`), so the customer enters nothing for it. It is not a secret.
- Basic authentication is being retired in 2027 (sandbox from March 15, production by March 31, 2027) per the authentication page; the definition does not use it.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Relativity** tile.
2. Enter the address, of the shape `https://yourfirm.relativity.one/Relativity.REST/api` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "relativity",
    "baseUrl": "https://yourfirm.relativity.one/Relativity.REST/api",
    "clientId": "…",
    "clientSecret": "${RELATIVITY_SECRET}"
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

## Connect Relativity to Claude, ChatGPT, Gemini, Copilot and Grok

Once Relativity's tools are in a deployed server (here named `relativity`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/relativity/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `relativity_query_objects` and so on, only those in the toolsets the key reaches.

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

### How to connect Relativity to Claude

#### Claude Code

```bash
claude mcp add --transport http relativity https://ontology.school.edu/<platform>/relativity/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"relativity": {"type": "http", "url": "https://ontology.school.edu/<platform>/relativity/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Relativity` and the URL `https://ontology.school.edu/<platform>/relativity/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "relativity": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/relativity/mcp",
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
      "content": "Which tools do you have from Relativity?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/relativity/mcp",
      "name": "relativity",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "relativity"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Relativity to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Relativity today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Relativity?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "relativity",
      "server_url": "https://ontology.school.edu/<platform>/relativity/mcp",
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
[mcp_servers.relativity]
url = "https://ontology.school.edu/<platform>/relativity/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Relativity to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "relativity": {
      "httpUrl": "https://ontology.school.edu/<platform>/relativity/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" relativity https://ontology.school.edu/<platform>/relativity/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Relativity?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "relativity",
      "url": "https://ontology.school.edu/<platform>/relativity/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Relativity that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Relativity to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "relativity": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/relativity/mcp",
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
copilot mcp add --transport http relativity https://ontology.school.edu/<platform>/relativity/mcp \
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
    "relativity": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/relativity/mcp",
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
    "relativity": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/relativity/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Relativity`, a description and the URL `https://ontology.school.edu/<platform>/relativity/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Relativity to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Relativity?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/relativity/mcp",
      "server_label": "relativity",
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
    server_url="https://ontology.school.edu/<platform>/relativity/mcp",
    server_label="relativity",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http relativity https://ontology.school.edu/<platform>/relativity/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.relativity]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Relativity that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Relativity to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "relativity": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/relativity/mcp",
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
    "relativity": {
      "url": "https://ontology.school.edu/<platform>/relativity/mcp",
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

- **Most reads are POSTs.** Object Manager query, query-slim, read and stream-long-text, the saved-search list and the workspace user query take a JSON body, so they are in `ask`. Their bodies follow the vendor's samples on the Object Manager REST page and the Workspace Manager REST page (https://platform.relativity.com/RelativityaiR/Content/BD_Environment/Workspace_Manager_service.md ).
- **start and length go in the body.** The OpenAPI documents list `start` and `length` as query parameters of `query`, `queryslim` and `query-eligible-saved-searches`, but the vendor's REST page samples and its C# sample send them in the JSON body (`"start": 1, "length": 100`). The definition follows the samples and exposes no query parameters for those tools; the descriptions show them in the body.
- **Listing workspaces** has no dedicated tool: Object Manager query in the admin context, `workspaceID` -1 (the Workspace Manager page: "To indicate the admin-level context, set the {workspaceID} path parameter to -1"), with object type artifact type ID 8. The 8 is Relativity's workspace artifact type as generally used, not checked on a page read here; documents are artifact type 10 (Object Manager page).
- **Artifact IDs.** A user's Artifact ID can differ between workspaces (users/me description).
- **Text.** `stream_long_text` answers a text stream, UTF-16 for Unicode fields (Object Manager page).
- **Rate limit.** Object Manager has a dynamic global rate limit and answers 429 with `RateLimit-*` headers; consumers are told apart by an `X-Kepler-Referrer` header, which the host does not send (Object Manager page, "Rate limit").
- **Deprecations.** Workspace Manager create and update are marked deprecated (August 1 and December 9, 2026) in favour of a Workspace Service API; the read and summary endpoints used here are not marked.
- **Keyword Search Manager was left out**: its REST paths contain a space (`/Relativity.Services.Search.ISearchModule/Keyword%20Search%20Manager/QueryAsync`), which is not a path the host's tools can carry.
- **No writes.** Object Manager `update` (coding a document) was left out on purpose.
- **Product name.** The developer site now calls RelativityOne "Relativity aiR" (https://platform.relativity.com/RelativityaiR/llms.txt ); the OpenAPI files are under that path.

## What was verified and how

- **Sources:** the tools are cut from three of Relativity's own OpenAPI 3.0.1 documents, linked from its REST reference pages (e.g. https://platform.relativity.com/RelativityaiR/Content/BD_Object_Manager/ObjectManagerRESTAPI.html ):
  - https://platform.relativity.com/RelativityaiR/Content/OASFiles/Relativity.ObjectManager.Server.ObjectManager.V1.json
  - https://platform.relativity.com/RelativityaiR/Content/OASFiles/Relativity.Environment.Services.Interfaces.Environment.V1.json
  - https://platform.relativity.com/RelativityaiR/Content/OASFiles/Relativity.Identity.V1.json
- The documents' own descriptions are mostly empty (`[Public] IObjectManager - `), so each `says` was written from the REST pages: Object Manager (query body, read, streamlongtext body and UTF-16 note), Workspace Manager (read fields, summary's DocumentCount and FileSize, saved searches for production restrictions, the -1 admin context), and the Identity document's own descriptions for the user endpoints.
- Sign-in: the REST API authentication page and the HTTP headers page, both linked above.
- `node scripts/library.mjs relativity --check` passes (12 endpoints).
- **Live:** none. Relativity has no public instance; no call was made.

## Not verified

- Every tool's response with a real token.
- Whether Kepler also accepts `start`/`length` as query parameters, as the OpenAPI documents say.
- That the token endpoint and `SystemUserInfo` scope are the same on every RelativityOne / aiR instance as on the page read; the page is for RelativityOne, and Server versions have their own pages.
- The query body field casing (`objectType`/`ObjectType`); the vendor's samples mix both.
- `query_workspace_users`' condition syntax beyond the request shape in the Identity document (`RetrieveUsersBy`: `query`, `start`, `length`).

## Free test access

None found on the pages read. Relativity's developer site describes no free sandbox; RelativityOne instances (including sandbox instances, which the authentication page mentions) belong to customers. A firm that is a customer can create the OAuth2 client in its own sandbox instance.

## Host support needed

None for the definition as built. Nice to have: an `X-Kepler-Referrer` header so Object Manager can tell this consumer apart under its rate limit.

## Vendor documents the tools were cut from

- https://platform.relativity.com/RelativityaiR/Content/OASFiles/Relativity.ObjectManager.Server.ObjectManager.V1.json (version V1)
- https://platform.relativity.com/RelativityaiR/Content/OASFiles/Relativity.Environment.Services.Interfaces.Environment.V1.json (version V1)
- https://platform.relativity.com/RelativityaiR/Content/OASFiles/Relativity.Identity.V1.json (version V1)
