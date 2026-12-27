# How to connect PTC Windchill to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/ptc-windchill.md`](https://github.com/iblai/ontology/blob/main/docs/systems/ptc-windchill.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/ptc-windchill.png" alt="PTC Windchill logo" width="56" height="56">

ibl.ai/ontology serves PTC Windchill as 8 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read PTC Windchill with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The PTC Windchill tile picked under Systems, beside the HTTP API form it fills: name `ptc-windchill`, a base URL of the shape `https://windchill.example.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/ptc-windchill.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_parts` | `GET /Windchill/servlet/odata/ProdMgmt/Parts` | Lists parts (WTPart versions) from the Product Management domain, filtered, selected and sorted by OData query options; a part's BOM lines come with $expand=Uses. |
| `list_documents` | `GET /Windchill/servlet/odata/DocMgmt/Documents` | Lists documents (WTDocument versions) from the Document Management domain, filtered, selected and sorted by OData query options. |
| `list_cad_documents` | `GET /Windchill/servlet/odata/CADDocumentMgmt/CADDocuments` | Lists CAD documents (EPMDocument versions) from the CAD Document Management domain, filtered, selected and sorted by OData query options. |
| `list_change_notices` | `GET /Windchill/servlet/odata/ChangeMgmt/ChangeNotices` | Lists change notices, the work authorizations that carry out an approved change, filtered, selected and sorted by OData query options. |
| `list_change_requests` | `GET /Windchill/servlet/odata/ChangeMgmt/ChangeRequests` | Lists change requests, filtered, selected and sorted by OData query options. |
| `list_problem_reports` | `GET /Windchill/servlet/odata/ChangeMgmt/ProblemReports` | Lists problem reports, filtered, selected and sorted by OData query options. |
| `list_containers` | `GET /Windchill/servlet/odata/DataAdmin/Containers` | Lists the containers (organizations, products, libraries and projects) the user can see, filtered, selected and sorted by OData query options. |
| `list_users` | `GET /Windchill/servlet/odata/PrincipalMgmt/Users` | Lists Windchill users from the Principal Management domain, filtered and selected by OData query options. |

In a deployment each tool's name starts with the system's, e.g. `ptc_windchill_list_parts`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `ptc_windchill_list_parts`

`GET /Windchill/servlet/odata/ProdMgmt/Parts` · reads

Lists parts (WTPart versions) from the Product Management domain, filtered, selected and sorted by OData query options; a part's BOM lines come with $expand=Uses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. Number eq '0000012345' or startswith(Number,'00'); startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Number,Name,View. |
| `$expand` | query | no | Navigation properties to include, e.g. Uses($select=Quantity) on a part. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |
| `ptc.search.latestversion` | query | no | true to return only the latest version of each part. |

### `ptc_windchill_list_documents`

`GET /Windchill/servlet/odata/DocMgmt/Documents` · reads

Lists documents (WTDocument versions) from the Document Management domain, filtered, selected and sorted by OData query options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. startswith(Number,'DOC') and CreatedBy eq 'Demo, User'; startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Number,Name. |
| `$expand` | query | no | Navigation properties to include, as listed in the domain's EDM at /Windchill/servlet/odata/<domain>/$metadata. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |

### `ptc_windchill_list_cad_documents`

`GET /Windchill/servlet/odata/CADDocumentMgmt/CADDocuments` · reads

Lists CAD documents (EPMDocument versions) from the CAD Document Management domain, filtered, selected and sorted by OData query options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. startswith(Number,'PUMP'); startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Number,Name. |
| `$expand` | query | no | Navigation properties to include, as listed in the domain's EDM at /Windchill/servlet/odata/<domain>/$metadata. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |

### `ptc_windchill_list_change_notices`

`GET /Windchill/servlet/odata/ChangeMgmt/ChangeNotices` · reads

Lists change notices, the work authorizations that carry out an approved change, filtered, selected and sorted by OData query options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. ID eq 'OR:wt.change2.WTChangeOrder2:234109'; startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Number,Name. |
| `$expand` | query | no | Navigation properties to include, as listed in the domain's EDM at /Windchill/servlet/odata/<domain>/$metadata. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |

