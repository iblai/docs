# How to connect Snowflake to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/snowflake.md`](https://github.com/iblai/ontology/blob/main/docs/systems/snowflake.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/snowflake.png" alt="Snowflake logo" width="56" height="56">

ibl.ai/ontology serves Snowflake as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Snowflake with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Snowflake tile picked under Systems, beside the HTTP API form it fills: name `snowflake`, a base URL of the shape `https://myorg-myaccount.snowflakecomputing.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/snowflake.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `run_sql` | `POST /api/v2/statements` | Runs a SQL statement and returns the first partition of its result, or a statementHandle to poll if it takes longer than about 45 seconds or async is true. Body: {"statement": "SELECT … LIMIT 100", "warehouse", "database", "schema", "role", "timeout": 60, "bindings": {"1": {"type": "TEXT", "value": "…"}}}. |
| `get_statement` | `GET /api/v2/statements/{statementHandle}` | Returns a statement’s status and, once it has finished, one partition of its result; partition picks a later one. |
| `cancel_statement` | `POST /api/v2/statements/{statementHandle}/cancel` | Cancels a running statement. |
| `list_databases` | `GET /api/v2/databases` | Lists the databases the role can see. |
| `get_database` | `GET /api/v2/databases/{name}` | Returns one database: its owner, comment and retention time. |
| `list_schemas` | `GET /api/v2/databases/{database}/schemas` | Lists the schemas in a database. |
| `get_schema` | `GET /api/v2/databases/{database}/schemas/{name}` | Returns one schema. |
| `list_tables` | `GET /api/v2/databases/{database}/schemas/{schema}/tables` | Lists the tables in a schema; deep=true adds dependency information. |
| `get_table` | `GET /api/v2/databases/{database}/schemas/{schema}/tables/{name}` | Returns one table with its columns and their types. |
| `list_views` | `GET /api/v2/databases/{database}/schemas/{schema}/views` | Lists the views in a schema; deep=true adds dependency information. |
| `get_view` | `GET /api/v2/databases/{database}/schemas/{schema}/views/{name}` | Returns one view with its columns and its SQL. |
| `list_warehouses` | `GET /api/v2/warehouses` | Lists the warehouses the role can see, with their size and state. |
| `get_warehouse` | `GET /api/v2/warehouses/{name}` | Returns one warehouse: its size, state and auto-suspend setting. |

In a deployment each tool's name starts with the system's, e.g. `snowflake_run_sql`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `snowflake_run_sql`

`POST /api/v2/statements` · writes: left unticked when the tile fills the form

Runs a SQL statement and returns the first partition of its result, or a statementHandle to poll if it takes longer than about 45 seconds or async is true. Body: {"statement": "SELECT … LIMIT 100", "warehouse", "database", "schema", "role", "timeout": 60, "bindings": {"1": {"type": "TEXT", "value": "…"}}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `async` | query | no | Set to true to execute the statement asynchronously and return the statement handle. If the parameter is not specified or is set to false, a statement is executed and the first result is returned if the execution is completed in 45 seconds. If the statement execution takes longer to complete, the st |
| `body` | body | yes | The JSON body to send, as one object. |

### `snowflake_get_statement`

`GET /api/v2/statements/{statementHandle}` · reads

Returns a statement’s status and, once it has finished, one partition of its result; partition picks a later one.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `statementHandle` | path | yes | The handle of the statement that you want to use (e.g. to fetch the result set or cancel execution). |
| `partition` | query | no | Number of the partition of results to return. The number can range from 0 to the total number of partitions minus 1. |

### `snowflake_cancel_statement`

`POST /api/v2/statements/{statementHandle}/cancel` · writes: left unticked when the tile fills the form

Cancels a running statement.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `statementHandle` | path | yes | The handle of the statement that you want to use (e.g. to fetch the result set or cancel execution). |
| `body` | body | yes | The JSON body to send, as one object. |

### `snowflake_list_databases`

`GET /api/v2/databases` · reads

Lists the databases the role can see.

It takes no parameters.

### `snowflake_get_database`

`GET /api/v2/databases/{name}` · reads

Returns one database: its owner, comment and retention time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name` | path | yes | — |

