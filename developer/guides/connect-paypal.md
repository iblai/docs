# How to connect PayPal to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/paypal.md`](https://github.com/iblai/ontology/blob/main/docs/systems/paypal.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/paypal.png" alt="PayPal logo" width="56" height="56">

ibl.ai/ontology serves PayPal as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read PayPal with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The PayPal tile picked under Systems, beside the HTTP API form it fills: name `paypal`, base URL `https://api-m.paypal.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/paypal.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_transactions` | `GET /v1/reporting/transactions` | Lists the account’s transactions between start_date and end_date (RFC 3339, at most 31 days apart, within the last three years); fields=all returns payer, cart and shipping details too. |
| `get_balances` | `GET /v1/reporting/balances` | Returns the account’s balances by currency, now or as_of_time. |
| `list_invoices` | `GET /v2/invoicing/invoices` | Lists the account’s invoices. |
| `search_invoices` | `POST /v2/invoicing/search-invoices` | Finds invoices matching every criterion given; it changes nothing. Body: {"status": ["SENT", "UNPAID"], "recipient_email", "invoice_number", "due_date_range": {"start": "2026-01-01", "end": "2026-01-31"}}. |
| `get_invoice` | `GET /v2/invoicing/invoices/{invoice_id}` | Returns one invoice with its items, payments and refunds. |
| `list_disputes` | `GET /v1/customer/disputes` | Lists disputes in summary; start_time (within the last 180 days) and disputed_transaction_id cannot be used together; the next page’s token is in the answer’s links. |
| `get_dispute` | `GET /v1/customer/disputes/{id}` | Returns one dispute in full: reason, amount, messages, evidence and offers. |
| `get_capture` | `GET /v2/payments/captures/{capture_id}` | Returns one captured payment, with its fees and net amount. |
| `get_refund` | `GET /v2/payments/refunds/{refund_id}` | Returns one refund. |
| `get_authorization` | `GET /v2/payments/authorizations/{authorization_id}` | Returns one authorized payment and its status. |
| `get_order` | `GET /v2/checkout/orders/{id}` | Returns one order with its purchase units and payments. |
| `list_plans` | `GET /v1/billing/plans` | Lists subscription plans, for one product or all. |
| `get_plan` | `GET /v1/billing/plans/{id}` | Returns one subscription plan with its billing cycles and prices. |
| `get_subscription` | `GET /v1/billing/subscriptions/{id}` | Returns one subscription: its status, plan, subscriber and next billing time. |
| `list_subscription_transactions` | `GET /v1/billing/subscriptions/{id}/transactions` | Lists the payments made on a subscription between start_time and end_time (RFC 3339). |

In a deployment each tool's name starts with the system's, e.g. `paypal_list_transactions`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `paypal_list_transactions`

`GET /v1/reporting/transactions` · reads

