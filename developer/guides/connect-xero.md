# How to connect Xero to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/xero.md`](https://github.com/iblai/ontology/blob/main/docs/systems/xero.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/xero.png" alt="Xero logo" width="56" height="56">

ibl.ai/ontology serves Xero as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Xero with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Xero tile picked under Systems, beside the HTTP API form it fills: name `xero`, base URL `https://api.xero.com/api.xro/2.0`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/xero.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_organisation` | `GET /Organisation` | Returns the connected organisation: its name, legal name, base currency, country, financial year end and tax settings. |
| `list_accounts` | `GET /Accounts` | Lists the chart of accounts; where filters, e.g. Type=="BANK" or Status=="ACTIVE", and order sorts, e.g. Name ASC. |
| `list_contacts` | `GET /Contacts` | Lists customers and suppliers, 100 to a page or up to 1000 by pageSize; searchTerm matches name, first and last name, contact number and email; summaryOnly=true leaves out heavy fields. |
| `get_contact` | `GET /Contacts/{ContactID}` | Returns one contact with its addresses, phones, balances and payment terms. |
| `list_invoices` | `GET /Invoices` | Lists sales invoices (Type ACCREC) and purchase bills (ACCPAY), 100 to a page or up to 1000 by pageSize; Statuses takes a comma-separated list such as AUTHORISED,PAID; where filters, e.g. Date>=DateTime(2026,01,01). |
| `get_invoice` | `GET /Invoices/{InvoiceID}` | Returns one invoice or bill with its line items, payments, credit notes and amount due. |
| `list_credit_notes` | `GET /CreditNotes` | Lists credit notes, 100 to a page or up to 1000 by pageSize. |
| `list_payments` | `GET /Payments` | Lists payments made against invoices and credit notes, 100 to a page or up to 1000 by pageSize; where filters, e.g. Status=="AUTHORISED". |
| `list_bank_transactions` | `GET /BankTransactions` | Lists spend-money and receive-money transactions on bank accounts, 100 to a page or up to 1000 by pageSize. |
| `report_profit_and_loss` | `GET /Reports/ProfitAndLoss` | Returns the profit and loss report between fromDate and toDate (YYYY-MM-DD); periods and timeframe (MONTH, QUARTER, YEAR) add comparison columns. |
| `report_balance_sheet` | `GET /Reports/BalanceSheet` | Returns the balance sheet as at date (YYYY-MM-DD); periods and timeframe add comparison columns. |
| `report_trial_balance` | `GET /Reports/TrialBalance` | Returns the trial balance as at date (YYYY-MM-DD). |
| `report_aged_receivables` | `GET /Reports/AgedReceivablesByContact` | Returns what one customer owes, aged into periods, for contactId; date is the as-at date. |
| `report_aged_payables` | `GET /Reports/AgedPayablesByContact` | Returns what is owed to one supplier, aged into periods, for contactId; date is the as-at date. |
| `report_bank_summary` | `GET /Reports/BankSummary` | Returns each bank account’s opening balance, cash received, cash spent and closing balance between fromDate and toDate. |

In a deployment each tool's name starts with the system's, e.g. `xero_get_organisation`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `xero_get_organisation`

`GET /Organisation` · reads

Returns the connected organisation: its name, legal name, base currency, country, financial year end and tax settings.

It takes no parameters.

### `xero_list_accounts`

`GET /Accounts` · reads

Lists the chart of accounts; where filters, e.g. Type=="BANK" or Status=="ACTIVE", and order sorts, e.g. Name ASC.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `where` | query | no | Filter by an any element |
| `order` | query | no | Order by an any element |

### `xero_list_contacts`

`GET /Contacts` · reads

Lists customers and suppliers, 100 to a page or up to 1000 by pageSize; searchTerm matches name, first and last name, contact number and email; summaryOnly=true leaves out heavy fields.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `where` | query | no | Filter by an any element |
| `order` | query | no | Order by an any element |
| `IDs` | query | no | Filter by a comma separated list of ContactIDs. Allows you to retrieve a specific set of contacts in a single call. |
| `searchTerm` | query | no | Search parameter that performs a case-insensitive text search across the Name, FirstName, LastName, ContactNumber and EmailAddress fields. |
| `includeArchived` | query | no | e.g. includeArchived=true - Contacts with a status of ARCHIVED will be included in the response |
| `summaryOnly` | query | no | Use summaryOnly=true in GET Contacts and Invoices endpoint to retrieve a smaller version of the response object. This returns only lightweight fields, excluding computation-heavy fields from the response, making the API calls quick and efficient. |
| `page` | query | no | e.g. page=1 - Up to 100 contacts will be returned in a single API call. |
| `pageSize` | query | no | Number of records to retrieve per page |

### `xero_get_contact`

`GET /Contacts/{ContactID}` · reads

Returns one contact with its addresses, phones, balances and payment terms.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ContactID` | path | yes | Unique identifier for a Contact |

