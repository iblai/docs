# How to connect Oracle NetSuite to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/oracle-netsuite.md`](https://github.com/iblai/ontology/blob/main/docs/systems/oracle-netsuite.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/oracle-netsuite.png" alt="Oracle NetSuite logo" width="56" height="56">

ibl.ai/ontology serves Oracle NetSuite as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Oracle NetSuite with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Oracle NetSuite tile picked under Systems, beside the HTTP API form it fills: name `oracle-netsuite`, a base URL of the shape `https://1234567.suitetalk.api.netsuite.com/services/rest`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/oracle-netsuite.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_customers` | `GET /record/v1/customer` | Lists customers: each item is only an id and a link, so read one with its get tool; q filters. |
| `get_customer` | `GET /record/v1/customer/{id}` | Returns one customer: name, contact details, terms, balance and credit limit. |
| `list_vendors` | `GET /record/v1/vendor` | Lists vendors: each item is only an id and a link, so read one with its get tool; q filters. |
| `get_vendor` | `GET /record/v1/vendor/{id}` | Returns one vendor: name, contact details, terms and balance. |
| `list_invoices` | `GET /record/v1/invoice` | Lists customer invoices: each item is only an id and a link, so read one with its get tool; q filters. |
| `get_invoice` | `GET /record/v1/invoice/{id}` | Returns one customer invoice: customer, dates, status, totals and, with expandSubResources, its lines. |
| `list_vendor_bills` | `GET /record/v1/vendorBill` | Lists vendor bills: each item is only an id and a link, so read one with its get tool; q filters. |
| `get_vendor_bill` | `GET /record/v1/vendorBill/{id}` | Returns one vendor bill: vendor, dates, status, totals and, with expandSubResources, its lines. |
| `list_sales_orders` | `GET /record/v1/salesOrder` | Lists sales orders: each item is only an id and a link, so read one with its get tool; q filters. |
| `list_purchase_orders` | `GET /record/v1/purchaseOrder` | Lists purchase orders: each item is only an id and a link, so read one with its get tool; q filters. |
| `list_accounts` | `GET /record/v1/account` | Lists the chart of accounts: each item is only an id and a link, so read one with its get tool; q filters. |
| `list_journal_entries` | `GET /record/v1/journalEntry` | Lists journal entries: each item is only an id and a link, so read one with its get tool; q filters. |
| `list_records` | `GET /record/v1/{recordType}` | Lists the records of any type, e.g. customerPayment, vendorPayment, creditMemo, employee or item: each item is only an id and a link; q filters. |
| `get_record` | `GET /record/v1/{recordType}/{id}` | Returns one record of any type, e.g. a sales order, purchase order, journal entry or account. |
| `list_record_types` | `GET /record/v1/metadata-catalog` | Lists the record types REST web services exposes in this account, custom records included. |

In a deployment each tool's name starts with the system's, e.g. `oracle_netsuite_list_customers`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `oracle_netsuite_list_customers`

`GET /record/v1/customer` · reads

Lists customers: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_get_customer`

`GET /record/v1/customer/{id}` · reads

Returns one customer: name, contact details, terms, balance and credit limit.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record’s internal ID. |
| `expandSubResources` | query | no | true to include sublists, such as an invoice’s lines, in full. |
| `fields` | query | no | The fields and sublists to return, comma-separated. |

### `oracle_netsuite_list_vendors`

`GET /record/v1/vendor` · reads

Lists vendors: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_get_vendor`

`GET /record/v1/vendor/{id}` · reads

Returns one vendor: name, contact details, terms and balance.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record’s internal ID. |
| `expandSubResources` | query | no | true to include sublists, such as an invoice’s lines, in full. |
| `fields` | query | no | The fields and sublists to return, comma-separated. |

### `oracle_netsuite_list_invoices`

`GET /record/v1/invoice` · reads

Lists customer invoices: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_get_invoice`

`GET /record/v1/invoice/{id}` · reads

Returns one customer invoice: customer, dates, status, totals and, with expandSubResources, its lines.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record’s internal ID. |
| `expandSubResources` | query | no | true to include sublists, such as an invoice’s lines, in full. |
| `fields` | query | no | The fields and sublists to return, comma-separated. |

### `oracle_netsuite_list_vendor_bills`

`GET /record/v1/vendorBill` · reads

