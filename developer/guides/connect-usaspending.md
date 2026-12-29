# How to connect USAspending.gov to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/usaspending.md`](https://github.com/iblai/ontology/blob/main/docs/systems/usaspending.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/usaspending.png" alt="USAspending.gov logo" width="56" height="56">

ibl.ai/ontology serves USAspending.gov as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read USAspending.gov with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The USAspending.gov tile picked under Systems, beside the HTTP API form it fills: name `usaspending`, base URL `https://api.usaspending.gov`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/usaspending.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_awards` | `POST /api/v2/search/spending_by_award/` | Searches federal awards (contracts, grants, loans and others) by keyword, time period, agency, recipient, place or award type; returns the fields asked for. award_type_codes must name types of one group only. Body: {"filters": {\"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}], "award_type_codes": ["A","B","C","D"], "keywords": ["cybersecurity"]}, "fields": ["Award ID","Recipient Name","Award Amount","Awarding Agency"], "sort": "Award Amount", "order": "desc", "limit": 10, "page": 1}. |
| `count_awards` | `POST /api/v2/search/spending_by_award_count/` | Counts the awards matching a search, by type: contracts, IDVs, grants, loans, direct payments and other. Body: {"filters": {\"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}], "keywords": ["cybersecurity"]}}. |
| `spending_by_category` | `POST /api/v2/search/spending_by_category/{category}/` | Totals the spending that matches a search by one category, largest first, e.g. the top recipients of an agency's contracts. Body: {"filters": {\"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}], "agencies": [{"type": "awarding", "tier": "toptier", "name": "Department of Education"}]}, "limit": 10, "page": 1}. |
| `spending_over_time` | `POST /api/v2/search/spending_over_time/` | Totals the obligations that match a search by fiscal year, quarter, month or calendar year, split by contracts, grants, loans and other. Body: {"group": "fiscal_year", "filters": {"recipient_search_text": ["Johns Hopkins"], \"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}]}}. |
| `get_award` | `GET /api/v2/awards/{award_id}/` | Returns one award: recipient, agencies, amounts obligated and outlaid, period of performance, place of performance and, for contracts, NAICS and PSC. |
| `list_award_transactions` | `POST /api/v2/transactions/` | Lists an award's transactions (its modifications), each with its date, obligation and description. Body: {"award_id": "CONT_AWD_…", "sort": "action_date", "order": "desc", "limit": 10, "page": 1}. |
| `search_recipients` | `POST /api/v2/recipient/` | Lists recipients by name, UEI or DUNS with each one's level and amount; each has the id get_recipient takes. Body: {"keyword": "Lockheed", "award_type": "all", "sort": "amount", "order": "desc", "limit": 10, "page": 1}. |
| `get_recipient` | `GET /api/v2/recipient/{recipient_id}/` | Returns one recipient's profile: alternate names, UEI, parent, address, business types and its totals for the year asked. |
| `find_recipients` | `POST /api/v2/autocomplete/recipient/` | Suggests recipient names matching some text, for a search's recipient_search_text. Body: {"search_text": "Johns Hopkins", "limit": 10}. |
| `find_agencies` | `POST /api/v2/autocomplete/awarding_agency/` | Suggests awarding agencies matching some text, with each one's toptier code and name. Body: {"search_text": "Education", "limit": 10}. |
| `list_agencies` | `GET /api/v2/references/toptier_agencies/` | Lists every top-tier federal agency with its toptier code, budget authority, obligations and outlays for the current fiscal year. |
| `get_agency` | `GET /api/v2/agency/{toptier_code}/` | Returns an agency's overview: name, abbreviation, mission, website and number of sub-agencies. |
| `list_sub_agencies` | `GET /api/v2/agency/{toptier_code}/sub_agency/` | Lists an agency's sub-agencies with each one's obligations, transaction count and new awards in a fiscal year. |

In a deployment each tool's name starts with the system's, e.g. `usaspending_search_awards`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `usaspending_search_awards`

`POST /api/v2/search/spending_by_award/` · reads (a question sent as a POST, ticked as a read)

Searches federal awards (contracts, grants, loans and others) by keyword, time period, agency, recipient, place or award type; returns the fields asked for. award_type_codes must name types of one group only. Body: {"filters": {\"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}], "award_type_codes": ["A","B","C","D"], "keywords": ["cybersecurity"]}, "fields": ["Award ID","Recipient Name","Award Amount","Awarding Agency"], "sort": "Award Amount", "order": "desc", "limit": 10, "page": 1}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_count_awards`

