# How to connect Gusto to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/gusto.md`](https://github.com/iblai/ontology/blob/main/docs/systems/gusto.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/gusto.png" alt="Gusto logo" width="56" height="56">

ibl.ai/ontology serves Gusto as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Gusto with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Gusto tile picked under Systems, beside the HTTP API form it fills: name `gusto`, a base URL of the shape `https://api.gusto.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/gusto.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_token_info` | `GET /v1/token_info` | Returns the access token’s scopes and the company it belongs to: start here for the company UUID every other tool takes. |
| `get_company` | `GET /v1/companies/{company_id}` | Returns the company: names, entity type, locations and status; some fields need further read scopes. |
| `list_employees` | `GET /v1/companies/{company_id}/employees` | Lists a company’s employees, 25 to a page by default; search_term matches names; terminated=false leaves out former employees. |
| `get_employee` | `GET /v1/employees/{employee_id}` | Returns one employee: names, email, jobs and employment status; pay rates come back only with the compensations:read scope. |
| `list_employee_jobs` | `GET /v1/employees/{employee_id}/jobs` | Lists an employee’s jobs with their titles and current compensation (rates need compensations:read); include=all_compensations brings every effective-dated compensation. |
| `list_contractors` | `GET /v1/companies/{company_uuid}/contractors` | Lists a company’s contractors, individuals and businesses, 25 to a page by default. |
| `list_payrolls` | `GET /v1/companies/{company_id}/payrolls` | Lists a company’s payrolls, by default the processed regular ones of the past six months; start_date and end_date (YYYY-MM-DD) bound the pay periods; include=totals adds amounts. |
| `get_payroll` | `GET /v1/companies/{company_id}/payrolls/{payroll_id}` | Returns one payroll with its pay period, check date and, once calculated, totals and each employee’s compensation (up to 100 a page); include adds taxes, benefits and deductions. |
| `list_pay_periods` | `GET /v1/companies/{company_id}/pay_periods` | Lists a company’s pay periods between start_date and end_date (YYYY-MM-DD; by default the last six months), with the payroll each belongs to. |
| `list_pay_schedules` | `GET /v1/companies/{company_id}/pay_schedules` | Lists a company’s pay schedules with their frequency and anchor dates. |
| `list_contractor_payments` | `GET /v1/companies/{company_id}/contractor_payments` | Lists payments to contractors between start_date and end_date (YYYY-MM-DD), for one contractor by contractor_uuid or all. |
| `list_locations` | `GET /v1/companies/{company_id}/locations` | Lists a company’s locations, the addresses employees work at or the company files from. |
| `list_departments` | `GET /v1/companies/{company_uuid}/departments` | Lists a company’s departments and the employees and contractors in each. |
| `list_time_off_requests` | `GET /v1/companies/{company_id}/time_off_requests` | Lists time off requests, starting on or after start_date and ending on or before end_date (YYYY-MM-DD). |
| `list_company_benefits` | `GET /v1/companies/{company_id}/company_benefits` | Lists the benefits a company offers; active=true leaves out ended ones; enrollment_count=true adds how many employees are enrolled. |

In a deployment each tool's name starts with the system's, e.g. `gusto_get_token_info`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `gusto_get_token_info`

`GET /v1/token_info` · reads

Returns the access token’s scopes and the company it belongs to: start here for the company UUID every other tool takes.

It takes no parameters.

### `gusto_get_company`

`GET /v1/companies/{company_id}` · reads

Returns the company: names, entity type, locations and status; some fields need further read scopes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |

### `gusto_list_employees`

`GET /v1/companies/{company_id}/employees` · reads

