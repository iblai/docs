# How to connect Splunk to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/splunk.md`](https://github.com/iblai/ontology/blob/main/docs/systems/splunk.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/splunk.png" alt="Splunk logo" width="56" height="56">

ibl.ai/ontology serves Splunk as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Splunk with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Splunk tile picked under Systems, beside the HTTP API form it fills: name `splunk`, a base URL of the shape `https://splunk.example.com:8089`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/splunk.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_current_user` | `GET /services/authentication/current-context?output_mode=json` | Returns the token's user, roles and capabilities; a check that the sign-in works. |
| `get_server_info` | `GET /services/server/info?output_mode=json` | Returns the Splunk instance's version, build, server name, roles and license state. |
| `list_indexes` | `GET /services/data/indexes?output_mode=json` | Lists the indexes the user may see, with each one's event count, size and earliest and latest event time. |
| `run_search` | `POST /services/search/jobs?exec_mode=oneshot&output_mode=json` | Runs an SPL search and returns its results in the same call (exec_mode=oneshot); search must start with search or a generating command, e.g. search index=main error \| stats count by host. |
| `create_search_job` | `POST /services/search/jobs?output_mode=json` | Starts an SPL search as a background job and returns its sid; poll get_search_job until dispatchState is DONE, then read get_job_results. For long or large searches. |
| `list_search_jobs` | `GET /services/search/jobs?output_mode=json` | Lists the current search jobs with their sid, search, state (dispatchState), progress and result counts. |
| `get_search_job` | `GET /services/search/jobs/{search_id}?output_mode=json` | Returns one search job's state (dispatchState: QUEUED, RUNNING, DONE, FAILED and others), progress, event and result counts and any messages. |
| `get_job_results` | `GET /services/search/v2/jobs/{search_id}/results?output_mode=json` | Returns a finished job's results, the table after every command in the search has run, a page at a time. |
| `get_job_events` | `GET /services/search/v2/jobs/{search_id}/events?output_mode=json` | Returns the raw events a job matched, before transforming commands, a page at a time. |
| `list_saved_searches` | `GET /services/saved/searches?output_mode=json` | Lists saved searches, reports and alerts with their SPL, schedule, alert conditions and actions. |
| `get_saved_search` | `GET /services/saved/searches/{name}?output_mode=json` | Returns one saved search, report or alert: its SPL, schedule, time range, alert conditions and actions. |
| `get_saved_search_history` | `GET /services/saved/searches/{name}/history?output_mode=json` | Lists the search jobs a saved search has run, each with its sid for get_job_results. |
| `list_fired_alerts` | `GET /services/alerts/fired_alerts?output_mode=json` | Lists the alerts that have fired, grouped by alert, with each one's count of triggered instances. |

In a deployment each tool's name starts with the system's, e.g. `splunk_get_current_user`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `splunk_get_current_user`

`GET /services/authentication/current-context?output_mode=json` · reads

Returns the token's user, roles and capabilities; a check that the sign-in works.

It takes no parameters.

### `splunk_get_server_info`

`GET /services/server/info?output_mode=json` · reads

Returns the Splunk instance's version, build, server name, roles and license state.

It takes no parameters.

### `splunk_list_indexes`

`GET /services/data/indexes?output_mode=json` · reads

Lists the indexes the user may see, with each one's event count, size and earliest and latest event time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `count` | query | no | Entries to return; 0 for all. |
| `offset` | query | no | The first entry to return, from 0. |
| `search` | query | no | Text an entry's fields must hold, e.g. name=web*. |

### `splunk_run_search`

`POST /services/search/jobs?exec_mode=oneshot&output_mode=json` · reads (a question sent as a POST, ticked as a read)

Runs an SPL search and returns its results in the same call (exec_mode=oneshot); search must start with search or a generating command, e.g. search index=main error | stats count by host.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search` | query | no | The SPL query, e.g. search index=web status>=500 \| stats count by uri. |
| `earliest_time` | query | no | The start, e.g. -24h, -7d@d or 2026-12-01T00:00:00. |
| `latest_time` | query | no | The end, e.g. now. |
| `body` | body | yes | The JSON body to send, as one object. |

