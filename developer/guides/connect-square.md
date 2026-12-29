# How to connect Square to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/square.md`](https://github.com/iblai/ontology/blob/main/docs/systems/square.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/square.png" alt="Square logo" width="56" height="56">

ibl.ai/ontology serves Square as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Square with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Square tile picked under Systems, beside the HTTP API form it fills: name `square`, base URL `https://connect.squareup.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/square.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_locations` | `GET /v2/locations` | Lists the seller’s locations, with their IDs, addresses, currency and status; most other tools filter by a location ID. |
| `list_payments` | `GET /v2/payments` | Lists payments, newest first by default; begin_time and end_time are RFC 3339 and default to the last year; without location_id only the main location’s; the answer’s cursor fetches the next page. |
| `get_payment` | `GET /v2/payments/{payment_id}` | Returns one payment: amount, fees, card details, status and the order it paid for. |
| `list_refunds` | `GET /v2/refunds` | Lists refunds of payments; begin_time and end_time are RFC 3339; the answer’s cursor fetches the next page. |
| `search_orders` | `POST /v2/orders/search` | Finds orders at up to 10 locations; it changes nothing. Body: {"location_ids": ["<location ID>"], "query": {"filter": {"state_filter": {"states": ["COMPLETED"]}, "date_time_filter": {"closed_at": {"start_at": "2026-01-01T00:00:00Z"}}}, "sort": {"sort_field": "CLOSED_AT", "sort_order": "DESC"}}, "limit": 50, "cursor"}. |
| `get_order` | `GET /v2/orders/{order_id}` | Returns one order with its line items, taxes, discounts, tenders and fulfillments. |
| `list_customers` | `GET /v2/customers` | Lists customer profiles in the seller’s directory; the answer’s cursor fetches the next page. |
| `search_customers` | `POST /v2/customers/search` | Finds customer profiles; it changes nothing. Body: {"query": {"filter": {"email_address": {"fuzzy": "rivera"}}}, "limit": 50, "cursor"}; phone_number, created_at and group_ids filter too. |
| `get_customer` | `GET /v2/customers/{customer_id}` | Returns one customer profile: name, contact details, groups and notes. |
| `list_catalog` | `GET /v2/catalog/list` | Lists catalog objects; types narrows to a comma-separated list such as ITEM,CATEGORY,DISCOUNT,TAX; the answer’s cursor fetches the next page. |
| `get_catalog_object` | `GET /v2/catalog/object/{object_id}` | Returns one catalog object, such as an item with its variations; include_related_objects=true brings its categories, taxes and images along. |
| `get_inventory_counts` | `POST /v2/inventory/counts/batch-retrieve` | Returns current stock counts; it changes nothing. Body: {"catalog_object_ids": ["<item variation ID>"], "location_ids": ["<location ID>"], "states": ["IN_STOCK"], "cursor"}. |
| `list_invoices` | `GET /v2/invoices` | Lists the invoices of one location, given by location_id; the answer’s cursor fetches the next page. |
| `get_invoice` | `GET /v2/invoices/{invoice_id}` | Returns one invoice with its payment requests, recipient and status. |
| `list_payouts` | `GET /v2/payouts` | Lists payouts to the seller’s bank account; begin_time and end_time are RFC 3339; the answer’s cursor fetches the next page. |
| `list_payout_entries` | `GET /v2/payouts/{payout_id}/payout-entries` | Lists the entries a payout is made of: the payments, refunds and fees it settled. |

In a deployment each tool's name starts with the system's, e.g. `square_list_locations`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `square_list_locations`

`GET /v2/locations` · reads

Lists the seller’s locations, with their IDs, addresses, currency and status; most other tools filter by a location ID.

It takes no parameters.

### `square_list_payments`

`GET /v2/payments` · reads

