# How to connect IBM Maximo to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/ibm-maximo.md`](https://github.com/iblai/ontology/blob/main/docs/systems/ibm-maximo.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/ibm-maximo.png" alt="IBM Maximo logo" width="56" height="56">

ibl.ai/ontology serves IBM Maximo as 12 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read IBM Maximo with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The IBM Maximo tile picked under Systems, beside the HTTP API form it fills: name `ibm-maximo`, a base URL of the shape `https://main.manage.mas.example.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/ibm-maximo.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_current_user` | `GET /maximo/api/whoami` | Returns the profile of the user the API key belongs to; a check that the sign-in works. |
| `get_system_info` | `GET /maximo/api/systeminfo` | Returns system information for the deployed Maximo instance. |
| `list_object_structures` | `GET /maximo/api/apimeta` | Returns the metadata of every object structure the API may use, so the agent can see which ones this instance exposes. |
| `list_assets` | `GET /maximo/api/os/mxapiasset?lean=1` | Lists assets from the MXAPIASSET object structure, filtered, selected, sorted and paged by the oslc query parameters. |
| `get_asset` | `GET /maximo/api/os/mxapiasset/{restid}?lean=1` | Returns one asset by its REST id, the generated identifier at the end of the asset's href in list_assets. |
| `list_asset_open_work_orders` | `GET /maximo/api/os/mxapiasset/{restid}/openwo.mxapiwodetail?lean=1` | Lists the open work orders of one asset, through the asset's openwo relationship, as MXAPIWODETAIL records. |
| `list_work_orders` | `GET /maximo/api/os/mxapiwodetail?lean=1` | Lists work orders from the MXAPIWODETAIL object structure, filtered, selected, sorted and paged by the oslc query parameters, or by a time range on a date attribute. |
| `get_work_order` | `GET /maximo/api/os/mxapiwodetail/{restid}?lean=1` | Returns one work order by its REST id, the generated identifier at the end of the work order's href in list_work_orders. |
| `list_service_requests` | `GET /maximo/api/os/mxapisr?lean=1` | Lists service requests from the MXAPISR object structure, filtered, selected, sorted and paged by the oslc query parameters. |
| `get_service_request` | `GET /maximo/api/os/mxapisr/{restid}?lean=1` | Returns one service request by its REST id, the generated identifier at the end of its href in list_service_requests. |
| `list_operating_locations` | `GET /maximo/api/os/mxapioperloc?lean=1` | Lists operating locations from the MXAPIOPERLOC object structure, filtered, selected, sorted and paged by the oslc query parameters. |
| `create_service_request` | `POST /maximo/api/os/mxapisr?lean=1` | Creates a service request in the MXAPISR object structure. The body is a JSON object of its attributes, e.g. {"description": "Leak at pump 3", "siteid": "BEDFORD"}; the answer's location header holds the new record's URI. |

In a deployment each tool's name starts with the system's, e.g. `ibm_maximo_get_current_user`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `ibm_maximo_get_current_user`

`GET /maximo/api/whoami` · reads

Returns the profile of the user the API key belongs to; a check that the sign-in works.

It takes no parameters.

### `ibm_maximo_get_system_info`

`GET /maximo/api/systeminfo` · reads

Returns system information for the deployed Maximo instance.

It takes no parameters.

### `ibm_maximo_list_object_structures`

`GET /maximo/api/apimeta` · reads

Returns the metadata of every object structure the API may use, so the agent can see which ones this instance exposes.

It takes no parameters.

### `ibm_maximo_list_assets`

`GET /maximo/api/os/mxapiasset?lean=1` · reads

Lists assets from the MXAPIASSET object structure, filtered, selected, sorted and paged by the oslc query parameters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `oslc.where` | query | no | A filter, e.g. status="OPERATING" and siteid="BEDFORD". |
| `oslc.select` | query | no | Attributes to return, comma-separated, e.g. assetnum,description,status,location,siteid; related objects by dot, e.g. location.description. |
| `oslc.orderBy` | query | no | Attributes to sort by, each prefixed - (descending) or + (ascending, sent as %2B), e.g. -changedate. |
| `oslc.pageSize` | query | no | Records per page, e.g. 20; the answer's responseInfo carries nextPage and totalCount. |
| `savedQuery` | query | no | A saved query defined on the object structure, by name. |

### `ibm_maximo_get_asset`

`GET /maximo/api/os/mxapiasset/{restid}?lean=1` · reads

