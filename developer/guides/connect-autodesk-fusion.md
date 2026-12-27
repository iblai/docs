# How to connect Autodesk Fusion to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/autodesk-fusion.md`](https://github.com/iblai/ontology/blob/main/docs/systems/autodesk-fusion.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/autodesk-fusion.png" alt="Autodesk Fusion logo" width="56" height="56">

ibl.ai/ontology serves Autodesk Fusion as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Autodesk Fusion with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Autodesk Fusion tile picked under Systems, beside the HTTP API form it fills: name `autodesk-fusion`, base URL `https://developer.api.autodesk.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/autodesk-fusion.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_hubs` | `GET /project/v1/hubs` | Lists the hubs the signed-in user can reach: Fusion team hubs, personal hubs and BIM 360 or Forma accounts, with each hub's ID. |
| `get_hub` | `GET /project/v1/hubs/{hub_id}` | Returns one hub by its ID, with its name and type. |
| `list_projects` | `GET /project/v1/hubs/{hub_id}/projects` | Lists the projects in a hub that the user can reach. |
| `get_project` | `GET /project/v1/hubs/{hub_id}/projects/{project_id}` | Returns one project of a hub, with links to its root folder. |
| `list_top_folders` | `GET /project/v1/hubs/{hub_id}/projects/{project_id}/topFolders` | Lists the top-level folders of a project that the user can reach; the starting point for browsing its files. |
| `get_folder` | `GET /data/v1/projects/{project_id}/folders/{folder_id}` | Returns one folder of a project by its ID. |
| `list_folder_contents` | `GET /data/v1/projects/{project_id}/folders/{folder_id}/contents` | Lists the items (designs and files) and subfolders directly inside a folder. |
| `search_folder` | `GET /data/v1/projects/{project_id}/folders/{folder_id}/search` | Lists the tip versions of the items in a folder and all its subfolders. |
| `get_item` | `GET /data/v1/projects/{project_id}/items/{item_id}` | Returns one item (a design or file) by its ID, with its tip version. |
| `get_item_tip` | `GET /data/v1/projects/{project_id}/items/{item_id}/tip` | Returns the latest (tip) version of an item. |
| `list_item_versions` | `GET /data/v1/projects/{project_id}/items/{item_id}/versions` | Lists every version of an item, with who saved each and when. |
| `get_version` | `GET /data/v1/projects/{project_id}/versions/{version_id}` | Returns one version of an item by its version ID (URL-encoded). |
| `list_item_refs` | `GET /data/v1/projects/{project_id}/items/{item_id}/refs` | Lists the resources an item is related to, such as the designs a Fusion assembly references. |

In a deployment each tool's name starts with the system's, e.g. `autodesk_fusion_list_hubs`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `autodesk_fusion_list_hubs`

`GET /project/v1/hubs` · reads

Lists the hubs the signed-in user can reach: Fusion team hubs, personal hubs and BIM 360 or Forma accounts, with each hub's ID.

It takes no parameters.

### `autodesk_fusion_get_hub`

`GET /project/v1/hubs/{hub_id}` · reads

Returns one hub by its ID, with its name and type.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `hub_id` | path | yes | The unique identifier of a hub. |

### `autodesk_fusion_list_projects`

`GET /project/v1/hubs/{hub_id}/projects` · reads

Lists the projects in a hub that the user can reach.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `hub_id` | path | yes | The unique identifier of a hub. |

### `autodesk_fusion_get_project`

`GET /project/v1/hubs/{hub_id}/projects/{project_id}` · reads

Returns one project of a hub, with links to its root folder.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `hub_id` | path | yes | The unique identifier of a hub. |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |

### `autodesk_fusion_list_top_folders`

`GET /project/v1/hubs/{hub_id}/projects/{project_id}/topFolders` · reads