Lists a company’s employees, 25 to a page by default; search_term matches names; terminated=false leaves out former employees.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `search_term` | query | no | — |
| `terminated` | query | no | — |
| `terminated_today` | query | no | — |
| `onboarded` | query | no | — |
| `onboarded_active` | query | no | — |
| `location_uuid` | query | no | — |
| `payroll_uuid` | query | no | — |
| `sort_by` | query | no | A field with :asc or :desc, e.g. name:desc; not with search_term. |
| `include` | query | no | Extra attributes, comma-separated: all_compensations, all_home_addresses, current_home_address, custom_fields, company_name, portal_invitations. |
| `page` | query | no | — |
| `per` | query | no | Results per page; 25 if left out. |

### `gusto_get_employee`

`GET /v1/employees/{employee_id}` · reads

Returns one employee: names, email, jobs and employment status; pay rates come back only with the compensations:read scope.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `employee_id` | path | yes | The UUID of the employee. |
| `include` | query | no | — |

### `gusto_list_employee_jobs`

`GET /v1/employees/{employee_id}/jobs` · reads

Lists an employee’s jobs with their titles and current compensation (rates need compensations:read); include=all_compensations brings every effective-dated compensation.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `employee_id` | path | yes | The UUID of the employee. |
| `include` | query | no | — |
| `page` | query | no | — |
| `per` | query | no | — |

### `gusto_list_contractors`

`GET /v1/companies/{company_uuid}/contractors` · reads

Lists a company’s contractors, individuals and businesses, 25 to a page by default.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_uuid` | path | yes | The UUID of the company. |
| `search_term` | query | no | — |
| `terminated` | query | no | — |
| `onboarded` | query | no | — |
| `sort_by` | query | no | — |
| `include` | query | no | — |
| `page` | query | no | — |
| `per` | query | no | — |

### `gusto_list_payrolls`

`GET /v1/companies/{company_id}/payrolls` · reads

Lists a company’s payrolls, by default the processed regular ones of the past six months; start_date and end_date (YYYY-MM-DD) bound the pay periods; include=totals adds amounts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `processing_statuses` | query | no | processed, unprocessed or both, comma-separated; processed if left out. |
| `payroll_types` | query | no | regular, off_cycle or external, comma-separated; regular if left out. |
| `start_date` | query | no | — |
| `end_date` | query | no | — |
| `date_filter_by` | query | no | — |
| `include` | query | no | Extra attributes, comma-separated: totals, taxes, payroll_status_meta, risk_blockers, reversals. |
| `sort_order` | query | no | asc or desc. |
| `page` | query | no | — |
| `per` | query | no | — |

### `gusto_get_payroll`

`GET /v1/companies/{company_id}/payrolls/{payroll_id}` · reads

Returns one payroll with its pay period, check date and, once calculated, totals and each employee’s compensation (up to 100 a page); include adds taxes, benefits and deductions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `payroll_id` | path | yes | The UUID of the payroll. |
| `include` | query | no | Extra attributes, comma-separated, e.g. taxes, benefits, deductions. |
| `sort_by` | query | no | — |
| `page` | query | no | — |
| `per` | query | no | — |

### `gusto_list_pay_periods`

`GET /v1/companies/{company_id}/pay_periods` · reads

Lists a company’s pay periods between start_date and end_date (YYYY-MM-DD; by default the last six months), with the payroll each belongs to.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `start_date` | query | no | — |
| `end_date` | query | no | — |
| `payroll_types` | query | no | — |

### `gusto_list_pay_schedules`

`GET /v1/companies/{company_id}/pay_schedules` · reads

Lists a company’s pay schedules with their frequency and anchor dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `page` | query | no | — |
| `per` | query | no | — |

### `gusto_list_contractor_payments`

`GET /v1/companies/{company_id}/contractor_payments` · reads

Lists payments to contractors between start_date and end_date (YYYY-MM-DD), for one contractor by contractor_uuid or all.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `start_date` | query | no | — |
| `end_date` | query | no | — |
| `contractor_uuid` | query | no | — |
| `group_by_date` | query | no | — |
| `page` | query | no | — |
| `per` | query | no | — |

### `gusto_list_locations`

`GET /v1/companies/{company_id}/locations` · reads

Lists a company’s locations, the addresses employees work at or the company files from.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `page` | query | no | — |
| `per` | query | no | — |

### `gusto_list_departments`

`GET /v1/companies/{company_uuid}/departments` · reads

Lists a company’s departments and the employees and contractors in each.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_uuid` | path | yes | The UUID of the company. |