### `xero_list_invoices`

`GET /Invoices` · reads

Lists sales invoices (Type ACCREC) and purchase bills (ACCPAY), 100 to a page or up to 1000 by pageSize; Statuses takes a comma-separated list such as AUTHORISED,PAID; where filters, e.g. Date>=DateTime(2026,01,01).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `where` | query | no | Filter by an any element |
| `order` | query | no | Order by an any element |
| `IDs` | query | no | Filter by a comma-separated list of InvoicesIDs. |
| `InvoiceNumbers` | query | no | Filter by a comma-separated list of InvoiceNumbers. |
| `ContactIDs` | query | no | Filter by a comma-separated list of ContactIDs. |
| `Statuses` | query | no | Filter by a comma-separated list Statuses. For faster response times we recommend using these explicit parameters instead of passing OR conditions into the Where filter. |
| `searchTerm` | query | no | Search parameter that performs a case-insensitive text search across the fields e.g. InvoiceNumber, Reference. |
| `includeArchived` | query | no | e.g. includeArchived=true - Invoices with a status of ARCHIVED will be included in the response |
| `summaryOnly` | query | no | Use summaryOnly=true in GET Contacts and Invoices endpoint to retrieve a smaller version of the response object. This returns only lightweight fields, excluding computation-heavy fields from the response, making the API calls quick and efficient. |
| `page` | query | no | e.g. page=1 – Up to 100 invoices will be returned in a single API call with line items shown for each invoice |
| `pageSize` | query | no | Number of records to retrieve per page |

### `xero_get_invoice`

`GET /Invoices/{InvoiceID}` · reads

Returns one invoice or bill with its line items, payments, credit notes and amount due.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `InvoiceID` | path | yes | Unique identifier for an Invoice |
| `unitdp` | query | no | e.g. unitdp=4 – (Unit Decimal Places) You can opt in to use four decimal places for unit amounts |

### `xero_list_credit_notes`

`GET /CreditNotes` · reads

Lists credit notes, 100 to a page or up to 1000 by pageSize.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `where` | query | no | Filter by an any element |
| `order` | query | no | Order by an any element |
| `page` | query | no | e.g. page=1 – Up to 100 credit notes will be returned in a single API call with line items shown for each credit note |
| `pageSize` | query | no | Number of records to retrieve per page |

### `xero_list_payments`

`GET /Payments` · reads

Lists payments made against invoices and credit notes, 100 to a page or up to 1000 by pageSize; where filters, e.g. Status=="AUTHORISED".

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `where` | query | no | Filter by an any element |
| `order` | query | no | Order by an any element |
| `page` | query | no | Up to 100 payments will be returned in a single API call |
| `pageSize` | query | no | Number of records to retrieve per page |

### `xero_list_bank_transactions`

`GET /BankTransactions` · reads

Lists spend-money and receive-money transactions on bank accounts, 100 to a page or up to 1000 by pageSize.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `where` | query | no | Filter by an any element |
| `order` | query | no | Order by an any element |
| `page` | query | no | Up to 100 bank transactions will be returned in a single API call with line items details |
| `pageSize` | query | no | Number of records to retrieve per page |

### `xero_report_profit_and_loss`

`GET /Reports/ProfitAndLoss` · reads