Lists the top-level folders of a project that the user can reach; the starting point for browsing its files.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `hub_id` | path | yes | The unique identifier of a hub. |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `excludeDeleted` | query | no | Specifies whether deleted folders are excluded from the response for BIM 360 Docs and Forma Data Management projects, when user context is provided. - ``true``: Response excludes deleted folders. - ``false``: (Default) Response will not exclude deleted folders. |
| `projectFilesOnly` | query | no | Specifies whether only the Project Files folder and its subfolders are returned for BIM 360 Docs and Forma Data Management projects, when user context is provided. - ``true``: Response will be restricted to folder and subfolders containing project files. - ``false``: (Default) Response will include  |

### `autodesk_fusion_get_folder`

`GET /data/v1/projects/{project_id}/folders/{folder_id}` · reads

Returns one folder of a project by its ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `folder_id` | path | yes | The unique identifier of a folder. |

### `autodesk_fusion_list_folder_contents`

`GET /data/v1/projects/{project_id}/folders/{folder_id}/contents` · reads

Lists the items (designs and files) and subfolders directly inside a folder.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `folder_id` | path | yes | The unique identifier of a folder. |
| `includeHidden` | query | no | ``true``: Response will contain items and folders that were deleted from BIM 360 Docs projects. ``false``: (Default): Response will not contain items and folders that were deleted from BIM 360 Docs projects. To return only items and folders that were deleted from BIM 360 Docs projects, see the docum |

### `autodesk_fusion_search_folder`

`GET /data/v1/projects/{project_id}/folders/{folder_id}/search` · reads

Lists the tip versions of the items in a folder and all its subfolders.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `folder_id` | path | yes | The unique identifier of a folder. |

### `autodesk_fusion_get_item`

`GET /data/v1/projects/{project_id}/items/{item_id}` · reads

Returns one item (a design or file) by its ID, with its tip version.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `item_id` | path | yes | The unique identifier of an item. |
| `includePathInProject` | query | no | Specify whether to return ``pathInProject`` attribute in response for BIM 360 Docs projects. ``pathInProject`` is the relative path of the item starting from project’s root folder. - ``true``: Response will include the ``pathInProject`` attribute for BIM 360 Docs projects. - ``false``: (Default) Res |

### `autodesk_fusion_get_item_tip`

`GET /data/v1/projects/{project_id}/items/{item_id}/tip` · reads

Returns the latest (tip) version of an item.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `item_id` | path | yes | The unique identifier of an item. |

### `autodesk_fusion_list_item_versions`

`GET /data/v1/projects/{project_id}/items/{item_id}/versions` · reads

Lists every version of an item, with who saved each and when.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `item_id` | path | yes | The unique identifier of an item. |

### `autodesk_fusion_get_version`

`GET /data/v1/projects/{project_id}/versions/{version_id}` · reads

Returns one version of an item by its version ID (URL-encoded).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `version_id` | path | yes | The URL encoded unique identifier of a version. |

### `autodesk_fusion_list_item_refs`

`GET /data/v1/projects/{project_id}/items/{item_id}/refs` · reads