Lists the account’s transactions between start_date and end_date (RFC 3339, at most 31 days apart, within the last three years); fields=all returns payer, cart and shipping details too.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `start_date` | query | no | Filters the transactions in the response by a start date and time, in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). Seconds are required. Fractional seconds are optional. |
| `end_date` | query | no | Filters the transactions in the response by an end date and time, in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). Seconds are required. Fractional seconds are optional. The maximum supported range is 31 days. |
| `transaction_id` | query | no | Filters the transactions in the response by a PayPal transaction ID. A valid transaction ID is 17 characters long, except for an order ID, which is 19 characters long.<blockquote>Note: A transaction ID is not unique in the report |
| `transaction_type` | query | no | Filters the transactions in the response by a PayPal transaction event code. See Transaction event codes. |
| `transaction_status` | query | no | Filters the transactions in the response by a PayPal transaction status code. Value is: `D`: PayPal or merchant rules denied the transaction. |
| `transaction_amount` | query | no | Filters the transactions in the response by a gross transaction amount range. Specify the range as `<start-range> TO <end-range>`, where `<start-range>` is the lower limit of the gross PayPal transaction amount and `<end-range>` is the upper limit of the gross transaction amount. Specify the amounts |
| `transaction_currency` | query | no | Filters the transactions in the response by a three-character ISO-4217 currency code for the PayPal transaction currency. |
| `balance_affecting_records_only` | query | no | Indicates whether the response includes only balance-impacting transactions or all transactions. Value is either:<ul><li><code>Y</code>. The default. The response includes only balance transactions.</li><li><code>N</code>. The response includes all transactions.</li></ul> |
| `fields` | query | no | Indicates which fields appear in the response. Value is a single field or a comma-separated list of fields. The <code>transaction_info</code> value returns only the transaction details in the response. To include all fields in the response, specify <code>fields=all</code>. Valid fields are:<ul><li>< |
| `page_size` | query | no | The number of items to return in the response. So, the combination of `page=1` and `page_size=20` returns the first 20 items. The combination of `page=2` and `page_size=20` returns the next 20 items. |
| `page` | query | no | The zero-relative start index of the entire list of items that are returned in the response. So, the combination of `page=1` and `page_size=20` returns the first 20 items. |

### `paypal_get_balances`

`GET /v1/reporting/balances` · reads

Returns the account’s balances by currency, now or as_of_time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `as_of_time` | query | no | List balances in the response at the date time provided, will return the last refreshed balance in the system when not provided. |
| `currency_code` | query | no | Filters the transactions in the response by a three-character ISO-4217 currency code for the PayPal transaction currency. |

### `paypal_list_invoices`

`GET /v2/invoicing/invoices` · reads

Lists the account’s invoices.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `page` | query | no | The page number to be retrieved, for the list of templates. So, a combination of `page=1` and `page_size=20` returns the first 20 templates. A combination of `page=2` and `page_size=20` returns the next 20 templates. |
| `page_size` | query | no | The maximum number of templates to return in the response. |
| `total_required` | query | no | Indicates whether the to show <code>total_pages</code> and <code>total_items</code> in the response. |
| `fields` | query | no | The fields to return in the response. Value is `all` or `none`. To return only the template name, ID, and default attributes, specify `none`. |

### `paypal_search_invoices`

`POST /v2/invoicing/search-invoices` · reads (a question sent as a POST, ticked as a read)