Returns the profit and loss report between fromDate and toDate (YYYY-MM-DD); periods and timeframe (MONTH, QUARTER, YEAR) add comparison columns.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fromDate` | query | no | filter by the from date of the report e.g. 2021-02-01 |
| `toDate` | query | no | filter by the to date of the report e.g. 2021-02-28 |
| `periods` | query | no | The number of periods to compare (integer between 1 and 12) |
| `timeframe` | query | no | The period size to compare to (MONTH, QUARTER, YEAR) |
| `standardLayout` | query | no | Return the standard layout for the ProfitAndLoss report |
| `paymentsOnly` | query | no | Return cash only basis for the ProfitAndLoss report |

### `xero_report_balance_sheet`

`GET /Reports/BalanceSheet` · reads

Returns the balance sheet as at date (YYYY-MM-DD); periods and timeframe add comparison columns.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `date` | query | no | The date of the Balance Sheet report |
| `periods` | query | no | The number of periods for the Balance Sheet report |
| `timeframe` | query | no | The period size to compare to (MONTH, QUARTER, YEAR) |
| `standardLayout` | query | no | The standard layout boolean for the Balance Sheet report |
| `paymentsOnly` | query | no | return a cash basis for the Balance Sheet report |

### `xero_report_trial_balance`

`GET /Reports/TrialBalance` · reads

Returns the trial balance as at date (YYYY-MM-DD).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `date` | query | no | The date for the Trial Balance report e.g. 2018-03-31 |
| `paymentsOnly` | query | no | Return cash only basis for the Trial Balance report |

### `xero_report_aged_receivables`

`GET /Reports/AgedReceivablesByContact` · reads

Returns what one customer owes, aged into periods, for contactId; date is the as-at date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `contactId` | query | no | Unique identifier for a Contact |
| `date` | query | no | The date of the Aged Receivables By Contact report |
| `fromDate` | query | no | filter by the from date of the report e.g. 2021-02-01 |
| `toDate` | query | no | filter by the to date of the report e.g. 2021-02-28 |

### `xero_report_aged_payables`

`GET /Reports/AgedPayablesByContact` · reads

Returns what is owed to one supplier, aged into periods, for contactId; date is the as-at date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `contactId` | query | no | Unique identifier for a Contact |
| `date` | query | no | The date of the Aged Payables By Contact report |
| `fromDate` | query | no | filter by the from date of the report e.g. 2021-02-01 |
| `toDate` | query | no | filter by the to date of the report e.g. 2021-02-28 |

### `xero_report_bank_summary`

`GET /Reports/BankSummary` · reads

Returns each bank account’s opening balance, cash received, cash spent and closing balance between fromDate and toDate.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fromDate` | query | no | filter by the from date of the report e.g. 2021-02-01 |
| `toDate` | query | no | filter by the to date of the report e.g. 2021-02-28 |

## How does the server sign in?