`POST /api/v2/search/spending_by_award_count/` · reads (a question sent as a POST, ticked as a read)

Counts the awards matching a search, by type: contracts, IDVs, grants, loans, direct payments and other. Body: {"filters": {\"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}], "keywords": ["cybersecurity"]}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_spending_by_category`

`POST /api/v2/search/spending_by_category/{category}/` · reads (a question sent as a POST, ticked as a read)

Totals the spending that matches a search by one category, largest first, e.g. the top recipients of an agency's contracts. Body: {"filters": {\"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}], "agencies": [{"type": "awarding", "tier": "toptier", "name": "Department of Education"}]}, "limit": 10, "page": 1}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `category` | path | yes | awarding_agency, awarding_subagency, funding_agency, funding_subagency, recipient, cfda, naics, psc, country, county, district, state_territory, federal_account or defc. |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_spending_over_time`

`POST /api/v2/search/spending_over_time/` · reads (a question sent as a POST, ticked as a read)

Totals the obligations that match a search by fiscal year, quarter, month or calendar year, split by contracts, grants, loans and other. Body: {"group": "fiscal_year", "filters": {"recipient_search_text": ["Johns Hopkins"], \"time_period\": [{\"start_date\": \"2024-10-01\", \"end_date\": \"2025-09-30\"}]}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_get_award`

`GET /api/v2/awards/{award_id}/` · reads

Returns one award: recipient, agencies, amounts obligated and outlaid, period of performance, place of performance and, for contracts, NAICS and PSC.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `award_id` | path | yes | The award's generated_internal_id, e.g. CONT_AWD_H907_9700_SPE2DX16D1500_9700, as search_awards returns it. |

### `usaspending_list_award_transactions`

`POST /api/v2/transactions/` · reads (a question sent as a POST, ticked as a read)

Lists an award's transactions (its modifications), each with its date, obligation and description. Body: {"award_id": "CONT_AWD_…", "sort": "action_date", "order": "desc", "limit": 10, "page": 1}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_search_recipients`

`POST /api/v2/recipient/` · reads (a question sent as a POST, ticked as a read)

Lists recipients by name, UEI or DUNS with each one's level and amount; each has the id get_recipient takes. Body: {"keyword": "Lockheed", "award_type": "all", "sort": "amount", "order": "desc", "limit": 10, "page": 1}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_get_recipient`

`GET /api/v2/recipient/{recipient_id}/` · reads

Returns one recipient's profile: alternate names, UEI, parent, address, business types and its totals for the year asked.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `recipient_id` | path | yes | The recipient's id, as search_recipients returns it, e.g. b97d19b0-833c-8d8f-3a2c-157d04ea55ef-P. |
| `year` | query | no | A fiscal year, e.g. 2025; all for all time; latest for the last twelve months. |

### `usaspending_find_recipients`

`POST /api/v2/autocomplete/recipient/` · reads (a question sent as a POST, ticked as a read)

Suggests recipient names matching some text, for a search's recipient_search_text. Body: {"search_text": "Johns Hopkins", "limit": 10}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_find_agencies`

`POST /api/v2/autocomplete/awarding_agency/` · reads (a question sent as a POST, ticked as a read)

Suggests awarding agencies matching some text, with each one's toptier code and name. Body: {"search_text": "Education", "limit": 10}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `usaspending_list_agencies`

`GET /api/v2/references/toptier_agencies/` · reads

Lists every top-tier federal agency with its toptier code, budget authority, obligations and outlays for the current fiscal year.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sort` | query | no | A field to sort by, e.g. agency_name or percentage_of_total_budget_authority (the default). |
| `order` | query | no | asc or desc. |

### `usaspending_get_agency`

`GET /api/v2/agency/{toptier_code}/` · reads

Returns an agency's overview: name, abbreviation, mission, website and number of sub-agencies.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `toptier_code` | path | yes | The agency's three- or four-digit toptier code, e.g. 091 for Education, from list_agencies. |
| `fiscal_year` | query | no | The fiscal year, e.g. 2025; the current one when left out. |

### `usaspending_list_sub_agencies`

`GET /api/v2/agency/{toptier_code}/sub_agency/` · reads

Lists an agency's sub-agencies with each one's obligations, transaction count and new awards in a fiscal year.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `toptier_code` | path | yes | The agency's toptier code, e.g. 091. |
| `fiscal_year` | query | no | The fiscal year, e.g. 2025. |
| `agency_type` | query | no | awarding (the default) or funding. |
| `sort` | query | no | name, total_obligations (the default), transaction_count or new_award_count. |
| `order` | query | no | asc or desc (the default). |
| `page` | query | no | — |
| `limit` | query | no | Results per page, 10 by default. |

## How does the server sign in?

The API takes no key.

What to have ready: No key: the USAspending.gov API is public and takes none.

What the form asks for once the tile is picked:

- **Upstream Auth Header** stays empty: the API takes no key.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `usaspending_list_agencies` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/usaspending/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"usaspending_list_agencies","arguments":{}}}'
```

The server makes `GET /api/v2/references/toptier_agencies/` on USAspending.gov with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<USAspending.gov's JSON answer, as text>"
      }
    ]
  }
}
```

The text is USAspending.gov's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

Nothing. The USAspending.gov API is public, takes no key and no account. The base URL is fixed: `https://api.usaspending.gov`. Reference: https://api.usaspending.gov/docs/endpoints

