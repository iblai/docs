# How to connect QuickBooks Online to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/quickbooks-online.md`](https://github.com/iblai/ontology/blob/main/docs/systems/quickbooks-online.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/quickbooks-online.png" alt="QuickBooks Online logo" width="56" height="56">

ibl.ai/ontology serves QuickBooks Online as 12 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read QuickBooks Online with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The QuickBooks Online tile picked under Systems, beside the HTTP API form it fills: name `quickbooks-online`, a base URL of the shape `https://quickbooks.api.intuit.com/v3/company/1234567890`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/quickbooks-online.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `query` | `GET /query` | Reads any entity with QuickBooks’ query language, one entity per query: SELECT * FROM Invoice WHERE TxnDate >= '2026-01-01' AND Balance > '0' ORDERBY TxnDate DESC STARTPOSITION 1 MAXRESULTS 100. No OR, JOIN or GROUP BY; SELECT COUNT(*) counts. Entities include Invoice, Bill, Customer, Vendor, Account, Item, Payment, BillPayment, Purchase, Deposit, JournalEntry, Estimate, CompanyInfo. |
| `get_invoice` | `GET /invoice/{id}` | Returns one invoice with its lines, customer, due date, balance and linked payments. |
| `get_bill` | `GET /bill/{id}` | Returns one vendor bill with its lines, due date and balance. |
| `get_payment` | `GET /payment/{id}` | Returns one customer payment and the invoices it was applied to. |
| `get_customer` | `GET /customer/{id}` | Returns one customer: names, contact details, terms and open balance. |
| `get_vendor` | `GET /vendor/{id}` | Returns one vendor: names, contact details, terms and open balance. |
| `get_account` | `GET /account/{id}` | Returns one account of the chart of accounts with its type and current balance. |
| `report_profit_and_loss` | `GET /reports/ProfitAndLoss` | Returns the profit and loss report for start_date to end_date (YYYY-MM-DD) or a date_macro such as This Fiscal Year-to-date; summarize_column_by splits columns by Month, Quarter, Customers, Classes and more. |
| `report_balance_sheet` | `GET /reports/BalanceSheet` | Returns the balance sheet for start_date to end_date (YYYY-MM-DD) or a date_macro; summarize_column_by splits columns by period or segment. |
| `report_cash_flow` | `GET /reports/CashFlow` | Returns the statement of cash flows for start_date to end_date (YYYY-MM-DD) or a date_macro. |
| `report_aged_receivables` | `GET /reports/AgedReceivables` | Returns the accounts receivable aging summary as at report_date (YYYY-MM-DD): what each customer owes, by age bucket. |
| `report_aged_payables` | `GET /reports/AgedPayables` | Returns the accounts payable aging summary as at report_date (YYYY-MM-DD): what is owed to each vendor, by age bucket. |

In a deployment each tool's name starts with the system's, e.g. `quickbooks_online_query`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `quickbooks_online_query`

`GET /query` · reads

Reads any entity with QuickBooks’ query language, one entity per query: SELECT * FROM Invoice WHERE TxnDate >= '2026-01-01' AND Balance > '0' ORDERBY TxnDate DESC STARTPOSITION 1 MAXRESULTS 100. No OR, JOIN or GROUP BY; SELECT COUNT(*) counts. Entities include Invoice, Bill, Customer, Vendor, Account, Item, Payment, BillPayment, Purchase, Deposit, JournalEntry, Estimate, CompanyInfo.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | The select statement. Up to 1000 results per query, 100 if MAXRESULTS is left out; page with STARTPOSITION. Only = and IN work on Id; LIKE takes % only. |

### `quickbooks_online_get_invoice`

`GET /invoice/{id}` · reads

Returns one invoice with its lines, customer, due date, balance and linked payments.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The invoice’s Id, as a query returns it. |

### `quickbooks_online_get_bill`

`GET /bill/{id}` · reads

Returns one vendor bill with its lines, due date and balance.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The bill’s Id. |

### `quickbooks_online_get_payment`