Finds invoices matching every criterion given; it changes nothing. Body: {"status": ["SENT", "UNPAID"], "recipient_email", "invoice_number", "due_date_range": {"start": "2026-01-01", "end": "2026-01-31"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `page` | query | no | The page number to be retrieved, for the list of templates. So, a combination of `page=1` and `page_size=20` returns the first 20 templates. A combination of `page=2` and `page_size=20` returns the next 20 templates. |
| `page_size` | query | no | The maximum number of templates to return in the response. |
| `total_required` | query | no | Indicates whether the to show <code>total_pages</code> and <code>total_items</code> in the response. |
| `body` | body | yes | The JSON body to send, as one object. |

### `paypal_get_invoice`

`GET /v2/invoicing/invoices/{invoice_id}` · reads

Returns one invoice with its items, payments and refunds.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `invoice_id` | path | yes | The ID of the draft invoice to delete. |

### `paypal_list_disputes`

`GET /v1/customer/disputes` · reads

Lists disputes in summary; start_time (within the last 180 days) and disputed_transaction_id cannot be used together; the next page’s token is in the answer’s links.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `start_time` | query | no | Filters the disputes in the response by a creation date and time. The start time must be within the last 180 days. Value is in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). For example, *`yyyy`*-*`MM`*-*`dd`*`T`*`HH`*:*`mm`*:*`ss`*.*`SSS`*`Z`.

You can spe |
| `disputed_transaction_id` | query | no | Filters the disputes in the response by a transaction, by ID.

You can specify either but not both the `start_time` and `disputed_transaction_id` query parameter. |
| `dispute_state` | query | no | Filters the disputes in the response by a state. Separate multiple values with a comma (`,`). When you specify more than one dispute_state, the response lists disputes that belong to any of the specified dispute_state. |
| `update_time_after` | query | no | The date and time when the dispute was last updated, in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). For example, *`yyyy`*-*`MM`*-*`dd`*`T`*`HH`*:*`mm`*:*`ss`*.*`SSS`*`Z`. update_time_after must be within the last 180 days and the default is the maximum time (180 |
| `update_time_before` | query | no | The date and time when the dispute was last updated, in [Internet date and time format](https://tools.ietf.org/html/rfc3339#section-5.6). For example, *`yyyy`*-*`MM`*-*`dd`*`T`*`HH`*:*`mm`*:*`ss`*.*`SSS`*`Z`. update_time_before must be within the last 180 days and the default is the current time. |
| `page_size` | query | no | Limits the number of disputes in the response to this value. |
| `next_page_token` | query | no | The token that describes the next page of results to fetch. The list disputes call returns this token in the HATEOAS links in the response. |

### `paypal_get_dispute`

`GET /v1/customer/disputes/{id}` · reads

Returns one dispute in full: reason, amount, messages, evidence and offers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the dispute for which to provide the supporting information. |

### `paypal_get_capture`

`GET /v2/payments/captures/{capture_id}` · reads

Returns one captured payment, with its fees and net amount.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `capture_id` | path | yes | The PayPal-generated ID for the captured payment for which to show details. |

### `paypal_get_refund`

`GET /v2/payments/refunds/{refund_id}` · reads

Returns one refund.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `refund_id` | path | yes | The PayPal-generated ID for the refund for which to show details. |

### `paypal_get_authorization`

`GET /v2/payments/authorizations/{authorization_id}` · reads

Returns one authorized payment and its status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `authorization_id` | path | yes | The ID of the authorized payment for which to show details. |

### `paypal_get_order`

`GET /v2/checkout/orders/{id}` · reads

Returns one order with its purchase units and payments.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the order for which to show details. |
| `fields` | query | no | A comma-separated list of fields that should be returned for the order. Valid filter field is `payment_source`. |

### `paypal_list_plans`

`GET /v1/billing/plans` · reads

Lists subscription plans, for one product or all.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `product_id` | query | no | Filters the response by a Product ID. |
| `page_size` | query | no | The number of items to return in the response. |
| `page` | query | no | A non-zero integer which is the start index of the entire list of items to return in the response. The combination of `page=1` and `page_size=20` returns the first 20 items. The combination of `page=2` and `page_size=20` returns the next 20 items. |
| `total_required` | query | no | Indicates whether to show the total count in the response. |

### `paypal_get_plan`

`GET /v1/billing/plans/{id}` · reads

Returns one subscription plan with its billing cycles and prices.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the subscription. |

### `paypal_get_subscription`

`GET /v1/billing/subscriptions/{id}` · reads

Returns one subscription: its status, plan, subscriber and next billing time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the subscription. |
| `fields` | query | no | List of fields that are to be returned in the response. Possible value for fields are last_failed_payment and plan. |

### `paypal_list_subscription_transactions`

`GET /v1/billing/subscriptions/{id}/transactions` · reads

Lists the payments made on a subscription between start_time and end_time (RFC 3339).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the subscription. |
| `start_time` | query | no | The start time of the range of transactions to list. |
| `end_time` | query | no | The end time of the range of transactions to list. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `/v1/oauth2/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: A REST app’s client ID and secret from the PayPal Developer Dashboard, under Apps & Credentials, Live, with Transaction search turned on.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `/v1/oauth2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `PAYPAL_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `paypal_list_transactions` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/paypal/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"paypal_list_transactions","arguments":{}}}'
```

The server makes `GET /v1/reporting/transactions` on PayPal with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<PayPal's JSON answer, as text>"
      }
    ]
  }
}
```

The text is PayPal's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A REST app's client ID and secret, live.** The PayPal Business account owner logs in to the PayPal Developer Dashboard (https://developer.paypal.com/dashboard/), opens **Apps & Credentials**, switches to **Live**, and either uses the default application or chooses **Create App**. They copy the client ID and the secret. Source: https://developer.paypal.com/api/rest/ ("Get client ID and secret").
- **Turn on Transaction search.** In the same app's settings, tick **Transaction search** under the app's features and save; `list_transactions` and `get_balances` need it. The OpenAPI document names the scopes it brings: `https://uri.paypal.com/services/reporting/search/read` and `.../reporting/balances/read`. A token issued before the change does not carry the new scope; a new token is needed.
- **No read-only credential exists.** A PayPal REST app's client credentials can call every API the app is enabled for, including ones that move money. The tools in this definition are all reads, but the credential itself is not restricted: the customer should create a dedicated app for this purpose and turn off every feature it does not need (for example Payouts).
- **Base URL.** Live is `https://api-m.paypal.com`; the sandbox is `https://api-m.sandbox.paypal.com` (both from the `servers` of each OpenAPI document).