Lists vendor bills: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_get_vendor_bill`

`GET /record/v1/vendorBill/{id}` · reads

Returns one vendor bill: vendor, dates, status, totals and, with expandSubResources, its lines.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record’s internal ID. |
| `expandSubResources` | query | no | true to include sublists, such as an invoice’s lines, in full. |
| `fields` | query | no | The fields and sublists to return, comma-separated. |

### `oracle_netsuite_list_sales_orders`

`GET /record/v1/salesOrder` · reads

Lists sales orders: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_list_purchase_orders`

`GET /record/v1/purchaseOrder` · reads

Lists purchase orders: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_list_accounts`

`GET /record/v1/account` · reads

Lists the chart of accounts: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_list_journal_entries`

`GET /record/v1/journalEntry` · reads

Lists journal entries: each item is only an id and a link, so read one with its get tool; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_list_records`

`GET /record/v1/{recordType}` · reads

Lists the records of any type, e.g. customerPayment, vendorPayment, creditMemo, employee or item: each item is only an id and a link; q filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `recordType` | path | yes | The record type’s REST name, as list_record_types gives it, e.g. creditMemo. |
| `q` | query | no | A filter on body fields: field, operator, value, joined by AND or OR, e.g. dateCreated ON_OR_AFTER "1/1/2026" or email START_WITH ana; only filterable body fields. |
| `limit` | query | no | Results per page, at most 1000; 1000 if left out. |
| `offset` | query | no | The first result’s index; a multiple of limit. |

### `oracle_netsuite_get_record`

`GET /record/v1/{recordType}/{id}` · reads

Returns one record of any type, e.g. a sales order, purchase order, journal entry or account.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `recordType` | path | yes | The record type’s REST name, e.g. salesOrder or journalEntry. |
| `id` | path | yes | The record’s internal ID. |
| `expandSubResources` | query | no | true to include sublists, such as an invoice’s lines, in full. |
| `fields` | query | no | The fields and sublists to return, comma-separated. |

### `oracle_netsuite_list_record_types`

`GET /record/v1/metadata-catalog` · reads

Lists the record types REST web services exposes in this account, custom records included.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `select` | query | no | Record types to list, comma-separated, e.g. customer,journalEntry. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `/services/rest/auth/oauth2/v1/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An OAuth 2.0 integration record’s client ID and secret, a refresh token from its authorization code grant issued to a read-only role, and your account ID in the base address.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `/services/rest/auth/oauth2/v1/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `ORACLE_NETSUITE_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `ORACLE_NETSUITE_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `oracle_netsuite_list_customers` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/oracle-netsuite/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"oracle_netsuite_list_customers","arguments":{}}}'
```

The server makes `GET /record/v1/customer` on Oracle NetSuite with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Oracle NetSuite's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Oracle NetSuite's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **REST web services and OAuth 2.0 turned on** in the account (Setup > Company > Enable Features > SuiteCloud: REST Web Services and OAuth 2.0). Named from NetSuite's setup; not confirmed on a page fetched for this note.
- **A read-only role** for the integration: View-level permissions on Customers, Vendors, Transactions (Invoice, Bills, Sales Order, Purchase Order, Make Journal Entry) and Accounts, plus the setup permissions REST Web Services and Log in using OAuth 2.0 Access Tokens. NetSuite enforces the role's permissions on every call, so a View-only role is what keeps the agent read-only.
- **An integration record:** Setup > Integration > Manage Integrations > New. On the Authentication subtab tick **Authorization Code Grant** (and, for the future host path below, **Client Credentials (Machine to Machine Grant)**), tick the **REST Web Services** scope, and enter an `https://` redirect URI. The client ID and secret are shown only the first time the record is saved. Source: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_157771733782.html
- **A refresh token,** from one run of the authorization code grant by a user signed in with the read-only role: authorize at `https://<accountID>.app.netsuite.com/app/login/oauth2/authorize.nl` with `response_type=code&client_id=…&redirect_uri=…&scope=rest_webservices&state=…`, then trade the code at the token endpoint (`grant_type=authorization_code`). Source for the token endpoint: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_158082518856.html; the authorize URL is from NetSuite's Step One page, not fetched for this note.
- **The account ID** for the base URL `https://<accountID>.suitetalk.api.netsuite.com/services/rest` (a sandbox ID like `1234567_SB1` is written `1234567-sb1` in the host). Example host form from https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_156414087576.html (`demo123.suitetalk.api.netsuite.com/services/rest/...`).