### `snowflake_list_schemas`

`GET /api/v2/databases/{database}/schemas` · reads

Lists the schemas in a database.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `database` | path | yes | — |

### `snowflake_get_schema`

`GET /api/v2/databases/{database}/schemas/{name}` · reads

Returns one schema.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `database` | path | yes | — |
| `name` | path | yes | — |

### `snowflake_list_tables`

`GET /api/v2/databases/{database}/schemas/{schema}/tables` · reads

Lists the tables in a schema; deep=true adds dependency information.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `database` | path | yes | — |
| `schema` | path | yes | — |
| `deep` | query | no | Optionally includes dependency information of the table. |

### `snowflake_get_table`

`GET /api/v2/databases/{database}/schemas/{schema}/tables/{name}` · reads

Returns one table with its columns and their types.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `database` | path | yes | — |
| `schema` | path | yes | — |
| `name` | path | yes | — |

### `snowflake_list_views`

`GET /api/v2/databases/{database}/schemas/{schema}/views` · reads

Lists the views in a schema; deep=true adds dependency information.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `database` | path | yes | — |
| `schema` | path | yes | — |
| `deep` | query | no | Optionally includes dependency information of the view. |

### `snowflake_get_view`

`GET /api/v2/databases/{database}/schemas/{schema}/views/{name}` · reads

Returns one view with its columns and its SQL.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `database` | path | yes | — |
| `schema` | path | yes | — |
| `name` | path | yes | — |

### `snowflake_list_warehouses`

`GET /api/v2/warehouses` · reads

Lists the warehouses the role can see, with their size and state.

It takes no parameters.

### `snowflake_get_warehouse`

`GET /api/v2/warehouses/{name}` · reads

Returns one warehouse: its size, state and auto-suspend setting.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name` | path | yes | — |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A programmatic access token for a service user, restricted to a read-only role, and your account URL; the user needs a network policy allowing the host’s address.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `SNOWFLAKE_API_KEY`; the stored definition keeps only `Authorization: Bearer ${SNOWFLAKE_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `snowflake_list_databases` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/snowflake/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"snowflake_list_databases","arguments":{}}}'
```

The server makes `GET /api/v2/databases` on Snowflake with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Snowflake's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Snowflake's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A service user with a read-only role.** An administrator creates a role that has `USAGE` on one warehouse and on the databases and schemas the agent may see, and `SELECT` on their tables and views, and nothing else; then a user of `TYPE = SERVICE` granted that role as its default.
- **A network policy** on that user allowing the host's outbound address. Snowflake requires one before a service user can generate or use a programmatic access token. Source: https://docs.snowflake.com/en/user-guide/programmatic-access-tokens
- **A programmatic access token (PAT)**, restricted to the read-only role:

  ```sql
  ALTER USER agent_svc ADD PROGRAMMATIC ACCESS TOKEN agent_token
    ROLE_RESTRICTION = 'AGENT_READONLY'
    DAYS_TO_EXPIRY = 90;
  ```

  The `token_secret` column of the answer is the only place the token is shown. In Snowsight: Governance & security, Users & roles, pick the user, Programmatic access tokens, Generate new token, choose the role restriction. A role restriction is required for service users. Same source.

- **The account URL**, e.g. `https://myorg-myaccount.snowflakecomputing.com`.

## How sign-in works

- **One fixed header**, which the host supports: `Authorization: Bearer <PAT>`. Snowflake's own example:

  ```
  POST https://<org>-<account>.snowflakecomputing.com/api/v2/statements
  Authorization: Bearer <token_secret>
  Content-Type: application/json

  {"statement": "select 1"}
  ```

  The `X-Snowflake-Authorization-Token-Type: PROGRAMMATIC_ACCESS_TOKEN` header is optional, so the host need not send it. Source: https://docs.snowflake.com/en/user-guide/programmatic-access-tokens