### `splunk_create_search_job`

`POST /services/search/jobs?output_mode=json` · reads (a question sent as a POST, ticked as a read)

Starts an SPL search as a background job and returns its sid; poll get_search_job until dispatchState is DONE, then read get_job_results. For long or large searches.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search` | query | no | The SPL query, starting with search or a generating command. |
| `earliest_time` | query | no | The start, e.g. -24h. |
| `latest_time` | query | no | The end, e.g. now. |
| `max_count` | query | no | The most results the job keeps, 10000 by default. |
| `body` | body | yes | The JSON body to send, as one object. |

### `splunk_list_search_jobs`

`GET /services/search/jobs?output_mode=json` · reads

Lists the current search jobs with their sid, search, state (dispatchState), progress and result counts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `count` | query | no | Entries to return; 0 for all. |
| `offset` | query | no | The first entry to return, from 0. |
| `search` | query | no | Text an entry's fields must hold, e.g. name=web*. |
| `sort_key` | query | no | The field to sort by. |
| `sort_dir` | query | no | asc or desc. |

### `splunk_get_search_job`

`GET /services/search/jobs/{search_id}?output_mode=json` · reads

Returns one search job's state (dispatchState: QUEUED, RUNNING, DONE, FAILED and others), progress, event and result counts and any messages.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search_id` | path | yes | The search job's ID (sid), as run_search, create_search_job or list_search_jobs gives it. |

### `splunk_get_job_results`

`GET /services/search/v2/jobs/{search_id}/results?output_mode=json` · reads

Returns a finished job's results, the table after every command in the search has run, a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search_id` | path | yes | The search job's ID (sid), as run_search, create_search_job or list_search_jobs gives it. |
| `count` | query | no | Results to return, 100 by default; 0 for all. |
| `offset` | query | no | The first result, from 0. |
| `f` | query | no | A field to return. |

### `splunk_get_job_events`

`GET /services/search/v2/jobs/{search_id}/events?output_mode=json` · reads

Returns the raw events a job matched, before transforming commands, a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search_id` | path | yes | The search job's ID (sid), as run_search, create_search_job or list_search_jobs gives it. |
| `count` | query | no | Events to return, 100 by default. |
| `offset` | query | no | The first event, from 0. |
| `earliest_time` | query | no | Only events from this time. |
| `latest_time` | query | no | Only events before this time. |
| `f` | query | no | A field to return. |

### `splunk_list_saved_searches`

`GET /services/saved/searches?output_mode=json` · reads

Lists saved searches, reports and alerts with their SPL, schedule, alert conditions and actions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `count` | query | no | Entries to return; 0 for all. |
| `offset` | query | no | The first entry to return, from 0. |
| `search` | query | no | Text an entry's fields must hold, e.g. name=web*. |

### `splunk_get_saved_search`

`GET /services/saved/searches/{name}?output_mode=json` · reads

Returns one saved search, report or alert: its SPL, schedule, time range, alert conditions and actions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name` | path | yes | The saved search's name, as list_saved_searches gives it. |

### `splunk_get_saved_search_history`

`GET /services/saved/searches/{name}/history?output_mode=json` · reads