`GET /payment/{id}` · reads

Returns one customer payment and the invoices it was applied to.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The payment’s Id. |

### `quickbooks_online_get_customer`

`GET /customer/{id}` · reads

Returns one customer: names, contact details, terms and open balance.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The customer’s Id. |

### `quickbooks_online_get_vendor`

`GET /vendor/{id}` · reads

Returns one vendor: names, contact details, terms and open balance.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The vendor’s Id. |

### `quickbooks_online_get_account`

`GET /account/{id}` · reads

Returns one account of the chart of accounts with its type and current balance.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The account’s Id. |

### `quickbooks_online_report_profit_and_loss`

`GET /reports/ProfitAndLoss` · reads

Returns the profit and loss report for start_date to end_date (YYYY-MM-DD) or a date_macro such as This Fiscal Year-to-date; summarize_column_by splits columns by Month, Quarter, Customers, Classes and more.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `start_date` | query | no | — |
| `end_date` | query | no | — |
| `date_macro` | query | no | — |
| `accounting_method` | query | no | Cash or Accrual. |
| `summarize_column_by` | query | no | Total, Month, Week, Days, Quarter, Year, Customers, Vendors, Classes, Departments, Employees or ProductsAndServices. |
| `customer` | query | no | Comma-separated customer Ids to narrow the report to. |
| `vendor` | query | no | — |
| `item` | query | no | — |
| `class` | query | no | — |
| `department` | query | no | — |
| `sort_order` | query | no | — |

### `quickbooks_online_report_balance_sheet`

`GET /reports/BalanceSheet` · reads

Returns the balance sheet for start_date to end_date (YYYY-MM-DD) or a date_macro; summarize_column_by splits columns by period or segment.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `start_date` | query | no | — |
| `end_date` | query | no | — |
| `date_macro` | query | no | — |
| `accounting_method` | query | no | Cash or Accrual. |
| `summarize_column_by` | query | no | — |
| `customer` | query | no | — |
| `vendor` | query | no | — |
| `item` | query | no | — |
| `class` | query | no | — |
| `department` | query | no | — |
| `sort_order` | query | no | — |

### `quickbooks_online_report_cash_flow`

`GET /reports/CashFlow` · reads

Returns the statement of cash flows for start_date to end_date (YYYY-MM-DD) or a date_macro.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `start_date` | query | no | — |
| `end_date` | query | no | — |
| `date_macro` | query | no | — |
| `summarize_column_by` | query | no | — |
| `customer` | query | no | — |
| `vendor` | query | no | — |
| `item` | query | no | — |
| `class` | query | no | — |
| `department` | query | no | — |
| `sort_order` | query | no | — |

### `quickbooks_online_report_aged_receivables`

`GET /reports/AgedReceivables` · reads

Returns the accounts receivable aging summary as at report_date (YYYY-MM-DD): what each customer owes, by age bucket.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `report_date` | query | no | — |
| `date_macro` | query | no | — |
| `aging_method` | query | no | Report_Date or Current: the date the ages are counted from. |
| `customer` | query | no | — |
| `department` | query | no | — |
| `sort_order` | query | no | — |

### `quickbooks_online_report_aged_payables`

`GET /reports/AgedPayables` · reads

Returns the accounts payable aging summary as at report_date (YYYY-MM-DD): what is owed to each vendor, by age bucket.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `report_date` | query | no | — |
| `date_macro` | query | no | — |
| `aging_method` | query | no | Report_Date or Current: the date the ages are counted from. |
| `vendor` | query | no | — |
| `department` | query | no | — |
| `sort_order` | query | no | — |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `https://oauth.platform.intuit.com/oauth2/v1/tokens/bearer`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An Intuit Developer app’s client ID and secret, a refresh token from its authorization code grant with the com.intuit.quickbooks.accounting scope, and your company’s realm ID at the end of the base address.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `https://oauth.platform.intuit.com/oauth2/v1/tokens/bearer`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `QUICKBOOKS_ONLINE_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `QUICKBOOKS_ONLINE_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `quickbooks_online_query` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/quickbooks-online/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"quickbooks_online_query","arguments":{}}}'
```

The server makes `GET /query` on QuickBooks Online with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<QuickBooks Online's JSON answer, as text>"
      }
    ]
  }
}
```