### `ptc_windchill_list_change_requests`

`GET /Windchill/servlet/odata/ChangeMgmt/ChangeRequests` · reads

Lists change requests, filtered, selected and sorted by OData query options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. CreatedBy eq 'Demo, User'; startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Number,Name. |
| `$expand` | query | no | Navigation properties to include, as listed in the domain's EDM at /Windchill/servlet/odata/<domain>/$metadata. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |

### `ptc_windchill_list_problem_reports`

`GET /Windchill/servlet/odata/ChangeMgmt/ProblemReports` · reads

Lists problem reports, filtered, selected and sorted by OData query options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. CreatedBy eq 'Demo, User'; startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Number,Name. |
| `$expand` | query | no | Navigation properties to include, as listed in the domain's EDM at /Windchill/servlet/odata/<domain>/$metadata. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |

### `ptc_windchill_list_containers`

`GET /Windchill/servlet/odata/DataAdmin/Containers` · reads

Lists the containers (organizations, products, libraries and projects) the user can see, filtered, selected and sorted by OData query options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. Name eq 'Drive System'; startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Name. |
| `$expand` | query | no | Navigation properties to include, as listed in the domain's EDM at /Windchill/servlet/odata/<domain>/$metadata. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |

### `ptc_windchill_list_users`

`GET /Windchill/servlet/odata/PrincipalMgmt/Users` · reads

Lists Windchill users from the Principal Management domain, filtered and selected by OData query options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. ID eq 'OR:wt.org.WTUser:11'; startswith, endswith and contains work on text properties (not on ID). |
| `$select` | query | no | Properties to return, comma-separated, e.g. ID,Name. |
| `$expand` | query | no | Navigation properties to include, as listed in the domain's EDM at /Windchill/servlet/odata/<domain>/$metadata. |
| `$orderby` | query | no | A property to sort by, with desc for descending, e.g. Name or Name desc. |
| `$top` | query | no | How many to return; keep it small, e.g. 25. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$count` | query | no | true to include the total count. |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: Your Windchill server's address (the host before /Windchill), with Windchill REST Services installed, and the base64 of user:password for a Windchill user with read access to the products and libraries the agent should see.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `PTC_WINDCHILL_API_KEY`; the stored definition keeps only `Authorization: Basic ${PTC_WINDCHILL_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `ptc_windchill_list_parts` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/ptc-windchill/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"ptc_windchill_list_parts","arguments":{}}}'
```

The server makes `GET /Windchill/servlet/odata/ProdMgmt/Parts` on PTC Windchill with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<PTC Windchill's JSON answer, as text>"
      }
    ]
  }
}
```

The text is PTC Windchill's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The Windchill server's address**, the host that serves `/Windchill`, e.g. `https://windchill.example.com`. The tools add `/Windchill/servlet/odata/<domain>/...`. **Windchill REST Services** (WRS) must be installed; it ships with Windchill 12 and 13 (the help pages used here are in the Windchill 12.0.2 and 13 Help Centers).
- **A Windchill user** with read access to the products, libraries and change objects the agent should see, ideally a dedicated integration user, and the **base64 of `user:password`** for it, which goes in the host's key field. Windchill's own access control limits what the user, and so the agent, can read.

## How sign-in works