## How sign-in works

- **What this definition does today: the OAuth 2.0 refresh-token grant**, which the host supports:

  ```
  POST https://<accountID>.suitetalk.api.netsuite.com/services/rest/auth/oauth2/v1/token
  Authorization: Basic base64(CLIENT_ID:CLIENT_SECRET)
  Content-Type: application/x-www-form-urlencoded

  grant_type=refresh_token&refresh_token=<refresh token>
  ```

  The access token lasts 60 minutes (`expires_in` is always 3600). Source: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_158082518856.html

- **Its limit, stated plainly:** the refresh token expires. For public clients the validity is set on the integration record, 1 to 720 hours (default 48), and each refresh token is single-use with a new one returned. For a confidential client (client ID and secret, as here) the page's example answer carries no new refresh token, and an older NetSuite page gives seven days' validity. When it lapses the endpoint answers `invalid_grant` and a person must repeat the authorization code grant. Sources: the page above and https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_157771733782.html. So this path suits a trial, not unattended production use; see "Host support needed".

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Oracle NetSuite** tile.
2. Enter the address, of the shape `https://1234567.suitetalk.api.netsuite.com/services/rest` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "oracle-netsuite",
    "baseUrl": "https://1234567.suitetalk.api.netsuite.com/services/rest",
    "clientId": "…",
    "clientSecret": "${ORACLE_NETSUITE_SECRET}",
    "refreshToken": "${ORACLE_NETSUITE_REFRESH_TOKEN}"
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

## Connect Oracle NetSuite to Claude, ChatGPT, Gemini, Copilot and Grok

Once Oracle NetSuite's tools are in a deployed server (here named `oracle-netsuite`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/oracle-netsuite/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `oracle_netsuite_list_customers` and so on, only those in the toolsets the key reaches.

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

### How to connect Oracle NetSuite to Claude

#### Claude Code

