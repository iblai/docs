# How to connect Shopify to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/shopify.md`](https://github.com/iblai/ontology/blob/main/docs/systems/shopify.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/shopify.png" alt="Shopify logo" width="56" height="56">

ibl.ai/ontology serves Shopify as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Shopify with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Shopify tile picked under Systems, beside the HTTP API form it fills: name `shopify`, a base URL of the shape `https://your-store.myshopify.com/admin/api/2026-10`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/shopify.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_shop` | `GET /shop.json` | Returns the store’s configuration: name, domain, currency, time zone, plan and address. |
| `list_orders` | `GET /orders.json` | Lists orders, 50 to a page or up to 250 by limit; status defaults to open, so pass any for every order; only the last 60 days unless the app has read_all_orders. Page with since_id set to the last order’s id. |
| `get_order` | `GET /orders/{order_id}.json` | Returns one order with its line items, customer, addresses, discounts, taxes, shipping lines and fulfillments. |
| `count_orders` | `GET /orders/count.json` | Counts the orders that match; status defaults to open, so pass any to count every order. |
| `list_order_transactions` | `GET /orders/{order_id}/transactions.json` | Lists the payment transactions on one order: authorizations, captures, sales, voids and refunds, with gateway and amounts. |
| `list_order_refunds` | `GET /orders/{order_id}/refunds.json` | Lists the refunds on one order, with the line items and amounts refunded. |
| `list_customers` | `GET /customers.json` | Lists customers, 50 to a page or up to 250 by limit; page with since_id set to the last customer’s id. |
| `search_customers` | `GET /customers/search.json` | Searches customers by field:value, e.g. email:ana@example.com, last_name:Rivera or tag:wholesale; a field Shopify does not support returns every customer. |
| `get_customer` | `GET /customers/{customer_id}.json` | Returns one customer: names, email, phone, addresses, order count, amount spent and tags. |
| `list_customer_orders` | `GET /customers/{customer_id}/orders.json` | Lists one customer’s orders; status defaults to open, so pass any for every order. |
| `count_customers` | `GET /customers/count.json` | Counts customers, optionally created or updated within a range. |
| `list_locations` | `GET /locations.json` | Lists the store’s locations: shops, warehouses and pop-ups, with their IDs and addresses. |
| `list_inventory_levels` | `GET /inventory_levels.json` | Lists available stock by inventory item and location; give inventory_item_ids, location_ids or both (up to 50 IDs each, comma-separated). |

In a deployment each tool's name starts with the system's, e.g. `shopify_get_shop`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `shopify_get_shop`

`GET /shop.json` · reads

Returns the store’s configuration: name, domain, currency, time zone, plan and address.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fields` | query | no | The fields to return, comma-separated. |

### `shopify_list_orders`

`GET /orders.json` · reads

Lists orders, 50 to a page or up to 250 by limit; status defaults to open, so pass any for every order; only the last 60 days unless the app has read_all_orders. Page with since_id set to the last order’s id.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `status` | query | no | open (the default), closed, cancelled or any. |
| `financial_status` | query | no | — |
| `fulfillment_status` | query | no | — |
| `created_at_min` | query | no | ISO 8601, e.g. 2026-01-01T00:00:00-05:00. |
| `created_at_max` | query | no | — |
| `updated_at_min` | query | no | — |
| `updated_at_max` | query | no | — |
| `processed_at_min` | query | no | — |
| `processed_at_max` | query | no | — |
| `name` | query | no | — |
| `ids` | query | no | — |
| `since_id` | query | no | Only orders after this ID; set to the last id of the page before. |
| `limit` | query | no | — |
| `fields` | query | no | — |

### `shopify_get_order`

`GET /orders/{order_id}.json` · reads

Returns one order with its line items, customer, addresses, discounts, taxes, shipping lines and fulfillments.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `order_id` | path | yes | — |
| `fields` | query | no | — |

### `shopify_count_orders`

`GET /orders/count.json` · reads

Counts the orders that match; status defaults to open, so pass any to count every order.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `status` | query | no | — |
| `financial_status` | query | no | — |
| `fulfillment_status` | query | no | — |
| `created_at_min` | query | no | — |
| `created_at_max` | query | no | — |
| `updated_at_min` | query | no | — |
| `updated_at_max` | query | no | — |

### `shopify_list_order_transactions`

`GET /orders/{order_id}/transactions.json` · reads