Lists the search jobs a saved search has run, each with its sid for get_job_results.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name` | path | yes | The saved search's name. |

### `splunk_list_fired_alerts`

`GET /services/alerts/fired_alerts?output_mode=json` · reads

Lists the alerts that have fired, grouped by alert, with each one's count of triggered instances.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `count` | query | no | Entries to return; 0 for all. |
| `offset` | query | no | The first entry to return, from 0. |
| `search` | query | no | Text an entry's fields must hold, e.g. name=web*. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: Your Splunk management address (port 8089; on Splunk Cloud Platform, https://<stack>.splunkcloud.com:8089 once REST access is allowed for your IPs) and an authentication token from Settings > Tokens, for a user whose role may search only the indexes the agent should read.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `SPLUNK_API_KEY`; the stored definition keeps only `Authorization: Bearer ${SPLUNK_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `splunk_get_current_user` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/splunk/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"splunk_get_current_user","arguments":{}}}'
```

The server makes `GET /services/authentication/current-context` on Splunk with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Splunk's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Splunk's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The management address**, port 8089: `https://splunk.example.com:8089` for Splunk Enterprise; on Splunk Cloud Platform `https://<stack>.splunkcloud.com:8089`, which answers only once REST API access has been enabled for the calling IP addresses (a Splunk Cloud administrative step; its exact current procedure was not read).
- **An authentication token.** In Splunk Web: **Settings > Tokens > New Token**, choose the user, an audience and an expiration, and copy the token (Cisco/Splunk support article: https://www.cisco.com/c/en/us/support/docs/observability/splunk-platform/splunk-cloud/3/SPLK048878-make-rest-api-calls-with-authentication-tokens-in.html ). Token authentication must be enabled and needs Splunk Enterprise 7.3 or later. The token's user should hold a role that may search only the indexes the agent should read. Reference: https://docs.splunk.com/Documentation/Splunk/9.4.1/Security/UseAuthTokens

## How sign-in works

One fixed header, which the host supports: `Authorization: Bearer <token>`. Splunk also takes `Authorization: Splunk <session key>` for session keys from a username/password login; the definition does not use that, since a session key expires and needs a password to renew. Using `Bearer` with a session key, or the reverse, answers 401 (Cisco troubleshooting article).

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Splunk** tile.
2. Enter the address, of the shape `https://splunk.example.com:8089` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "splunk",
    "baseUrl": "https://splunk.example.com:8089",
    "key": "${SPLUNK_KEY}"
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

## Connect Splunk to Claude, ChatGPT, Gemini, Copilot and Grok

Once Splunk's tools are in a deployed server (here named `splunk`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/splunk/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `splunk_get_current_user` and so on, only those in the toolsets the key reaches.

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

### How to connect Splunk to Claude

#### Claude Code

```bash
claude mcp add --transport http splunk https://ontology.school.edu/<platform>/splunk/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"splunk": {"type": "http", "url": "https://ontology.school.edu/<platform>/splunk/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Splunk` and the URL `https://ontology.school.edu/<platform>/splunk/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "splunk": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/splunk/mcp",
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
      "content": "Which tools do you have from Splunk?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/splunk/mcp",
      "name": "splunk",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "splunk"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Splunk to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Splunk today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Splunk?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "splunk",
      "server_url": "https://ontology.school.edu/<platform>/splunk/mcp",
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
[mcp_servers.splunk]
url = "https://ontology.school.edu/<platform>/splunk/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Splunk to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "splunk": {
      "httpUrl": "https://ontology.school.edu/<platform>/splunk/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" splunk https://ontology.school.edu/<platform>/splunk/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Splunk?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "splunk",
      "url": "https://ontology.school.edu/<platform>/splunk/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Splunk that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Splunk to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "splunk": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/splunk/mcp",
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
copilot mcp add --transport http splunk https://ontology.school.edu/<platform>/splunk/mcp \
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
    "splunk": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/splunk/mcp",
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
    "splunk": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/splunk/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Splunk`, a description and the URL `https://ontology.school.edu/<platform>/splunk/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Splunk to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Splunk?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/splunk/mcp",
      "server_label": "splunk",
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
    server_url="https://ontology.school.edu/<platform>/splunk/mcp",
    server_label="splunk",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http splunk https://ontology.school.edu/<platform>/splunk/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.splunk]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Splunk that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Splunk to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "splunk": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/splunk/mcp",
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
    "splunk": {
      "url": "https://ontology.school.edu/<platform>/splunk/mcp",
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

- **JSON output.** Splunk answers XML (Atom) unless told otherwise; every tool sends `output_mode=json` as a fixed value.
- **Running a search is a POST, and Splunk reads POST parameters as a form.** `run_search` (`exec_mode=oneshot`, results in the same call) and `create_search_job` (`exec_mode` left to its default, `normal`: returns a `sid`) post to `/services/search/jobs`. The host sends the agent's parameters (`search`, `earliest_time`, `latest_time`, `max_count`) and the fixed ones in the **query string**, and any body as JSON. Splunk's reference documents these as POST request parameters and shows them sent as form data (`curl -d search=...`). That splunkd reads them from the query string on a POST was **not verified**; see "Not verified" and "Host support needed".
- **The v2 export endpoint takes no GET.** `search/v2/jobs/export` is POST-only ("The GET operation is not available in the v2 iteration of this endpoint"), and the v1 `search/jobs/export` is deprecated, so the definition does not use export. `GET search/v2/jobs/{search_id}/results` does not take the `search` parameter either.
- **SPL.** A search must begin with `search` or a generating command (`| tstats …`, `| inputlookup …`); `earliest_time` and `latest_time` take relative times such as `-24h` or `-7d@d`.
- **Jobs.** For long searches: `create_search_job`, then `get_search_job` until `dispatchState` is `DONE`, then `get_job_results` (100 results by default; `count=0` for all) and `offset` to page.
- **Pagination and filtering** (`count`, `offset`, `search`, `sort_key`, `sort_dir`) are Splunk's common parameters for list endpoints ("Pagination and filtering parameters can be used with this method" on each list endpoint's reference).
- **Namespaces.** Saved searches are read through `/services/...`, which sees objects shared to the user; private objects in another user's or app's namespace sit under `/servicesNS/{user}/{app}/...`, not covered here.
- **Certificates.** Splunk Enterprise often serves 8089 with a self-signed certificate; the host's handling of that was not checked.

## What was verified and how

- **No OpenAPI document.** Every tool is an `extra` checked against Splunk's REST API reference:
  - Search endpoints (search/jobs GET and POST with `exec_mode` blocking|oneshot|normal and `max_count` default 10000, search/jobs/{search_id}, search/v2/jobs/{search_id}/results and /events with their parameters, saved/searches, saved/searches/{name}, saved/searches/{name}/history, alerts/fired_alerts, the v2 export note): https://help.splunk.com/en/splunk-cloud-platform/leverage-rest-apis/rest-api-reference/9.3.2411/search-endpoints/search-endpoint-descriptions
  - authentication/current-context (Access endpoints): https://help.splunk.com/en/splunk-cloud-platform/leverage-rest-apis/rest-api-reference/9.3.2411/access-endpoints/access-endpoint-descriptions
  - server/info and data/indexes in the endpoint list: https://help.splunk.com/en/splunk-enterprise/rest-api-reference/10.0/introduction/endpoints-reference-list and the introspection page https://help.splunk.com/en/splunk-enterprise/leverage-rest-apis/rest-api-reference/10.9/introspection-endpoints/introspection-endpoint-descriptions
- `node scripts/library.mjs splunk --check` passes.
- **No live read was made.** Splunk has no public instance; 0 of 13 tools were called.

## Not verified

- **Every tool against a running Splunk.** In particular, whether `run_search` and `create_search_job` work with their parameters in the query string of a POST rather than a form body. If splunkd ignores them, both tools fail and only the GET tools (reading existing jobs, saved searches and their history, indexes, fired alerts) are usable.
- That `GET /services/authentication/current-context` answers with a token (the reference shows its POST for session keys and lists GET for the current user).
- Splunk Cloud's steps to open port 8089.

## Free test access

Splunk Enterprise has a free trial download and Splunk Cloud Platform a free trial, both from https://www.splunk.com/en_us/download.html (needs a splunk.com account; terms not checked). The official `splunk/splunk` container image runs locally once its license is accepted; it was not run for this definition.

## Host support needed

**Form-encoded POST bodies** (`application/x-www-form-urlencoded`), so that `search`, `exec_mode` and the time range reach splunkd the way its reference sends them. Needed only if a live test shows splunkd ignores query-string parameters on POST.