```bash
claude mcp add --transport http oracle-netsuite https://ontology.school.edu/<platform>/oracle-netsuite/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"oracle-netsuite": {"type": "http", "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Oracle NetSuite` and the URL `https://ontology.school.edu/<platform>/oracle-netsuite/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "oracle-netsuite": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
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
      "content": "Which tools do you have from Oracle NetSuite?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
      "name": "oracle-netsuite",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "oracle-netsuite"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Oracle NetSuite to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Oracle NetSuite today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Oracle NetSuite?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "oracle_netsuite",
      "server_url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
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
[mcp_servers.oracle_netsuite]
url = "https://ontology.school.edu/<platform>/oracle-netsuite/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Oracle NetSuite to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "oracle-netsuite": {
      "httpUrl": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" oracle-netsuite https://ontology.school.edu/<platform>/oracle-netsuite/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Oracle NetSuite?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "oracle_netsuite",
      "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Oracle NetSuite that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Oracle NetSuite to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "oracle-netsuite": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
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
copilot mcp add --transport http oracle-netsuite https://ontology.school.edu/<platform>/oracle-netsuite/mcp \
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
    "oracle-netsuite": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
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
    "oracle-netsuite": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Oracle NetSuite`, a description and the URL `https://ontology.school.edu/<platform>/oracle-netsuite/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Oracle NetSuite to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Oracle NetSuite?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
      "server_label": "oracle_netsuite",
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
    server_url="https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
    server_label="oracle_netsuite",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http oracle-netsuite https://ontology.school.edu/<platform>/oracle-netsuite/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.oracle_netsuite]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Oracle NetSuite that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Oracle NetSuite to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "oracle-netsuite": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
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
    "oracle-netsuite": {
      "url": "https://ontology.school.edu/<platform>/oracle-netsuite/mcp",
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

- **Lists return IDs only.** A collection GET returns `items` holding just `id` and a `self` link, plus `count`, `hasMore`, `offset`, `totalResults`; read each record with its get tool. `limit` defaults to and tops out at 1000; `offset` must be a multiple of `limit`; at most 1000 pages (100,000 results without SuiteAnalytics Connect). Source: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_156414087576.html
- **Filtering (`q`)** works on body fields marked `x-ns-filterable`, with operators such as `START_WITH`, `IS`, `ON_OR_AFTER`, `BEFORE`, `GREATER_OR_EQUAL`, `ANY_OF`; values with spaces are quoted, dates are written `"1/1/2026"`, AND binds tighter than OR, and joins are not supported. Source: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_1545222128.html
- **Sublists** (invoice lines and the like) come as links unless `expandSubResources=true`; `fields` narrows the answer. Source: the REST API Browser entries for `GET /{record}/{id}` (below).
- **No SuiteQL tool.** SuiteQL (`POST /services/rest/query/v1/suiteql`) is the best way to read NetSuite in bulk, but NetSuite requires the header `Prefer: transient` on it, which the host cannot send today. Source: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_157909186990.html (per search-result summary; the page itself was not read in full).
- **Concurrency.** NetSuite governs concurrent web-services requests per account by its service tier and answers 429 past the limit; the exact numbers were not checked.
- **Version** is in the path (`record/v1`); record fields follow the account's release.

## What was verified and how

- **No public OpenAPI document.** Each account serves its own (`GET /record/v1/metadata-catalog` with `Accept: application/swagger+json`), which needs a sign-in, so every tool is an `extra` entry.
- **Every record path and query parameter** was checked against Oracle's NetSuite REST API Browser, Record API, release 2026.1: https://system.netsuite.com/help/helpcenter/en_US/APIs/REST_API_Browser/record/v1/2026.1/index.html (its content loads from `chunks/data00.part` … `data27.part` beside it, which were read). For each of customer, vendor, invoice, vendorBill, salesOrder, purchaseOrder, account and journalEntry it lists `GET /{record}` with `q`, `limit`, `offset` and `GET /{record}/{id}` with `expandSubResources`, `simpleEnumFormat`, `fields`; customerPayment, vendorPayment, creditMemo and employee follow the same pattern, which `list_records` and `get_record` rely on.
- **The metadata catalog** and its `select` parameter: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_1540810174.html
- **All 15 tools are GET.** None creates or changes an invoice, bill, payment or journal entry.
- `node scripts/library.mjs oracle-netsuite --check` passes.
- **No live read was made.**

## Not verified

- **No live call.**
- **The confidential-client refresh token's lifetime and whether it rotates** (see above).
- **The Enable Features path, the role permission names and the authorize URL** are from NetSuite's documentation set as commonly cited, not from pages fetched for this note.

## Free test access

- **None self-service.** NetSuite has no public free trial or sandbox. Customers can test in a sandbox account (a paid add-on) or a release-preview account; software partners get development accounts through the SuiteCloud Developer Network. Not confirmed on an Oracle page fetched for this note.

## Host support needed

- **For unattended use: OAuth 2.0 client credentials with a signed JWT assertion** (NetSuite's machine-to-machine flow). Exactly what the host would have to do:
  1. Hold a private key (RSA for PS256/384/512, or EC for ES256/384/512) whose certificate the customer uploads under Setup > Integration > OAuth 2.0 Client Credentials (M2M) Setup, mapping it to the integration record, a user and the read-only role; NetSuite returns a **Certificate ID**.
  2. For each token, build a JWT with header `typ: JWT`, `alg` one of `PS256`, `PS384`, `PS512`, `ES256`, `ES384`, `ES512`, `kid` = the Certificate ID; payload `iss` = the integration's client ID, `scope` = `rest_webservices`, `aud` = the token endpoint URL, `iat` = now, `exp` less than 60 minutes after `iat`; sign it with the private key. Source: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_162790605110.html
  3. Post `grant_type=client_credentials&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer&client_assertion=<jwt>` (form-encoded) to `https://<accountID>.suitetalk.api.netsuite.com/services/rest/auth/oauth2/v1/token`; the access token lasts 60 minutes and there is no refresh token. Source: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_162755359851.html
  - The host's `HostApiOAuth` has no grant for this and no place for a private key or certificate ID today.
- **Token-based authentication (OAuth 1.0a)**, NetSuite's older method, signs every request with HMAC-SHA256 from four secrets (consumer key and secret, token ID and secret) plus the account ID as realm; the host does not do per-request signing either. The M2M flow above is the better target.
- **For SuiteQL: a fixed extra header per endpoint** (`Prefer: transient`), which would let a `run_suiteql` tool be added.