Lists the payment transactions on one order: authorizations, captures, sales, voids and refunds, with gateway and amounts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `order_id` | path | yes | — |
| `fields` | query | no | — |
| `in_shop_currency` | query | no | — |
| `since_id` | query | no | — |

### `shopify_list_order_refunds`

`GET /orders/{order_id}/refunds.json` · reads

Lists the refunds on one order, with the line items and amounts refunded.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `order_id` | path | yes | — |
| `fields` | query | no | — |
| `in_shop_currency` | query | no | — |
| `limit` | query | no | — |

### `shopify_list_customers`

`GET /customers.json` · reads

Lists customers, 50 to a page or up to 250 by limit; page with since_id set to the last customer’s id.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | — |
| `created_at_min` | query | no | — |
| `created_at_max` | query | no | — |
| `updated_at_min` | query | no | — |
| `updated_at_max` | query | no | — |
| `since_id` | query | no | — |
| `limit` | query | no | — |
| `fields` | query | no | — |

### `shopify_search_customers`

`GET /customers/search.json` · reads

Searches customers by field:value, e.g. email:ana@example.com, last_name:Rivera or tag:wholesale; a field Shopify does not support returns every customer.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | — |
| `order` | query | no | The field and direction to sort by; last_order_date DESC if left out. |
| `limit` | query | no | — |
| `fields` | query | no | — |

### `shopify_get_customer`

`GET /customers/{customer_id}.json` · reads

Returns one customer: names, email, phone, addresses, order count, amount spent and tags.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `customer_id` | path | yes | — |
| `fields` | query | no | — |

### `shopify_list_customer_orders`

`GET /customers/{customer_id}/orders.json` · reads

Lists one customer’s orders; status defaults to open, so pass any for every order.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `customer_id` | path | yes | — |
| `status` | query | no | — |

### `shopify_count_customers`

`GET /customers/count.json` · reads

Counts customers, optionally created or updated within a range.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `created_at_min` | query | no | — |
| `created_at_max` | query | no | — |
| `updated_at_min` | query | no | — |
| `updated_at_max` | query | no | — |

### `shopify_list_locations`

`GET /locations.json` · reads

Lists the store’s locations: shops, warehouses and pop-ups, with their IDs and addresses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | — |

### `shopify_list_inventory_levels`

`GET /inventory_levels.json` · reads

Lists available stock by inventory item and location; give inventory_item_ids, location_ids or both (up to 50 IDs each, comma-separated).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `inventory_item_ids` | query | no | — |
| `location_ids` | query | no | — |
| `updated_at_min` | query | no | — |
| `limit` | query | no | — |

## How does the server sign in?

One fixed header on every call: `X-Shopify-Access-Token: <key>`.

What to have ready: An Admin API access token (shpat_…) of a custom app on your store with only read_orders, read_customers, read_locations and read_inventory, and your store’s address with the API version in the base address.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `X-Shopify-Access-Token: `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `SHOPIFY_API_KEY`; the stored definition keeps only `X-Shopify-Access-Token: ${SHOPIFY_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `shopify_get_shop` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/shopify/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"shopify_get_shop","arguments":{}}}'
```

The server makes `GET /shop.json` on Shopify with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Shopify's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Shopify's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An Admin API access token** (`shpat_…`) for the store, and the store's address with the API version as the base address: `https://<store>.myshopify.com/admin/api/2026-10`.
- **Read scopes only:** `read_orders`, `read_customers`, `read_locations`, `read_inventory`. `read_orders` reaches only the last 60 days of orders; older ones need `read_all_orders`, which has its own approval requirements. Source: https://shopify.dev/docs/api/usage/access-scopes
- **Where the token comes from.** A store that already has a custom app created in its admin can copy that app's Admin API access token; those tokens do not expire. Shopify no longer lets merchants create new admin-created custom apps; new apps are created in the Dev Dashboard and get tokens through the client credentials grant, which last 24 hours (see "Host support needed"). Sources: https://shopify.dev/docs/apps/build/authentication-authorization/access-tokens and https://shopify.dev/docs/apps/build/authentication-authorization/access-tokens/client-credentials-grant
- Customer and order data is protected customer data; an app needs Shopify's approval for it beyond a development store.

## How sign-in works

- The token is sent in the `X-Shopify-Access-Token` header on every call, never as a bearer token.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Shopify** tile.
2. Enter the address, of the shape `https://your-store.myshopify.com/admin/api/2026-10` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "shopify",
    "baseUrl": "https://your-store.myshopify.com/admin/api/2026-10",
    "key": "${SHOPIFY_KEY}"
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