## How sign-in works

There is no sign-in. The definition's auth is an empty header.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **USAspending.gov** tile.
2. Enter the address (`https://api.usaspending.gov` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "usaspending"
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

## Connect USAspending.gov to Claude, ChatGPT, Gemini, Copilot and Grok

Once USAspending.gov's tools are in a deployed server (here named `usaspending`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/usaspending/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `usaspending_search_awards` and so on, only those in the toolsets the key reaches.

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

### How to connect USAspending.gov to Claude

#### Claude Code

```bash
claude mcp add --transport http usaspending https://ontology.school.edu/<platform>/usaspending/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"usaspending": {"type": "http", "url": "https://ontology.school.edu/<platform>/usaspending/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `USAspending.gov` and the URL `https://ontology.school.edu/<platform>/usaspending/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "usaspending": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/usaspending/mcp",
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
      "content": "Which tools do you have from USAspending.gov?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/usaspending/mcp",
      "name": "usaspending",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "usaspending"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect USAspending.gov to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect USAspending.gov today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from USAspending.gov?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "usaspending",
      "server_url": "https://ontology.school.edu/<platform>/usaspending/mcp",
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
[mcp_servers.usaspending]
url = "https://ontology.school.edu/<platform>/usaspending/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect USAspending.gov to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "usaspending": {
      "httpUrl": "https://ontology.school.edu/<platform>/usaspending/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" usaspending https://ontology.school.edu/<platform>/usaspending/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from USAspending.gov?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "usaspending",
      "url": "https://ontology.school.edu/<platform>/usaspending/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting USAspending.gov that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect USAspending.gov to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "usaspending": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/usaspending/mcp",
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
copilot mcp add --transport http usaspending https://ontology.school.edu/<platform>/usaspending/mcp \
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
    "usaspending": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/usaspending/mcp",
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
    "usaspending": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/usaspending/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `USAspending.gov`, a description and the URL `https://ontology.school.edu/<platform>/usaspending/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect USAspending.gov to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from USAspending.gov?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/usaspending/mcp",
      "server_label": "usaspending",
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
    server_url="https://ontology.school.edu/<platform>/usaspending/mcp",
    server_label="usaspending",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http usaspending https://ontology.school.edu/<platform>/usaspending/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.usaspending]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting USAspending.gov that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect USAspending.gov to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "usaspending": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/usaspending/mcp",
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
    "usaspending": {
      "url": "https://ontology.school.edu/<platform>/usaspending/mcp",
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

- **Most searches are POSTs with a JSON body.** `search_awards`, `count_awards`, `spending_by_category`, `spending_over_time`, `list_award_transactions`, `search_recipients`, `find_recipients` and `find_agencies` only ask questions, so they are listed in `ask`; each tool's description carries a body example.
- **Trailing slash required.** `GET /api/v2/awards/{award_id}` without the final `/` answered `301`; every path in the definition ends in `/`, as the contracts write them.
- **award_type_codes** in `search_awards` must name types of one group only (contracts A–D, IDVs, grants 02–05, loans 07–08 and so on), per the spending_by_award contract.
- **Time periods** start no earlier than 2007-10-01 for searches; the API says so in `messages` on every search response.
- **Paging.** Searches take `limit` and `page` and answer `page_metadata.hasNext`; `search_recipients` takes up to 1000 per page.
- **Recipient IDs** are hashes with a level suffix (`-P` parent, `-C` child, `-R` recipient); the example ID in the recipient contract (`45700e3c-…-C`) answered "Recipient ID not found", so IDs should come from `search_recipients`.
- **Rate limits:** none published in the contracts read; none hit during testing.

## What was verified and how

- **No OpenAPI document.** The API is documented as API Blueprint contracts in the vendor's repository, https://github.com/fedspendingtransparency/usaspending-api/tree/master/usaspending_api/api_contracts/contracts/v2 . Each tool was checked against its contract: `search/spending_by_award.md`, `search/spending_by_award_count.md`, `search/spending_by_category/recipient.md` (and the category list in `search/spending_by_category/`), `search/spending_over_time.md`, `awards/award_id.md`, `transactions.md`, `recipient.md`, `recipient/recipient_id.md`, `autocomplete/recipient.md`, `autocomplete/awarding_agency.md`, `references/toptier_agencies.md`, `agency/toptier_code.md`, `agency/toptier_code/sub_agency.md`.
- `node scripts/library.mjs usaspending --check` passes.
- **Live calls, no credentials, 2026-12-26 — 13 of 13 tools returned data:**
  - `search_awards`: POST with FY2025 contracts and keyword "cybersecurity", sorted by Award Amount: top result a Lockheed Martin award of $673,293,501.78.
  - `count_awards`: same filters answered `contracts: 945`.
  - `spending_by_category`: `recipient` answered Amentum Technology first; `awarding_subagency` filtered to the Department of Education answered one row.
  - `spending_over_time`: `group=fiscal_year` answered FY2025 aggregated amount.
  - `get_award`: `GET /api/v2/awards/CONT_AWD_H907_9700_SPE2DX16D1500_9700/` answered the delivery order.
  - `list_award_transactions`: POST with that award answered its transaction.
  - `search_recipients`: keyword "Lockheed" answered 287 recipients.
  - `get_recipient`: `GET /api/v2/recipient/b97d19b0-833c-8d8f-3a2c-157d04ea55ef-P/?year=latest` answered Lockheed Martin Corp's profile.
  - `find_recipients`: "Johns Hopkins" answered two names.
  - `find_agencies`: "Education" answered the Department of Education, toptier code 091.
  - `list_agencies`: answered every toptier agency.
  - `get_agency`: `GET /api/v2/agency/091/?fiscal_year=2025` answered the Department of Education's overview.
  - `list_sub_agencies`: `GET /api/v2/agency/091/sub_agency/?fiscal_year=2025&limit=2` answered one sub-agency with obligations.

## Not verified

- Category values other than `recipient` and `awarding_subagency` in `spending_by_category` were not called; the list comes from the contract file names.
- `agency_type=funding` and the sort values of `list_sub_agencies`, and the sort values of `list_award_transactions`, were not exercised; they come from the contracts.

## Free test access

No account needed: https://api.usaspending.gov/api/v2/references/toptier_agencies/ answers openly.