Lists payments, newest first by default; begin_time and end_time are RFC 3339 and default to the last year; without location_id only the main location’s; the answer’s cursor fetches the next page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `begin_time` | query | no | Indicates the start of the time range to retrieve payments for, in RFC 3339 format. The range is determined using the `created_at` field for each Payment. Inclusive. Default: The current time minus one year. |
| `end_time` | query | no | Indicates the end of the time range to retrieve payments for, in RFC 3339 format. The range is determined using the `created_at` field for each Payment. Default: The current time. |
| `sort_order` | query | no | The order in which results are listed by `ListPaymentsRequest.sort_field`: - `ASC` - Oldest to newest. - `DESC` - Newest to oldest (default). |
| `location_id` | query | no | Limit results to the location supplied. By default, results are returned for the default (main) location associated with the seller. |
| `total` | query | no | The exact amount in the `total_money` for a payment. |
| `last_4` | query | no | The last four digits of a payment card. |
| `card_brand` | query | no | The brand of the payment card (for example, VISA). |
| `limit` | query | no | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. The default value of 100 is also the maximum allowed value. If the provided value is greater than 100, it is ignored and the default value is used instead. |
| `cursor` | query | no | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

### `square_get_payment`

`GET /v2/payments/{payment_id}` · reads

Returns one payment: amount, fees, card details, status and the order it paid for.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `payment_id` | path | yes | A unique ID for the desired payment. |

### `square_list_refunds`

`GET /v2/refunds` · reads