- **The token does not renew.** A PAT lasts 15 days by default and at most 365 days, and its expiry cannot be changed; the customer must issue a new one before it lapses. Same source.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Snowflake** tile.
2. Enter the address, of the shape `https://myorg-myaccount.snowflakecomputing.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "snowflake",
    "baseUrl": "https://myorg-myaccount.snowflakecomputing.com",
    "key": "${SNOWFLAKE_KEY}"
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

## Connect Snowflake to Claude, ChatGPT, Gemini, Copilot and Grok

Once Snowflake's tools are in a deployed server (here named `snowflake`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/snowflake/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `snowflake_run_sql` and so on, only those in the toolsets the key reaches.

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

### How to connect Snowflake to Claude

#### Claude Code

```bash
claude mcp add --transport http snowflake https://ontology.school.edu/<platform>/snowflake/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"snowflake": {"type": "http", "url": "https://ontology.school.edu/<platform>/snowflake/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Snowflake` and the URL `https://ontology.school.edu/<platform>/snowflake/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "snowflake": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/snowflake/mcp",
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
      "content": "Which tools do you have from Snowflake?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/snowflake/mcp",
      "name": "snowflake",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "snowflake"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Snowflake to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Snowflake today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Snowflake?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "snowflake",
      "server_url": "https://ontology.school.edu/<platform>/snowflake/mcp",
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
[mcp_servers.snowflake]
url = "https://ontology.school.edu/<platform>/snowflake/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Snowflake to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "snowflake": {
      "httpUrl": "https://ontology.school.edu/<platform>/snowflake/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" snowflake https://ontology.school.edu/<platform>/snowflake/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Snowflake?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "snowflake",
      "url": "https://ontology.school.edu/<platform>/snowflake/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Snowflake that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Snowflake to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "snowflake": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/snowflake/mcp",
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
copilot mcp add --transport http snowflake https://ontology.school.edu/<platform>/snowflake/mcp \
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
    "snowflake": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/snowflake/mcp",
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
    "snowflake": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/snowflake/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Snowflake`, a description and the URL `https://ontology.school.edu/<platform>/snowflake/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Snowflake to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Snowflake?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/snowflake/mcp",
      "server_label": "snowflake",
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
    server_url="https://ontology.school.edu/<platform>/snowflake/mcp",
    server_label="snowflake",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http snowflake https://ontology.school.edu/<platform>/snowflake/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.snowflake]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Snowflake that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Snowflake to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "snowflake": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/snowflake/mcp",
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
    "snowflake": {
      "url": "https://ontology.school.edu/<platform>/snowflake/mcp",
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

- **Synchronous up to 45 seconds.** `run_sql` returns the result if the statement finishes within 45 seconds, otherwise a 202 with a `statementHandle` to poll with `get_statement`; `async=true` returns the handle at once. Results come in partitions listed in `resultSetMetaData.partitionInfo`; `get_statement` with `partition=N` fetches the others. `timeout` in the body is in seconds; 0 means the maximum, 604800. Source: the `async` parameter and body descriptions in https://raw.githubusercontent.com/snowflakedb/snowflake-rest-api-specs/main/specifications/sqlapi.yaml
- **Unsupported statements:** PUT, GET, USE, ALTER SESSION, BEGIN, COMMIT, ROLLBACK, setting session variables, and temporary tables and stages; set `warehouse`, `database`, `schema` and `role` in the body instead of `USE`. Same source. Multiple statements separated by semicolons are allowed but take no bind variables. Source: https://docs.snowflake.com/en/developer-guide/sql-api/submitting-requests
- **429 under load.** Snowflake says to retry; it publishes no numeric limit for the SQL API. Same source.
- **List filters left out.** The database, schema, table, view and warehouse documents take `like`, `startsWith`, `showLimit` and `fromName` from a shared `common.yaml` by external reference, which the console does not follow, so those tools carry only `deep`. A narrower search goes through `run_sql` (`SHOW TABLES LIKE '…' IN SCHEMA …`, or `INFORMATION_SCHEMA`).
- **`deep=true`** on tables and views adds dependency information, not columns (the parameter's description); `get_table` and `get_view` return columns.

## What was verified and how

- **Every path and query parameter** comes from Snowflake's published OpenAPI documents, https://github.com/snowflakedb/snowflake-rest-api-specs (`specifications/sqlapi.yaml`, `database.yaml`, `schema.yaml`, `table.yaml`, `view.yaml`, `warehouse.yaml`), read by `node scripts/library.mjs snowflake --check`, which passes.
- **What the answers contain** (columns on Table and View, `query` on View, `data_retention_time_in_days` on Database, `warehouse_size`, `state`, `auto_suspend` on Warehouse) was read from those documents' schemas.
- **PAT use, network policy, expiry, creation:** https://docs.snowflake.com/en/user-guide/programmatic-access-tokens
- **Token-type header optional for OAuth and key-pair JWT:** https://docs.snowflake.com/en/developer-guide/sql-api/authenticating
- **No live read was made.**

## Not verified

- **No live call.** In particular, that the REST resource endpoints (`/api/v2/databases` and the rest) accept a PAT exactly as the SQL API does; Snowflake's PAT page says "REST/SQL API endpoints" generally.
- **`run_sql` can write** if the role allows it. It is not in `ask`; the read-only role is what keeps it to reads. `cancel_statement` is the only other POST.

## Free test access

- **30-day free trial** with credits, no card: https://signup.snowflake.com/

## Host support needed

- **None for the PAT path**, which fits one fixed header. Its cost is a manual renewal at most every 365 days.
- **For a credential that renews itself, either of these would need host work:**
  - **Key-pair JWT** (Snowflake's recommended service sign-in): the host holds an RSA private key, whose public key is set on the user (`ALTER USER … SET RSA_PUBLIC_KEY`), and for each hour signs a JWT with RS256: `iss` = `<ACCOUNT>.<USER>.SHA256:<public key fingerprint>`, `sub` = `<ACCOUNT>.<USER>`, `iat`, `exp` at most one hour later; it is sent as `Authorization: Bearer <jwt>` with no token request. The host cannot sign a JWT today. Source: https://docs.snowflake.com/en/developer-guide/sql-api/authenticating (method listed there; claim layout from Snowflake's key-pair guide, not fetched for this note).
  - **Snowflake OAuth with a refresh token** may already fit: the token endpoint is `<account URL>/oauth/token-request`, client ID and secret in HTTP Basic, `grant_type=refresh_token`. Source: https://docs.snowflake.com/en/user-guide/oauth-custom. Not used as the default because getting the first refresh token needs an interactive authorization-code consent, refresh tokens expire after the integration's `OAUTH_REFRESH_TOKEN_VALIDITY`, and whether a refresh returns a new refresh token was not confirmed. Snowflake OAuth offers no client-credentials grant on that page.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/snowflakedb/snowflake-rest-api-specs/main/specifications/sqlapi.yaml (version 2.0.0)
- https://raw.githubusercontent.com/snowflakedb/snowflake-rest-api-specs/main/specifications/database.yaml (version 0.0.1)
- https://raw.githubusercontent.com/snowflakedb/snowflake-rest-api-specs/main/specifications/schema.yaml (version 0.0.1)
- https://raw.githubusercontent.com/snowflakedb/snowflake-rest-api-specs/main/specifications/table.yaml (version 0.0.1)
- https://raw.githubusercontent.com/snowflakedb/snowflake-rest-api-specs/main/specifications/view.yaml (version 0.0.1)
- https://raw.githubusercontent.com/snowflakedb/snowflake-rest-api-specs/main/specifications/warehouse.yaml (version 0.0.1)