OAuth 2.0 client credentials; token address `https://identity.xero.com/connect/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: A Single Organisation App’s client ID and secret from Xero’s My Apps (Just my organisation, client credentials), authorised once for your organisation, with only the read scopes below.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `https://identity.xero.com/connect/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `XERO_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `accounting.settings.read accounting.contacts.read accounting.invoices.read accounting.payments.read accounting.banktransactions.read accounting.reports.profitandloss.read accounting.reports.balancesheet.read accounting.reports.trialbalance.read accounting.reports.aged.read accounting.reports.banksummary.read`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `xero_get_organisation` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/xero/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"xero_get_organisation","arguments":{}}}'
```

The server makes `GET /Organisation` on Xero with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Xero's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Xero's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A client ID and secret of a Xero app that signs in with client credentials.** From 1 December 2026 Xero no longer lets anyone create a Custom Connection; existing ones keep working until September 2027. The replacement for a single company's own integration is a Single Organisation App ("Just my organisation" when creating the app at https://developer.xero.com/app/manage). Xero says client credentials need a paid plan and that only the organisation's owner can create the connection. Sources: https://developer.xero.com/documentation/guides/oauth2/custom-connections/ and https://developer.xero.com/faq/custom-integration
- **Read scopes only.** Select exactly the scopes in the definition's `scope`: `accounting.settings.read`, `accounting.contacts.read`, `accounting.invoices.read`, `accounting.payments.read`, `accounting.banktransactions.read` and the six `accounting.reports.*.read` scopes. These are Xero's granular scopes; the broad `accounting.transactions` style is being retired (until September 2027). Source: https://developer.xero.com/documentation/guides/oauth2/scopes

## How sign-in works

- `client_credentials` grant at `https://identity.xero.com/connect/token`, client ID and secret as HTTP Basic, the scopes in the body. The access token lasts 30 minutes and goes in `Authorization: Bearer`. Source: https://developer.xero.com/documentation/guides/oauth2/client-credentials

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Xero** tile.
2. Enter the address (`https://api.xero.com/api.xro/2.0` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "xero",
    "clientId": "…",
    "clientSecret": "${XERO_SECRET}"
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

## Connect Xero to Claude, ChatGPT, Gemini, Copilot and Grok

Once Xero's tools are in a deployed server (here named `xero`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/xero/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `xero_get_organisation` and so on, only those in the toolsets the key reaches.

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

### How to connect Xero to Claude

#### Claude Code

```bash
claude mcp add --transport http xero https://ontology.school.edu/<platform>/xero/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"xero": {"type": "http", "url": "https://ontology.school.edu/<platform>/xero/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Xero` and the URL `https://ontology.school.edu/<platform>/xero/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "xero": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/xero/mcp",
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
      "content": "Which tools do you have from Xero?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/xero/mcp",
      "name": "xero",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "xero"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Xero to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Xero today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Xero?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "xero",
      "server_url": "https://ontology.school.edu/<platform>/xero/mcp",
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
[mcp_servers.xero]
url = "https://ontology.school.edu/<platform>/xero/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Xero to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "xero": {
      "httpUrl": "https://ontology.school.edu/<platform>/xero/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" xero https://ontology.school.edu/<platform>/xero/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Xero?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "xero",
      "url": "https://ontology.school.edu/<platform>/xero/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Xero that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Xero to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "xero": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/xero/mcp",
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
copilot mcp add --transport http xero https://ontology.school.edu/<platform>/xero/mcp \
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
    "xero": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/xero/mcp",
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
    "xero": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/xero/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Xero`, a description and the URL `https://ontology.school.edu/<platform>/xero/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Xero to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Xero?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/xero/mcp",
      "server_label": "xero",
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
    server_url="https://ontology.school.edu/<platform>/xero/mcp",
    server_label="xero",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http xero https://ontology.school.edu/<platform>/xero/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.xero]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Xero that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Xero to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "xero": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/xero/mcp",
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
    "xero": {
      "url": "https://ontology.school.edu/<platform>/xero/mcp",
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

- **JSON needs an Accept header.** The Accounting API answers XML by default; JSON needs `Accept: application/json`. The host sends no Accept header (see "Host support needed"). Source: https://developer.xero.com/documentation/api/accounting/requests-and-responses
- **Tenant header.** Xero's FAQ says a custom connection does not need the `xero-tenant-id` header, because the token is bound to one organisation. Whether a Single Organisation App needs it was not confirmed.
- **Paging.** List endpoints take `page`, and `pageSize` (default 100, up to 1,000).
- **Rate limits.** 5 concurrent calls, 60 a minute and 1,000 a day per organisation on free plans, 5,000 a day on paid plans, 10,000 a minute across an app; a 429 carries `Retry-After`. Source: https://developer.xero.com/documentation/guides/oauth2/limits/
- **Aged receivables needs a contact.** `report_aged_receivables` (and payables) take a required `contactId`, per the spec.

## What was verified and how

- **All 15 operations, paths and parameters** come from Xero's own OpenAPI document, https://raw.githubusercontent.com/XeroAPI/Xero-OpenAPI/master/xero_accounting.yaml (version 21.0.0), read and filtered with the builder. `node scripts/library.mjs xero --check` passes with 15 endpoints.
- **All 15 tools are GET.** None creates or changes an invoice, payment, bank transaction or journal.
- Sign-in, scopes, limits and the Custom Connection retirement: the developer.xero.com pages linked above, read in a browser.
- **No live read was made.** No Xero account or token was used.

## Not verified

- Whether a Single Organisation App's token needs `xero-tenant-id` on each call.
- The JSON-versus-XML behaviour without an Accept header against the live API.
- That the Demo Company can be connected through a Single Organisation App with client credentials.

## Free test access

- A free developer account at https://developer.xero.com comes with the Demo Company for development. Client credentials are said to need a paid plan, so a free test may need the authorization code flow instead, which this definition does not use.

## Host support needed

- **An `Accept: application/json` header on every call**, without which Xero answers XML.
- **Possibly a `xero-tenant-id` header** holding the organisation ID, if a Single Organisation App needs it.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/XeroAPI/Xero-OpenAPI/master/xero_accounting.yaml (version 21.0.0)