Returns one asset by its REST id, the generated identifier at the end of the asset's href in list_assets.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `restid` | path | yes | The REST id from the asset's href (the last path segment), not the asset number. |
| `oslc.select` | query | no | Attributes to return, e.g. * or assetnum,description,status,assetmeter{*}. |

### `ibm_maximo_list_asset_open_work_orders`

`GET /maximo/api/os/mxapiasset/{restid}/openwo.mxapiwodetail?lean=1` · reads

Lists the open work orders of one asset, through the asset's openwo relationship, as MXAPIWODETAIL records.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `restid` | path | yes | The asset's REST id from its href in list_assets. |
| `oslc.select` | query | no | Attributes to return, e.g. wonum,description,status,reportdate. |

### `ibm_maximo_list_work_orders`

`GET /maximo/api/os/mxapiwodetail?lean=1` · reads

Lists work orders from the MXAPIWODETAIL object structure, filtered, selected, sorted and paged by the oslc query parameters, or by a time range on a date attribute.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `oslc.where` | query | no | A filter, e.g. status="WAPPR" and siteid="BEDFORD" and assetnum="11430". |
| `oslc.select` | query | no | Attributes to return, comma-separated, e.g. wonum,description,status,assetnum,location,reportdate. |
| `oslc.orderBy` | query | no | Attributes to sort by, each prefixed - (descending) or + (ascending, sent as %2B), e.g. -reportdate. |
| `oslc.pageSize` | query | no | Records per page, e.g. 20. |
| `savedQuery` | query | no | A saved query defined on the object structure, by name. |
| `tlrange` | query | no | A time range back from now, e.g. -3M for three months; used with tlattribute. |
| `tlattribute` | query | no | The date attribute tlrange applies to, e.g. reportdate. |

### `ibm_maximo_get_work_order`

`GET /maximo/api/os/mxapiwodetail/{restid}?lean=1` · reads

Returns one work order by its REST id, the generated identifier at the end of the work order's href in list_work_orders.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `restid` | path | yes | The REST id from the work order's href (the last path segment), not the work order number. |
| `oslc.select` | query | no | Attributes to return, e.g. * for all. |

### `ibm_maximo_list_service_requests`

`GET /maximo/api/os/mxapisr?lean=1` · reads

Lists service requests from the MXAPISR object structure, filtered, selected, sorted and paged by the oslc query parameters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `oslc.where` | query | no | A filter, e.g. status="NEW". |
| `oslc.select` | query | no | Attributes to return, comma-separated, e.g. ticketid,description,status,reportdate. |
| `oslc.orderBy` | query | no | Attributes to sort by, each prefixed - (descending) or + (ascending, sent as %2B), e.g. -reportdate. |
| `oslc.pageSize` | query | no | Records per page, e.g. 20. |
| `savedQuery` | query | no | A saved query defined on the object structure, by name. |

### `ibm_maximo_get_service_request`

`GET /maximo/api/os/mxapisr/{restid}?lean=1` · reads

Returns one service request by its REST id, the generated identifier at the end of its href in list_service_requests.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `restid` | path | yes | The REST id from the service request's href (the last path segment). |
| `oslc.select` | query | no | Attributes to return, e.g. * for all. |

### `ibm_maximo_list_operating_locations`

`GET /maximo/api/os/mxapioperloc?lean=1` · reads

Lists operating locations from the MXAPIOPERLOC object structure, filtered, selected, sorted and paged by the oslc query parameters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `oslc.where` | query | no | A filter, e.g. siteid="BEDFORD" and status="OPERATING". |
| `oslc.select` | query | no | Attributes to return, comma-separated, e.g. location,description,type,status,siteid. |
| `oslc.orderBy` | query | no | Attributes to sort by, each prefixed - (descending) or + (ascending, sent as %2B), e.g. +location. |
| `oslc.pageSize` | query | no | Records per page, e.g. 20. |

### `ibm_maximo_create_service_request`

`POST /maximo/api/os/mxapisr?lean=1` · writes: left unticked when the tile fills the form

Creates a service request in the MXAPISR object structure. The body is a JSON object of its attributes, e.g. {"description": "Leak at pump 3", "siteid": "BEDFORD"}; the answer's location header holds the new record's URI.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `apikey: <key>`.