Lists refunds of payments; begin_time and end_time are RFC 3339; the answer’s cursor fetches the next page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `begin_time` | query | no | Indicates the start of the time range to retrieve each `PaymentRefund` for, in RFC 3339 format. The range is determined using the `created_at` field for each `PaymentRefund`. Default: The current time minus one year. |
| `end_time` | query | no | Indicates the end of the time range to retrieve each `PaymentRefund` for, in RFC 3339 format. The range is determined using the `created_at` field for each `PaymentRefund`. Default: The current time. |
| `sort_order` | query | no | The order in which results are listed by `PaymentRefund.created_at`: - `ASC` - Oldest to newest. - `DESC` - Newest to oldest (default). |
| `location_id` | query | no | Limit results to the location supplied. By default, results are returned for all locations associated with the seller. |
| `status` | query | no | If provided, only refunds with the given status are returned. For a list of refund status values, see PaymentRefund. Default: If omitted, refunds are returned regardless of their status. |
| `source_type` | query | no | If provided, only returns refunds whose payments have the indicated source type. Current values include `CARD`, `BANK_ACCOUNT`, `WALLET`, `CASH`, and `EXTERNAL`. For information about these payment source types, see [Take Payments](https://developer.squareup.com/docs/payments-api/take-payments). Def |
| `limit` | query | no | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. If the supplied value is greater than 100, no more than 100 results are returned. Default: 100 |
| `cursor` | query | no | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

### `square_search_orders`

`POST /v2/orders/search` · reads (a question sent as a POST, ticked as a read)

Finds orders at up to 10 locations; it changes nothing. Body: {"location_ids": ["<location ID>"], "query": {"filter": {"state_filter": {"states": ["COMPLETED"]}, "date_time_filter": {"closed_at": {"start_at": "2026-01-01T00:00:00Z"}}}, "sort": {"sort_field": "CLOSED_AT", "sort_order": "DESC"}}, "limit": 50, "cursor"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `square_get_order`

`GET /v2/orders/{order_id}` · reads

Returns one order with its line items, taxes, discounts, tenders and fulfillments.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `order_id` | path | yes | The ID of the order to retrieve. |

### `square_list_customers`

`GET /v2/customers` · reads

Lists customer profiles in the seller’s directory; the answer’s cursor fetches the next page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | The maximum number of results to return in a single page. This limit is advisory. The response might contain more or fewer results. If the specified limit is less than 1 or greater than 100, Square returns a `400 VALUE_TOO_LOW` or `400 VALUE_TOO_HIGH` error. The default value is 100. For more inform |
| `sort_field` | query | no | Indicates how customers should be sorted. The default value is `DEFAULT`. |
| `sort_order` | query | no | Indicates whether customers should be sorted in ascending (`ASC`) or descending (`DESC`) order. The default value is `ASC`. |
| `cursor` | query | no | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for your original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

### `square_search_customers`

`POST /v2/customers/search` · reads (a question sent as a POST, ticked as a read)

Finds customer profiles; it changes nothing. Body: {"query": {"filter": {"email_address": {"fuzzy": "rivera"}}}, "limit": 50, "cursor"}; phone_number, created_at and group_ids filter too.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `square_get_customer`

`GET /v2/customers/{customer_id}` · reads

Returns one customer profile: name, contact details, groups and notes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `customer_id` | path | yes | The ID of the customer to retrieve. |

### `square_list_catalog`

`GET /v2/catalog/list` · reads

Lists catalog objects; types narrows to a comma-separated list such as ITEM,CATEGORY,DISCOUNT,TAX; the answer’s cursor fetches the next page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `types` | query | no | An optional case-insensitive, comma-separated list of object types to retrieve. The valid values are defined in the CatalogObjectType enum, for example, `ITEM`, `ITEM_VARIATION`, `CATEGORY`, `DISCOUNT`, `TAX`, `MODIFIER`, `MODIFIER_LIST`, `IMAGE`, etc. If this is unspecif |
| `cursor` | query | no | The pagination cursor returned in the previous response. Leave unset for an initial request. The page size is currently set to be 100. See [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination) for more information. |

### `square_get_catalog_object`

`GET /v2/catalog/object/{object_id}` · reads

Returns one catalog object, such as an item with its variations; include_related_objects=true brings its categories, taxes and images along.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `object_id` | path | yes | The object ID of any type of catalog objects to be retrieved. |
| `include_related_objects` | query | no | If `true`, the response will include additional objects that are related to the requested objects. Related objects are defined as any objects referenced by ID by the results in the `objects` field of the response. These objects are put in the `related_objects` field. Setting this to `true` is helpfu |

### `square_get_inventory_counts`

`POST /v2/inventory/counts/batch-retrieve` · reads (a question sent as a POST, ticked as a read)

Returns current stock counts; it changes nothing. Body: {"catalog_object_ids": ["<item variation ID>"], "location_ids": ["<location ID>"], "states": ["IN_STOCK"], "cursor"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `square_list_invoices`

`GET /v2/invoices` · reads

Lists the invoices of one location, given by location_id; the answer’s cursor fetches the next page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `location_id` | query | no | The ID of the location for which to list invoices. |
| `limit` | query | no | The maximum number of invoices to return (200 is the maximum `limit`). If not provided, the server uses a default limit of 100 invoices. |
| `cursor` | query | no | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for your original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). |

### `square_get_invoice`

`GET /v2/invoices/{invoice_id}` · reads

Returns one invoice with its payment requests, recipient and status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `invoice_id` | path | yes | The ID of the invoice to retrieve. |

### `square_list_payouts`

`GET /v2/payouts` · reads

Lists payouts to the seller’s bank account; begin_time and end_time are RFC 3339; the answer’s cursor fetches the next page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `location_id` | query | no | The ID of the location for which to list the payouts. By default, payouts are returned for the default (main) location associated with the seller. |
| `status` | query | no | If provided, only payouts with the given status are returned. |
| `begin_time` | query | no | The timestamp for the beginning of the payout creation time, in RFC 3339 format. Inclusive. Default: The current time minus one year. |
| `end_time` | query | no | The timestamp for the end of the payout creation time, in RFC 3339 format. Default: The current time. |
| `sort_order` | query | no | The order in which payouts are listed. |
| `limit` | query | no | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. The default value of 100 is also the maximum allowed value. If the provided value is greater than 100, it is ignored and the default value is used instead. |
| `cursor` | query | no | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). If request parameters change betw |

### `square_list_payout_entries`

`GET /v2/payouts/{payout_id}/payout-entries` · reads

Lists the entries a payout is made of: the payments, refunds and fees it settled.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `payout_id` | path | yes | The ID of the payout to retrieve the information for. |
| `sort_order` | query | no | The order in which payout entries are listed. |
| `limit` | query | no | The maximum number of results to be returned in a single page. It is possible to receive fewer results than the specified limit on a given page. The default value of 100 is also the maximum allowed value. If the provided value is greater than 100, it is ignored and the default value is used instead. |
| `cursor` | query | no | A pagination cursor returned by a previous call to this endpoint. Provide this cursor to retrieve the next set of results for the original query. For more information, see [Pagination](https://developer.squareup.com/docs/build-basics/common-api-patterns/pagination). If request parameters change betw |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A production access token from the Square Developer Console, under your app’s Credentials; use connect.squareupsandbox.com and the sandbox token to try it first.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `SQUARE_API_KEY`; the stored definition keeps only `Authorization: Bearer ${SQUARE_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `square_list_locations` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/square/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"square_list_locations","arguments":{}}}'
```

The server makes `GET /v2/locations` on Square with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Square's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Square's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A Square access token**, sent as `Authorization: Bearer`. For one seller's own account, the production access token of an application in the Developer Console (https://developer.squareup.com/apps) works; it carries the full permissions of that account. Square's OAuth flow issues tokens limited to chosen permissions, and the read-only set this definition needs is `MERCHANT_PROFILE_READ`, `PAYMENTS_READ`, `ORDERS_READ`, `CUSTOMERS_READ`, `ITEMS_READ`, `INVENTORY_READ`, and `INVOICES_READ`, the permissions the spec names on these operations; the spec names none on the two payout operations, and Square's payouts guide was not opened to confirm `PAYOUTS_READ`. Recommend a token limited to those where the seller can get one.

## How sign-in works

- A fixed bearer token in `Authorization: Bearer <token>`. OAuth tokens from Square's code flow expire and need refreshing; this definition does not do that, so a token that expires must be replaced by hand.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Square** tile.
2. Enter the address (`https://connect.squareup.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "square",
    "key": "${SQUARE_KEY}"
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

## Connect Square to Claude, ChatGPT, Gemini, Copilot and Grok

Once Square's tools are in a deployed server (here named `square`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/square/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `square_list_locations` and so on, only those in the toolsets the key reaches.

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

### How to connect Square to Claude

#### Claude Code

```bash
claude mcp add --transport http square https://ontology.school.edu/<platform>/square/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"square": {"type": "http", "url": "https://ontology.school.edu/<platform>/square/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Square` and the URL `https://ontology.school.edu/<platform>/square/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "square": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/square/mcp",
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
      "content": "Which tools do you have from Square?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/square/mcp",
      "name": "square",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "square"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Square to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Square today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Square?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "square",
      "server_url": "https://ontology.school.edu/<platform>/square/mcp",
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
[mcp_servers.square]
url = "https://ontology.school.edu/<platform>/square/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Square to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "square": {
      "httpUrl": "https://ontology.school.edu/<platform>/square/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" square https://ontology.school.edu/<platform>/square/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Square?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "square",
      "url": "https://ontology.school.edu/<platform>/square/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Square that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Square to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "square": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/square/mcp",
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
copilot mcp add --transport http square https://ontology.school.edu/<platform>/square/mcp \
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
    "square": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/square/mcp",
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
    "square": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/square/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Square`, a description and the URL `https://ontology.school.edu/<platform>/square/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Square to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Square?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/square/mcp",
      "server_label": "square",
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
    server_url="https://ontology.school.edu/<platform>/square/mcp",
    server_label="square",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http square https://ontology.school.edu/<platform>/square/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.square]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Square that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Square to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "square": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/square/mcp",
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
    "square": {
      "url": "https://ontology.school.edu/<platform>/square/mcp",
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

- **Searches are POSTs that only read.** `search_orders`, `search_customers` and `get_inventory_counts` are POSTs with a JSON body; they change nothing and are listed in `ask`.
- **Orders search** takes at most 10 `location_ids`; filtering on `closed_at` needs `sort_field` `CLOSED_AT`.
- **Payments without a location** return only the main location's payments.
- **Paging** is by `cursor`, in the query for GET lists and in the body for searches.
- **Versioning.** The host sends no `Square-Version` header; Square is understood to answer such calls at the application's API version set in the Developer Console (not confirmed, see below).
- Base address `https://connect.squareup.com`; sandbox `https://connect.squareupsandbox.com`.

## What was verified and how

- **All 16 operations, paths, parameters and the permissions above** (each operation's `security` entry) come from Square's OpenAPI document, https://raw.githubusercontent.com/square/connect-api-specification/master/api.json (OpenAPI 3.0.0), filtered with the builder. `node scripts/library.mjs square --check` passes with 16 endpoints.
- **No tool creates, changes or cancels a payment, refund, order, invoice or payout.** Thirteen are GETs; the three POSTs are searches.
- **No live read was made.** No Square account or token was used.

## Not verified

- The permission the payout operations need.
- Square's rate limits: the spec states none and no limits page was opened.
- The `Square-Version` default behaviour was not read from a current Square page.
- The sandbox base address was not opened.

## Free test access

- A free Square Developer account, with sandbox test accounts: https://developer.squareup.com/us/en (sign up from there). The sign-up flow itself was not opened.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/square/connect-api-specification/master/api.json (version 2.0)