Lists the resources an item is related to, such as the designs a Fusion assembly references.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_id` | path | yes | The unique identifier of a project. For BIM 360 or Forma Project IDs, prefix them with ``b.`` to convert them to a Data Management Project ID. For example, a BIM 360 or Forma Project ID of ``c8b0c73d-3ae9`` translates to a Data Management Project ID of ``b.c8b0c73d-3ae9``. |
| `item_id` | path | yes | The unique identifier of an item. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `https://developer.api.autodesk.com/authentication/v2/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: The client ID and secret of a Traditional Web App you create at aps.autodesk.com (My Applications) with the Data Management API, and a refresh token from signing a Fusion user in to it once with the data:read scope.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `https://developer.api.autodesk.com/authentication/v2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `AUTODESK_FUSION_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `data:read`.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `AUTODESK_FUSION_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `autodesk_fusion_list_hubs` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/autodesk-fusion/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"autodesk_fusion_list_hubs","arguments":{}}}'
```

The server makes `GET /project/v1/hubs` on Autodesk Fusion with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Autodesk Fusion's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Autodesk Fusion's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An APS application**: at https://aps.autodesk.com, **My Applications**, create a **Traditional Web App** with the Data Management API, set a callback URL, and copy its **client ID** and **client secret**.
- **A refresh token** for a Fusion user who can see the hubs and projects the agent should read: sign that user in to the app once through APS's authorization-code flow (`/authentication/v2/authorize`, then `/authentication/v2/token` with `grant_type=authorization_code`) asking for the `data:read` scope, and paste the refresh token from the answer. The host keeps the newest refresh token APS returns.
- Why a user's sign-in: APS's Data Management developer guide says that for Fusion Team, BIM 360 Team and A360 Personal hubs "end users need to provide a 3-legged OAuth token"; only BIM 360 Docs takes a 2-legged (client credentials) token (https://aps.autodesk.com/en/docs/data/v2/developers_guide/basics/). Fusion data is therefore read as that user, with that user's access.

## How sign-in works

- **OAuth 2.0 refresh token grant**, which the host supports: `POST https://developer.api.autodesk.com/authentication/v2/token` with `grant_type=refresh_token`, the refresh token and `scope=data:read`, the client ID and secret in a **Basic** header, as APS asks of Traditional Web Apps and server-to-server apps ("should use the Authorization header with Basic Authentication for this operation"). Source: Autodesk's own OpenAPI document for authentication, https://raw.githubusercontent.com/autodesk-platform-services/aps-sdk-openapi/main/authentication/authentication.yaml , `/authentication/v2/token`.
- Each answer carries a new refresh token (the document's `refresh-token-grant` example returns both), which the host writes back.
- **Lifetimes**: access tokens last 60 minutes and **refresh tokens 15 days** (same document, `/authentication/v2/authorize`). If no call is made for 15 days, the refresh token lapses and the customer must sign the user in again.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Autodesk Fusion** tile.
2. Enter the address (`https://developer.api.autodesk.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "autodesk-fusion",
    "clientId": "…",
    "clientSecret": "${AUTODESK_FUSION_SECRET}",
    "refreshToken": "${AUTODESK_FUSION_REFRESH_TOKEN}"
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

## Connect Autodesk Fusion to Claude, ChatGPT, Gemini, Copilot and Grok

Once Autodesk Fusion's tools are in a deployed server (here named `autodesk-fusion`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/autodesk-fusion/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `autodesk_fusion_list_hubs` and so on, only those in the toolsets the key reaches.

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

### How to connect Autodesk Fusion to Claude

#### Claude Code

```bash
claude mcp add --transport http autodesk-fusion https://ontology.school.edu/<platform>/autodesk-fusion/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"autodesk-fusion": {"type": "http", "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Autodesk Fusion` and the URL `https://ontology.school.edu/<platform>/autodesk-fusion/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "autodesk-fusion": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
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
      "content": "Which tools do you have from Autodesk Fusion?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
      "name": "autodesk-fusion",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "autodesk-fusion"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Autodesk Fusion to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Autodesk Fusion today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Autodesk Fusion?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "autodesk_fusion",
      "server_url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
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
[mcp_servers.autodesk_fusion]
url = "https://ontology.school.edu/<platform>/autodesk-fusion/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Autodesk Fusion to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "autodesk-fusion": {
      "httpUrl": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" autodesk-fusion https://ontology.school.edu/<platform>/autodesk-fusion/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Autodesk Fusion?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "autodesk_fusion",
      "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Autodesk Fusion that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Autodesk Fusion to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "autodesk-fusion": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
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
copilot mcp add --transport http autodesk-fusion https://ontology.school.edu/<platform>/autodesk-fusion/mcp \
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
    "autodesk-fusion": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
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
    "autodesk-fusion": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Autodesk Fusion`, a description and the URL `https://ontology.school.edu/<platform>/autodesk-fusion/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Autodesk Fusion to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Autodesk Fusion?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
      "server_label": "autodesk_fusion",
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
    server_url="https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
    server_label="autodesk_fusion",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http autodesk-fusion https://ontology.school.edu/<platform>/autodesk-fusion/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.autodesk_fusion]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Autodesk Fusion that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Autodesk Fusion to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "autodesk-fusion": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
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
    "autodesk-fusion": {
      "url": "https://ontology.school.edu/<platform>/autodesk-fusion/mcp",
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

- **Filters and paging are dropped.** The Data Management document's filters and paging are `filter[...]` and `page[number]` / `page[limit]` query parameters; the host's parameter-name rule rejects `[]`, so no tool takes them. Lists return APS's default page; the answer's `links.next` names the next page, which the agent cannot follow.
- **IDs are URNs** such as `urn:adsk.wipprod:fs.folder:co.abc` and version IDs with `?version=3`; APS says version IDs must be URL-encoded in the path.
- **Hub IDs**: Fusion team hubs start `a.`; BIM 360 and Forma accounts start `b.` (`list_hubs` description in the document).
- **Read-only.** No creates (folders, items, versions, custom relationships) were picked.
- **Manufacturing Data Model API** (the GraphQL API with Fusion's bill of materials and properties) was left out: v3's endpoint is `POST https://developer.api.autodesk.com/mfg/v3/graphql/public`, it needs a 3-legged token with the scopes `data:create data:read data:write data:search`, and it takes mutations as well as queries (https://aps.autodesk.com/en/docs/mfgdataapi/v3/reference/graphqlendpoint). A tool for it could not be kept to reads, and v3 works only for hubs with collaborative editing (`hubDataVersion` 2.0.0; https://aps.autodesk.com/en/docs/mfgdataapi/v3/developers_guide/overview/).
- **Regions**: the MFG API takes a `region` header for India and Germany; the Data Management API in this definition was not checked for regional hosts.

## What was verified and how

- **Source**: all 13 tools are cut from Autodesk's own OpenAPI 3 document for Data Management in its `autodesk-platform-services` GitHub organisation, https://raw.githubusercontent.com/autodesk-platform-services/aps-sdk-openapi/main/datamanagement/datamanagement.yaml (info.version 1.0); each `says` follows that operation's summary and description. Each operation is marked `2-legged` or `3-legged` with `data:read` in the document.
- **Sign-in** from Autodesk's authentication OpenAPI document and the Data Management developer guide above.
- `node scripts/library.mjs autodesk-fusion --check` passes.
- **Live, without a token** (2026-12-26): `GET https://developer.api.autodesk.com/project/v1/hubs` and `GET .../data/v1/projects/x/folders/y/contents` answered **401** with `{"developerMessage":"Token is not provided in the request.","errorCode":"AUTH-010"}`, confirming the host and that the paths need a token. 0 of 13 tools returned data.

## Not verified

- Any tool's answer with a real token.
- Whether APS accepts `scope` on a refresh (the document lists `scope` among the token request's fields; if APS refuses it, clear the scope in the form).
- Whether APS rotates refresh tokens on every refresh (the examples return a new one each time).
- Which of these GET calls count as paid under APS's current pricing: search results quote APS saying folder details and folder contents are among a few metered GET endpoints (https://aps.autodesk.com/node/3881, not opened).

## Free test access

APS has a **Free tier** "for experimentation and creating proofs of concept", for non-commercial use, per APS blog posts seen in search results (https://aps.autodesk.com/node/3636, https://aps.autodesk.com/blog/aps-business-model-evolution); not opened. Creating an app needs an Autodesk account at https://aps.autodesk.com. Fusion itself has a free personal-use licence on Autodesk's site (not checked on a page for this note). The owner would sign up for an Autodesk account, create an app, sign in once as a Fusion user and copy the refresh token.

## Host support needed

1. **Query names ending in `[]`** (`filter[type]`, `filter[extension.type]`, `page[number]`, `page[limit]`), for filtering and paging folder contents.
2. Nothing else for these reads.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/autodesk-platform-services/aps-sdk-openapi/main/datamanagement/datamanagement.yaml (version 1.0)