The text is QuickBooks Online's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An Intuit Developer app.** Sign in at https://developer.intuit.com, create an app for the QuickBooks Online Accounting API and select the `com.intuit.quickbooks.accounting` scope. Copy the production client ID and client secret from the app's Keys & credentials page. Source: https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0
- **A refresh token.** A QuickBooks admin of the company runs the app's authorization code flow once (Intuit's OAuth 2.0 Playground in the developer portal does this without code) and gives the refresh token it returns. There is no read-only scope: `com.intuit.quickbooks.accounting` covers reads and writes. The definition holds only reads, so nothing it can call changes data, but the token itself could. Use a dedicated QuickBooks user whose role is as narrow as the company allows.
- **The realm ID** (the company ID), which the authorization redirect returns as `realmId`. It goes at the end of the base address: `https://quickbooks.api.intuit.com/v3/company/<realmId>`.

## How sign-in works

- `refresh_token` grant against `https://oauth.platform.intuit.com/oauth2/v1/tokens/bearer`, client ID and secret sent as HTTP Basic (`"Basic " + base64(client_id:client_secret)`), body `grant_type=refresh_token&refresh_token=…`. The access token lasts 3,600 seconds and goes in `Authorization: Bearer`.
- The refresh token has a rolling lifetime (`x_refresh_token_expires_in`, 8,640,000 seconds, 100 days, in Intuit's example) and a five-year hard limit; a refresh can return a new refresh token, and the latest one must be used. The host keeps a new refresh token when the token endpoint returns one.
- Source: https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **QuickBooks Online** tile.
2. Enter the address, of the shape `https://quickbooks.api.intuit.com/v3/company/1234567890` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "quickbooks-online",
    "baseUrl": "https://quickbooks.api.intuit.com/v3/company/1234567890",
    "clientId": "…",
    "clientSecret": "${QUICKBOOKS_ONLINE_SECRET}",
    "refreshToken": "${QUICKBOOKS_ONLINE_REFRESH_TOKEN}"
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

## Connect QuickBooks Online to Claude, ChatGPT, Gemini, Copilot and Grok

Once QuickBooks Online's tools are in a deployed server (here named `quickbooks-online`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/quickbooks-online/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `quickbooks_online_query` and so on, only those in the toolsets the key reaches.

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

### How to connect QuickBooks Online to Claude

#### Claude Code

```bash
claude mcp add --transport http quickbooks-online https://ontology.school.edu/<platform>/quickbooks-online/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"quickbooks-online": {"type": "http", "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `QuickBooks Online` and the URL `https://ontology.school.edu/<platform>/quickbooks-online/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "quickbooks-online": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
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
      "content": "Which tools do you have from QuickBooks Online?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
      "name": "quickbooks-online",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "quickbooks-online"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect QuickBooks Online to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect QuickBooks Online today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from QuickBooks Online?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "quickbooks_online",
      "server_url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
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
[mcp_servers.quickbooks_online]
url = "https://ontology.school.edu/<platform>/quickbooks-online/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect QuickBooks Online to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "quickbooks-online": {
      "httpUrl": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" quickbooks-online https://ontology.school.edu/<platform>/quickbooks-online/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from QuickBooks Online?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "quickbooks_online",
      "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting QuickBooks Online that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect QuickBooks Online to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "quickbooks-online": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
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
copilot mcp add --transport http quickbooks-online https://ontology.school.edu/<platform>/quickbooks-online/mcp \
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
    "quickbooks-online": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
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
    "quickbooks-online": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `QuickBooks Online`, a description and the URL `https://ontology.school.edu/<platform>/quickbooks-online/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect QuickBooks Online to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from QuickBooks Online?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
      "server_label": "quickbooks_online",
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
    server_url="https://ontology.school.edu/<platform>/quickbooks-online/mcp",
    server_label="quickbooks_online",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http quickbooks-online https://ontology.school.edu/<platform>/quickbooks-online/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.quickbooks_online]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting QuickBooks Online that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect QuickBooks Online to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "quickbooks-online": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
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
    "quickbooks-online": {
      "url": "https://ontology.school.edu/<platform>/quickbooks-online/mcp",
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

- **Realm ID in the path.** Every operation is `/v3/company/<realmId>/…`; the definition puts that prefix in the base address so each tool's path is short (`/query`, `/invoice/{id}`, `/reports/ProfitAndLoss`).
- **One query tool for every list.** Lists are reads through `GET /query?query=<select statement>`: one entity per statement, no OR, JOIN, GROUP BY or projections; `STARTPOSITION` and `MAXRESULTS` page; at most 1,000 results, 100 by default; `SELECT COUNT(*)` counts. Only `=` and `IN` work on `Id`. Source: https://developer.intuit.com/app/developer/qbo/docs/learn/explore-the-quickbooks-online-api/data-queries
- **Minor versions.** Since 1 August 2025 Intuit ignores minor versions below 75 and answers as 75 when none is given; the definition sends none. Source: Intuit's announcement, https://blogs.intuit.com/?p=34635 (read through a search summary, not opened).
- **Response format.** Intuit documents `Accept: application/json` as the header for JSON and shows XML in its query examples. The host does not send an `Accept` header, so answers may come back as XML; see "Host support needed".
- **Report dates.** Each report takes `start_date`/`end_date` (YYYY-MM-DD) or a `date_macro` such as `This Fiscal Year-to-date`; aging reports take `report_date` and `aging_method` (`Report_Date` or `Current`).

## What was verified and how

- **Base URLs, request URI patterns and headers:** https://developer.intuit.com/app/developer/qbo/docs/learn/rest-api-features (read in a browser; the page renders client-side).
- **Single-entity read paths** `invoice`, `bill`, `payment`, `customer`, `vendor`, `account` `/<id>`: each entity's API reference, e.g. https://developer.intuit.com/app/developer/qbo/docs/api/accounting/all-entities/invoice, read in a browser for its `GET /v3/company/<realmID>/<entity>/<id>` line.
- **Report paths and every query parameter listed:** the report references for ProfitAndLoss, BalanceSheet, CashFlow, ARAgingSummary (`/reports/AgedReceivables`) and APAgingSummary (`/reports/AgedPayables`) under https://developer.intuit.com/app/developer/qbo/docs/api/accounting/report-entities/, parameter names copied from the "Query a report" section.
- **Query syntax and limits:** the data-queries page above.
- **Token endpoint, Basic client auth, lifetimes:** the OAuth 2.0 page above.
- `node scripts/library.mjs quickbooks-online --check` passes. Intuit publishes no OpenAPI document for this API, so all 12 tools are hand-written `extra` entries.
- **All 12 tools are GET.** None creates, changes, voids or deletes an invoice, bill, payment or journal entry.
- **No live read was made.** No Intuit account or token was used.

## Not verified

- Whether the API answers JSON or XML when no `Accept` header is sent.
- Rate limits: Intuit's throttling page was not opened, so no figure is given here.
- The exact screen names in the developer portal (Keys & credentials, OAuth 2.0 Playground).
- The minor-version change was read from search-result summaries of Intuit's blog post, not from the post itself.

## Free test access

- A free Intuit Developer account comes with sandbox companies. Sign up at https://developer.intuit.com; sandbox calls go to `https://sandbox-quickbooks.api.intuit.com/v3/company/<sandbox realmId>` (the sandbox base URL is on the report reference pages). The sign-up flow itself was not opened.

## Host support needed

- **An `Accept: application/json` header on every call**, so answers are JSON rather than XML. The `oauth.header` slot could carry it, but that slot is meant for a secret, so it is not used here.