### `gusto_list_time_off_requests`

`GET /v1/companies/{company_id}/time_off_requests` · reads

Lists time off requests, starting on or after start_date and ending on or before end_date (YYYY-MM-DD).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `start_date` | query | no | — |
| `end_date` | query | no | — |

### `gusto_list_company_benefits`

`GET /v1/companies/{company_id}/company_benefits` · reads

Lists the benefits a company offers; active=true leaves out ended ones; enrollment_count=true adds how many employees are enrolled.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `company_id` | path | yes | The UUID of the company. |
| `active` | query | no | — |
| `enrollment_count` | query | no | — |
| `benefit_type` | query | no | — |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `/oauth/token`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An approved Gusto app’s client ID and secret from the Developer Portal (dev.gusto.com), a refresh token from its OAuth grant by a company admin, read scopes only; api.gusto-demo.com while testing.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `/oauth/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `GUSTO_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `GUSTO_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `gusto_get_token_info` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/gusto/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"gusto_get_token_info","arguments":{}}}'
```

The server makes `GET /v1/token_info` on Gusto with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Gusto's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Gusto's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A Gusto app's client ID and secret.** Apps are created in the Developer Portal at https://dev.gusto.com. Gusto reviews and approves every integration before it can reach production data, and assigns its scopes during that review. Ask for read scopes only: `companies:read`, `employees:read`, `jobs:read`, `contractors:read`, `payrolls:read`, `pay_schedules:read`, `departments:read`, `time_off_requests:read`, `company_benefits:read`, and `compensations:read` only if pay rates are wanted. Source for each scope: the operation pages under https://docs.gusto.com/app-integrations/reference/
- **A refresh token** from the app's authorization code flow, approved by a company admin. Gusto's strict access mode ties one token to one company.
- **The base address:** `https://api.gusto.com`, or `https://api.gusto-demo.com` for the demo environment.

## How sign-in works