- **HTTP Basic**, one fixed header, which the host supports: `Authorization: Basic base64(user:password)`. Windchill's web server normally challenges with Basic for `/Windchill` paths; that is a site's own configuration (PTC's knowledge article CS409604, "applying basic authentication" for the Windchill REST API in 12.0 to 13.0, https://www.ptc.com/en/support/article/CS409604, was seen in a search result and not opened).
- Some sites front Windchill with single sign-on (e.g. PingFederate); PTC documents an OAuth 2.0 authorization-code set-up for WRS (https://support.ptc.com/help/windchill_rest_services/r2.2/en/windchill_rest_services/oauth_for_wrs.html, scope example `WINDCHILL_READ`). A site that offers no Basic sign-in would need that, which means a refresh token from a first browser sign-in; not set up here.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **PTC Windchill** tile.
2. Enter the address, of the shape `https://windchill.example.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "ptc-windchill",
    "baseUrl": "https://windchill.example.com",
    "key": "${PTC_WINDCHILL_KEY}"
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

## Connect PTC Windchill to Claude, ChatGPT, Gemini, Copilot and Grok

Once PTC Windchill's tools are in a deployed server (here named `ptc-windchill`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/ptc-windchill/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `ptc_windchill_list_parts` and so on, only those in the toolsets the key reaches.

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

### How to connect PTC Windchill to Claude

#### Claude Code

```bash
claude mcp add --transport http ptc-windchill https://ontology.school.edu/<platform>/ptc-windchill/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"ptc-windchill": {"type": "http", "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `PTC Windchill` and the URL `https://ontology.school.edu/<platform>/ptc-windchill/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "ptc-windchill": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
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
      "content": "Which tools do you have from PTC Windchill?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
      "name": "ptc-windchill",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "ptc-windchill"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect PTC Windchill to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect PTC Windchill today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PTC Windchill?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "ptc_windchill",
      "server_url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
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
[mcp_servers.ptc_windchill]
url = "https://ontology.school.edu/<platform>/ptc-windchill/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect PTC Windchill to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ptc-windchill": {
      "httpUrl": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" ptc-windchill https://ontology.school.edu/<platform>/ptc-windchill/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PTC Windchill?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "ptc_windchill",
      "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting PTC Windchill that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect PTC Windchill to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ptc-windchill": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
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
copilot mcp add --transport http ptc-windchill https://ontology.school.edu/<platform>/ptc-windchill/mcp \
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
    "ptc-windchill": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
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
    "ptc-windchill": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `PTC Windchill`, a description and the URL `https://ontology.school.edu/<platform>/ptc-windchill/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect PTC Windchill to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PTC Windchill?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
      "server_label": "ptc_windchill",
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
    server_url="https://ontology.school.edu/<platform>/ptc-windchill/mcp",
    server_label="ptc_windchill",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http ptc-windchill https://ontology.school.edu/<platform>/ptc-windchill/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.ptc_windchill]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting PTC Windchill that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect PTC Windchill to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "ptc-windchill": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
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
    "ptc-windchill": {
      "url": "https://ontology.school.edu/<platform>/ptc-windchill/mcp",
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

- **Collections only, no single-record reads by key.** Windchill reads one record as `Parts('OR:wt.part.WTPart:112022')`, a path segment with parentheses and quotes that a tool's path cannot carry. Read one record with `$filter=ID eq 'OR:wt.part.WTPart:112022'` instead, which PTC documents (OData query parameter examples). The same goes for functions and actions on an entity, such as `PTC.ProdMgmt.GetPartStructure` (a multi-level BOM) and navigations like `Parts('…')/Uses`.
- **One level of BOM** is reachable with `list_parts` and `$filter=ID eq '…'&$expand=Uses` (PTC example: `ProdMgmt/Parts?$expand=Uses($select=Quantity,TraceCode;$filter= Quantity gt 1)`).
- **Filtering** supports eq, ne, gt, lt, ge, le, and, or, not, `startswith`, `endswith`, `contains` (not on `ID`), on String, Int, Boolean, DateTimeOffset and floating types; some properties are not filterable (listed per entity set in the domain's EDM, e.g. `VersionID`, `ChangeStatus`, `CabinetName` on Parts). Wildcard `*` in `eq` needs a `PTC-WildcardSearch: true` header, which the host does not send.
- **`ptc.search.latestversion=true`** on `list_parts` returns only latest versions (PTC example).
- **Read-only.** Every create, update or delete in WRS needs a `CSRF_NONCE` header holding a value fetched first from `GET /Windchill/servlet/odata/PTC/GetCSRFToken()` (https://support.ptc.com/help/windchill/r13.1.2.0/en/Windchill_Help_Center/WCRESTFramework/WCCG_RESTAccessExamplesFetchNONCE.html). The host cannot fetch and send it, so no writes are offered. Several reads in WRS (for example GetPartStructure) are also POSTs on an entity key and are left out for the key reason above.
- **Domain versions.** Paths without a version use the domain's default version. PTC notes that WRS domain API versions 1 to 5 are deprecated from WRS 2.6 and versions 6 and 7 are deprecated from Windchill 13.1.0.0 (from a search-result summary of PTC's change management domain page, not confirmed on the page).
- **Example property names** in the notes beyond `ID`, `Number`, `Name`, `View` and `CreatedBy` were not confirmed; each domain's EDM, `/Windchill/servlet/odata/<domain>/$metadata`, lists them (a `$metadata` path segment cannot be a tool).

## What was verified and how

Every path was read on PTC's Windchill Help Center (support.ptc.com), fetched as plain HTML:

- `ProdMgmt/Parts` with `$filter`: https://support.ptc.com/help/windchill/r13.1.2.0/en/Windchill_Help_Center/WCRESTFramework/WCCG_RESTAccessExamplesQueryFilter.html and the OData query parameter examples, https://support.ptc.com/help/windchill/r13.0.1.0/en/Windchill_Help_Center/WCRESTFramework/examples_WCCG_RESTAPIsSupportedQueryOptions.html (also `PrincipalMgmt/Users`, `ptc.search.latestversion`, `$expand=Uses`, `$orderby`, `$top`).
- OData options supported: https://support.ptc.com/help/windchill/r13.0.1.0/en/Windchill_Help_Center/WCRESTFramework/WCCG_RESTAPIsSupportedQueryOptions.html .
- `DataAdmin/Containers` with `$filter`, `$select`, `$orderby`, `$top`, `$skip`, `$count`: `.../WCRESTFramework/WCCG_RESTAccessExamples_dataadmin_QueryFilter.html` (13.1.2.0).
- `ChangeMgmt/ChangeNotices`: https://support.ptc.com/help/wnc/r12.0.2.0/en/Windchill_Help_Center/wccg_restapiaccessexamplesgetchangenotice.html ; `ChangeMgmt/ProblemReports` and `ChangeMgmt/ChangeRequests`: `.../WCRESTFramework/changemanagement_domain_actions.html` (13.1.2.0); entities in `.../WCRESTFramework/changemgmtdomain.html`.
- `DocMgmt/Documents`: `.../WCRESTFramework/WCCG_RESTAccessExamplesCheckoutaDocument.html` and `docmgmtdomain.html` (13.1.2.0).
- `CADDocumentMgmt/CADDocuments`: `.../WCRESTFramework/wccg_restapisaccessPTCCADDocumentMgmtdomainfunction.html` (13.1.2.0; the page shows the entity set in function paths, not a plain list call).
- `node scripts/library.mjs ptc-windchill --check` passes.
- **No live call was made.** Windchill runs on the customer's server and PTC offers no public instance.

## Not verified

- Any answer from a real Windchill server.
- That `CADDocumentMgmt/CADDocuments` answers a plain GET as a collection (only its function paths were seen).
- How a site's web server is set up for Basic sign-in.

## Free test access

None found on the PTC pages read. Windchill is licensed software run by the customer or by PTC (Windchill+); the owner would need access to a customer's or partner's system.

## Host support needed

1. **A token fetched before a write and sent as a header** (`CSRF_NONCE`, from `GET /Windchill/servlet/odata/PTC/GetCSRFToken()`), for any create or update.
2. **Path values with OData key syntax**, `Parts('{id}')`, for single-record reads, navigations (`/Uses`, `/UsedBy`, `/Alternates`) and bound functions such as `PTC.ProdMgmt.GetPartStructure`.
3. Optional: a second fixed header `PTC-WildcardSearch: true` for wildcard name searches.