What to have ready: Your Maximo Manage address (the host before /maximo) and an API key made in Manage's API Keys application (Integration module) for a user whose security groups may read assets, work orders and service requests.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `apikey: `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `IBM_MAXIMO_API_KEY`; the stored definition keeps only `apikey: ${IBM_MAXIMO_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `ibm_maximo_get_current_user` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/ibm-maximo/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"ibm_maximo_get_current_user","arguments":{}}}'
```

The server makes `GET /maximo/api/whoami` on IBM Maximo with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<IBM Maximo's JSON answer, as text>"
      }
    ]
  }
}
```

The text is IBM Maximo's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The Manage address**: the host that serves `/maximo`, e.g. `https://main.manage.mas.example.com` on Maximo Application Suite (MAS) 8 or 9, or the host of a Maximo 7.6 server. The tools add `/maximo/api/...` themselves. The address format above is an illustration, not taken from an IBM page.
- **An API key** created in the Manage **API Keys** application under **Integration** (IBM: https://www.ibm.com/docs/SSLPL8_cd/com.ibm.mif.doc/gp_intfrmwk/c_api_keys_comp.html). A key acts as the user it was made for, so make it for an integration user whose security groups may read assets, work orders, service requests and locations, and create service requests if that tool is wanted.

## How sign-in works

- One fixed header, which the host supports: `apikey: <key>`. IBM says the key may go in an `apikey` request header or an `apikey` query parameter and recommends the header (https://ibm-maximo-dev.github.io/maximo-restapi-documentation/authentication/apikey, the Maximo REST API guide in IBM's `ibm-maximo-dev` GitHub organisation; and the IBM Docs page above).
- Calls go to the `/maximo/api` context, which takes the API key. IBM's guide names `/oslc` and `/api` as the two API roots and shows `x-public-uri: http://host:port/maximo/api`; without that header, hrefs in answers point at `/oslc` rather than `/api` (same apikey page). The host does not send `x-public-uri`, so hrefs in answers may name `/maximo/oslc/...`; the REST id at their end is what the get tools need, and it is the same under either root.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **IBM Maximo** tile.
2. Enter the address, of the shape `https://main.manage.mas.example.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "ibm-maximo",
    "baseUrl": "https://main.manage.mas.example.com",
    "key": "${IBM_MAXIMO_KEY}"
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

## Connect IBM Maximo to Claude, ChatGPT, Gemini, Copilot and Grok

Once IBM Maximo's tools are in a deployed server (here named `ibm-maximo`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/ibm-maximo/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `ibm_maximo_get_current_user` and so on, only those in the toolsets the key reaches.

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

### How to connect IBM Maximo to Claude

#### Claude Code

```bash
claude mcp add --transport http ibm-maximo https://ontology.school.edu/<platform>/ibm-maximo/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"ibm-maximo": {"type": "http", "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `IBM Maximo` and the URL `https://ontology.school.edu/<platform>/ibm-maximo/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "ibm-maximo": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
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
      "content": "Which tools do you have from IBM Maximo?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
      "name": "ibm-maximo",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "ibm-maximo"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect IBM Maximo to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect IBM Maximo today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from IBM Maximo?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "ibm_maximo",
      "server_url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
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
[mcp_servers.ibm_maximo]
url = "https://ontology.school.edu/<platform>/ibm-maximo/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect IBM Maximo to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ibm-maximo": {
      "httpUrl": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" ibm-maximo https://ontology.school.edu/<platform>/ibm-maximo/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from IBM Maximo?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "ibm_maximo",
      "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting IBM Maximo that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect IBM Maximo to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ibm-maximo": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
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
copilot mcp add --transport http ibm-maximo https://ontology.school.edu/<platform>/ibm-maximo/mcp \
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
    "ibm-maximo": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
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
    "ibm-maximo": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `IBM Maximo`, a description and the URL `https://ontology.school.edu/<platform>/ibm-maximo/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect IBM Maximo to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from IBM Maximo?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
      "server_label": "ibm_maximo",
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
    server_url="https://ontology.school.edu/<platform>/ibm-maximo/mcp",
    server_label="ibm_maximo",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http ibm-maximo https://ontology.school.edu/<platform>/ibm-maximo/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.ibm_maximo]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting IBM Maximo that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect IBM Maximo to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "ibm-maximo": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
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
    "ibm-maximo": {
      "url": "https://ontology.school.edu/<platform>/ibm-maximo/mcp",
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

- **No OpenAPI document is published.** Each Manage instance describes its own object structures (`GET /oslc/apimeta`, JSON schemas under `/oslc/jsonschemas/<os>`), so every tool is written by hand under `extra`.
- **REST id, not the record number.** A single record is read at `/os/<object structure>/{restid}`, where the REST id is a generated identifier, "not the Mbo's unique ID" (IBM guide, create and update page). Read it from the end of a record's `href` in a list answer. To find a record by its number, list with `oslc.where`, e.g. `wonum="1001"`.
- **`lean=1` is sent on every call** (a `fixed` value) as in every example of IBM's guide; it gives plain JSON property names without OSLC prefixes.
- **`oslc.orderBy` uses `+` and `-`**; IBM notes the `+` must be URL-encoded as `%2B` and calls forgetting that "a common mistake" (sort and paging page). Whether the gateway encodes a literal `+` was not checked; the note tells the agent to send `%2B`.
- **Paging.** `oslc.pageSize` caps records per page and the answer's `responseInfo` carries `nextPage`, `pagenum` and optionally `totalCount`. The next page is reached through the `nextPage` href, whose query parameter IBM's guide does not name; no page-number parameter is offered (see "Not verified"). Narrow with `oslc.where` instead. An administrator may cap page size with `mxe.oslc.maxpagesize`.
- **`create_service_request`** POSTs a JSON body to `/os/mxapisr`, IBM's documented create pattern for an object structure (POST to the collection; the new record's URI comes back in the `location` header; optional `properties` header, which the host does not send). The attribute names in the example (`description`, `siteid`) are standard Maximo ticket attributes but were not checked on an IBM page for MXAPISR.
- **Object structures used**: MXAPIASSET and MXAPIWODETAIL (IBM guide, selecting and filtering pages), MXAPISR (IBM Support, https://www.ibm.com/support/pages/node/6857315, which notes IBM was trimming its child objects in 8.11 to 8.12), MXAPIOPERLOC (IBM Docs, https://www.ibm.com/docs/SSLPL8_cd/com.ibm.mam.doc/datadictionary/c_monitor_to_manage_sync_locations.html). A customer may have customised or restricted any of them; `list_object_structures` shows what the instance exposes.
- No deletes, no status changes, no updates (`x-method-override: PATCH` would need a second header the definition does not send).

## What was verified and how

- **Paths, parameters and sign-in** were read on IBM's own pages:
  - Maximo REST API guide (IBM's `ibm-maximo-dev` GitHub organisation): https://ibm-maximo-dev.github.io/maximo-restapi-documentation/ , pages `authentication/apikey` (apikey header, `/api` context, `lean=1`), `apihome/apihome` (`whoami`, `apimeta`, `systeminfo` under `/oslc` or `/api`), `query/selecting` (`oslc.select`, `/os/mxapiasset/{rest id}/openwo.mxapiwodetail`), `query/filtering` (`oslc.where`, `tlrange`, `tlattribute` on `mxapiwodetail`), `query/sort_and_paging` (`oslc.orderBy`, `oslc.pageSize`, `stablepaging`), `crud/create_and_update` (POST create, location header, REST id).
  - IBM Docs, object structure query: https://www.ibm.com/docs/en/SSLPL8_cd/com.ibm.mbs.doc/autoscript/c_object_structure_query.html (a `GET /maximo/oslc/os/mxapiwodetail` with `oslc.select`, `oslc.pageSize` and `savedQuery`, as quoted in a search result; the page itself was not fetched).
  - IBM Docs, API keys application (above).
- `node scripts/library.mjs ibm-maximo --check` passes (it checks names and path shapes, not IBM).
- **No live call was made.** IBM runs no public Maximo instance, so not even an unauthenticated 401 could be recorded.

## Not verified

- Every tool's answer against a real Manage instance.
- That `/maximo/api/whoami`, `/maximo/api/systeminfo` and `/maximo/api/apimeta` answer under `/api` as they do under `/oslc` (IBM's page says both roots exist; the examples use `/oslc`).
- The next-page parameter (community posts show `pageno`; no IBM page read for this note names it).
- MXAPISR's attribute names for a create, and whether a site's MXAPISR allows creates by API.
- Whether the gateway encodes `+` in `oslc.orderBy`.

## Free test access

IBM's pages read for this note offer no free Maximo developer instance or sandbox. IBM markets a Maximo Application Suite trial from https://www.ibm.com/products/maximo ; whether it includes Manage with API Keys was not checked.

## Host support needed

1. **A second fixed header**, `x-public-uri: https://<host>/maximo/api`, so hrefs in answers point at the API-key context. Optional.
2. **`x-method-override: PATCH`** sent on a chosen POST, for updates (e.g. adding a work log or changing a work order's status). Not needed for the reads here, and left out on purpose.