## How sign-in works

- **OAuth 2.0 client credentials**, which the host supports as is:

  ```
  POST https://api-m.paypal.com/v1/oauth2/token
  Authorization: Basic base64(CLIENT_ID:CLIENT_SECRET)
  Content-Type: application/x-www-form-urlencoded

  grant_type=client_credentials
  ```

- The answer carries `access_token` and `expires_in` in seconds (the example shows 31668, about 8.8 hours). The host sends `Authorization: Bearer <access_token>` and asks again when it nears expiry. Source: https://developer.paypal.com/api/rest/authentication/

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **PayPal** tile.
2. Enter the address (`https://api-m.paypal.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "paypal",
    "clientId": "…",
    "clientSecret": "${PAYPAL_SECRET}"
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

## Connect PayPal to Claude, ChatGPT, Gemini, Copilot and Grok

Once PayPal's tools are in a deployed server (here named `paypal`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/paypal/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `paypal_list_transactions` and so on, only those in the toolsets the key reaches.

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

### How to connect PayPal to Claude

#### Claude Code

```bash
claude mcp add --transport http paypal https://ontology.school.edu/<platform>/paypal/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"paypal": {"type": "http", "url": "https://ontology.school.edu/<platform>/paypal/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `PayPal` and the URL `https://ontology.school.edu/<platform>/paypal/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "paypal": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/paypal/mcp",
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
      "content": "Which tools do you have from PayPal?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/paypal/mcp",
      "name": "paypal",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "paypal"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect PayPal to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect PayPal today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PayPal?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "paypal",
      "server_url": "https://ontology.school.edu/<platform>/paypal/mcp",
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
[mcp_servers.paypal]
url = "https://ontology.school.edu/<platform>/paypal/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect PayPal to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "paypal": {
      "httpUrl": "https://ontology.school.edu/<platform>/paypal/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" paypal https://ontology.school.edu/<platform>/paypal/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PayPal?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "paypal",
      "url": "https://ontology.school.edu/<platform>/paypal/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting PayPal that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect PayPal to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "paypal": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/paypal/mcp",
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
copilot mcp add --transport http paypal https://ontology.school.edu/<platform>/paypal/mcp \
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
    "paypal": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/paypal/mcp",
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
    "paypal": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/paypal/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `PayPal`, a description and the URL `https://ontology.school.edu/<platform>/paypal/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect PayPal to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PayPal?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/paypal/mcp",
      "server_label": "paypal",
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
    server_url="https://ontology.school.edu/<platform>/paypal/mcp",
    server_label="paypal",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http paypal https://ontology.school.edu/<platform>/paypal/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.paypal]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting PayPal that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect PayPal to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "paypal": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/paypal/mcp",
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
    "paypal": {
      "url": "https://ontology.school.edu/<platform>/paypal/mcp",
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

- **Transaction search:** `start_date` and `end_date` are RFC 3339 with seconds, at most 31 days apart; only the last three years are searchable; a transaction can take up to three hours to appear. `page_size` is 1 to 500 (default 100), `page` starts at 1. Filtering by any optional parameter empties `ending_balance`. Source: the parameter and operation descriptions in https://raw.githubusercontent.com/paypal/paypal-rest-api-specifications/main/openapi/reporting_transactions_v1.json
- **Invoices:** `page_size` 1 to 100 (default 20), `page` 1 to 1000. `search_invoices` is a POST that only reads; it takes up to five statuses and date ranges as `{"start": "YYYY-MM-DD", "end": "YYYY-MM-DD"}`. Source: invoicing_v2.json in the same repository.
- **Disputes:** `start_time` must be within the last 180 days and cannot be combined with `disputed_transaction_id`. The next page is a `next_page_token` taken from the answer's HATEOAS links. Source: customer_disputes_v1.json.
- **No per-object list for captures, refunds or orders.** PayPal offers no list endpoint for them; find their IDs through `list_transactions` (the transaction ID of a capture is the capture ID) or an invoice's payments.
- **Rate limits:** PayPal does not publish numeric limits; it answers 429 `RATE_LIMIT_REACHED` when they are passed. Not confirmed on a page fetched for this note.

## What was verified and how

- **Every path and query parameter** comes from PayPal's own OpenAPI documents in https://github.com/paypal/paypal-rest-api-specifications (files reporting_transactions_v1, invoicing_v2, customer_disputes_v1, payments_payment_v2, checkout_orders_v2, billing_subscriptions_v1), read by `node scripts/library.mjs paypal --check`, which passes.
- **All 15 tools read.** 14 are GET; `search_invoices` is a POST marked in `ask` as a question. None captures, refunds, pays out or creates an invoice.
- **Token request and lifetime:** https://developer.paypal.com/api/rest/authentication/
- **Credential steps:** https://developer.paypal.com/api/rest/
- **Paging limits and scopes:** read from the OpenAPI documents' parameter schemas and `securitySchemes`.
- **No live read was made.** No PayPal account or credential was used.

## Not verified

- **The Transaction search checkbox.** PayPal's former integration guide for it (https://developer.paypal.com/docs/integration/direct/transaction-search/) now answers 404; the step is described here from search-result summaries of that guide and from the scope names in the OpenAPI document, not from a PayPal page read in full. Third-party guides report that the new scope can take hours to reach a token.
- **Rate limits** and whether an app can have Payouts and other money-moving features turned off entirely.
- **No live call** to any endpoint.

## Free test access

- **Free sandbox.** A free PayPal developer account comes with a sandbox business and a sandbox personal account and sandbox app credentials; calls go to `https://api-m.sandbox.paypal.com`. Sign up at https://developer.paypal.com/ (Log in to Dashboard, then sign up). Sandbox accounts are under Testing Tools, Sandbox Accounts. Source: https://developer.paypal.com/api/rest/

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/paypal/paypal-rest-api-specifications/main/openapi/reporting_transactions_v1.json (version 1.9)
- https://raw.githubusercontent.com/paypal/paypal-rest-api-specifications/main/openapi/invoicing_v2.json (version 2.6)
- https://raw.githubusercontent.com/paypal/paypal-rest-api-specifications/main/openapi/customer_disputes_v1.json (version 1.11)
- https://raw.githubusercontent.com/paypal/paypal-rest-api-specifications/main/openapi/payments_payment_v2.json (version 2.12)
- https://raw.githubusercontent.com/paypal/paypal-rest-api-specifications/main/openapi/checkout_orders_v2.json (version 2.32)
- https://raw.githubusercontent.com/paypal/paypal-rest-api-specifications/main/openapi/billing_subscriptions_v1.json (version 1.8)