## Connect Shopify to Claude, ChatGPT, Gemini, Copilot and Grok

Once Shopify's tools are in a deployed server (here named `shopify`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/shopify/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `shopify_get_shop` and so on, only those in the toolsets the key reaches.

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

### How to connect Shopify to Claude

#### Claude Code

```bash
claude mcp add --transport http shopify https://ontology.school.edu/<platform>/shopify/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"shopify": {"type": "http", "url": "https://ontology.school.edu/<platform>/shopify/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Shopify` and the URL `https://ontology.school.edu/<platform>/shopify/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "shopify": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/shopify/mcp",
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
      "content": "Which tools do you have from Shopify?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/shopify/mcp",
      "name": "shopify",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "shopify"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Shopify to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Shopify today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Shopify?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "shopify",
      "server_url": "https://ontology.school.edu/<platform>/shopify/mcp",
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
[mcp_servers.shopify]
url = "https://ontology.school.edu/<platform>/shopify/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Shopify to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "shopify": {
      "httpUrl": "https://ontology.school.edu/<platform>/shopify/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" shopify https://ontology.school.edu/<platform>/shopify/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Shopify?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "shopify",
      "url": "https://ontology.school.edu/<platform>/shopify/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Shopify that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Shopify to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "shopify": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/shopify/mcp",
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
copilot mcp add --transport http shopify https://ontology.school.edu/<platform>/shopify/mcp \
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
    "shopify": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/shopify/mcp",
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
    "shopify": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/shopify/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Shopify`, a description and the URL `https://ontology.school.edu/<platform>/shopify/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Shopify to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Shopify?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/shopify/mcp",
      "server_label": "shopify",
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
    server_url="https://ontology.school.edu/<platform>/shopify/mcp",
    server_label="shopify",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http shopify https://ontology.school.edu/<platform>/shopify/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.shopify]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Shopify that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Shopify to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "shopify": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/shopify/mcp",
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
    "shopify": {
      "url": "https://ontology.school.edu/<platform>/shopify/mcp",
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

- **REST is legacy.** Shopify marked the REST Admin API legacy on 1 October 2024 and requires GraphQL for new public apps from April 2025. REST still works for custom apps, and 2026-10 is a current REST version, so this definition uses REST. Product endpoints are left out because REST product listing was deprecated in version 2024-04; this definition has no product tools for that reason. Source: https://shopify.dev/docs/api/admin-rest
- **Orders default to open.** `status` defaults to `open`; `any` returns every order, archived included.
- **Paging.** Lists return 50 by default, up to 250 with `limit`. Shopify pages with a `Link` response header (`page_info`), which the agent may not see, so the tools page with `since_id`, set to the last ID of the page before.
- **Rate limit.** A bucket of 40 requests per app per store, refilling at 2 a second; a 429 carries `Retry-After`. Source: https://shopify.dev/docs/api/usage/limits (read through the REST reference).
- **Inventory levels** need `inventory_item_ids` or `location_ids` (up to 50 each).

## What was verified and how

- **All 13 paths and every query parameter** were read from the REST reference for version 2026-10 in a browser: https://shopify.dev/docs/api/admin-rest/2026-10/resources/order, …/customer, …/transaction, …/refund, …/location, …/inventorylevel, …/shop. Shopify publishes no OpenAPI document for REST, so these are hand-written `extra` entries. `node scripts/library.mjs shopify --check` passes with 13 endpoints.
- The `status` values (open, closed, cancelled, any) and the customer search fields were read from the expanded parameter lists on those pages.
- **All 13 tools are GET.** None creates or changes an order, refund, payout or customer.
- **No live read was made.** No Shopify store or token was used.

## Not verified

- That REST version 2026-10 will stay supported for the year Shopify normally gives a version.
- The exact admin screens for finding an existing custom app's token.

## Free test access

- A free Shopify Partner account creates development stores: https://www.shopify.com/partners. The sign-up flow itself was not opened.

## Host support needed

- **A Dev Dashboard app's client credentials token in `X-Shopify-Access-Token`.** The grant is a POST to `https://<store>.myshopify.com/admin/oauth/access_token` with `client_id`, `client_secret` and `grant_type=client_credentials` in the body, answering a token that lasts 24 hours. The host fetches such a token but sends it as `Authorization: Bearer`, which Shopify does not read. Until the host can put an OAuth token in a named header, only a non-expiring token from an existing admin-created custom app works.