- `refresh_token` grant at `/oauth/token` on the base address's origin, client ID and secret in the body. Access tokens last two hours. **Refresh tokens are single-use:** every refresh returns a new one and the old one stops working. The host stores the new refresh token when the token endpoint returns one, which this depends on. Source: https://docs.gusto.com/app-integrations/docs/oauth2.md ("You may exchange your refresh token for a new access token once").
- Gusto's token reference documents the refresh body as JSON (`client_id`, `client_secret`, `grant_type`, `refresh_token`, with `redirect_uri` optional): https://docs.gusto.com/app-integrations/reference/oauth-access-token.md. The host sends a form-encoded body. See "Host support needed".

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Gusto** tile.
2. Enter the address, of the shape `https://api.gusto.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "gusto",
    "baseUrl": "https://api.gusto.com",
    "clientId": "…",
    "clientSecret": "${GUSTO_SECRET}",
    "refreshToken": "${GUSTO_REFRESH_TOKEN}"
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

## Connect Gusto to Claude, ChatGPT, Gemini, Copilot and Grok

Once Gusto's tools are in a deployed server (here named `gusto`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/gusto/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `gusto_get_token_info` and so on, only those in the toolsets the key reaches.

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

### How to connect Gusto to Claude

#### Claude Code

```bash
claude mcp add --transport http gusto https://ontology.school.edu/<platform>/gusto/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"gusto": {"type": "http", "url": "https://ontology.school.edu/<platform>/gusto/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Gusto` and the URL `https://ontology.school.edu/<platform>/gusto/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "gusto": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/gusto/mcp",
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
      "content": "Which tools do you have from Gusto?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/gusto/mcp",
      "name": "gusto",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "gusto"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Gusto to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Gusto today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Gusto?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "gusto",
      "server_url": "https://ontology.school.edu/<platform>/gusto/mcp",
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
[mcp_servers.gusto]
url = "https://ontology.school.edu/<platform>/gusto/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Gusto to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "gusto": {
      "httpUrl": "https://ontology.school.edu/<platform>/gusto/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" gusto https://ontology.school.edu/<platform>/gusto/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Gusto?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "gusto",
      "url": "https://ontology.school.edu/<platform>/gusto/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Gusto that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Gusto to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "gusto": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/gusto/mcp",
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
copilot mcp add --transport http gusto https://ontology.school.edu/<platform>/gusto/mcp \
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
    "gusto": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/gusto/mcp",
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
    "gusto": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/gusto/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Gusto`, a description and the URL `https://ontology.school.edu/<platform>/gusto/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Gusto to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Gusto?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/gusto/mcp",
      "server_label": "gusto",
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
    server_url="https://ontology.school.edu/<platform>/gusto/mcp",
    server_label="gusto",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http gusto https://ontology.school.edu/<platform>/gusto/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.gusto]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Gusto that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Gusto to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "gusto": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/gusto/mcp",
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
    "gusto": {
      "url": "https://ontology.school.edu/<platform>/gusto/mcp",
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

- **Start with `get_token_info`.** It returns the company UUID that every other tool takes.
- **Paging** is `page` and `per` (25 by default); totals come in response headers the agent may not see.
- **Payrolls** default to processed, regular payrolls for the past six months; `processing_statuses` and `payroll_types` widen that, and `include=totals` adds amounts. A single payroll returns at most 100 employee compensations a page.
- **Pay data is gated.** Employee pay rates come back only when the token has `compensations:read`.
- **Versioning.** An optional `X-Gusto-API-Version` header picks the API version; without it Gusto uses the minimum API version set in the Developer Portal; a version older than the oldest supported one answers 406. The reference pages are for version 2026-12-01. Source: https://docs.gusto.com/app-integrations/docs/api-versioning.md
- **Rate limit:** 200 requests in any rolling 60 seconds per OAuth grant. Source: https://docs.gusto.com/app-integrations/docs/rate-limits.md

## What was verified and how

- Gusto publishes no public OpenAPI document for the whole API (its partner spec repository is private), so all 15 tools are hand-written `extra` entries.
- **Each path, parameter, enum and scope** was read from the per-operation OpenAPI snippet on its reference page, for example https://docs.gusto.com/app-integrations/reference/get-v1-companies-company_id-payrolls, https://docs.gusto.com/app-integrations/reference/get-v1-companies-company_id-employees and https://docs.gusto.com/app-integrations/reference/get-v1-token-info. `node scripts/library.mjs gusto --check` passes with 15 endpoints.
- **All 15 tools are GET.** None creates, calculates, submits or cancels a payroll or a contractor payment.
- Token lifetime (two hours), single-use refresh tokens, strict access, rate limit and versioning: the Gusto doc pages linked above, read as markdown.
- **No live read was made.** No Gusto account or token was used.

## Not verified

- Whether Gusto's token endpoint accepts a form-encoded refresh body; the reference documents only `application/json`.
- The `flsa_status` filter on employees is left out because it takes bracketed array syntax.

## Free test access

- Sign up for a developer account at https://dev.gusto.com (the address refused an automated fetch, so it was not opened); demo companies live on `api.gusto-demo.com`. Production test accounts are not offered. The sign-up flow itself was not opened.

## Host support needed

- **The refresh request may need a JSON body.** Gusto's reference documents the token request as `application/json` only (`redirect_uri` is optional). If Gusto rejects the host's form-encoded refresh, the host needs a way to send the refresh as JSON.
