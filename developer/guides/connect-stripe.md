# How to connect Stripe to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/stripe.md`](https://github.com/iblai/ontology/blob/main/docs/systems/stripe.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/stripe.png" alt="Stripe logo" width="56" height="56">

ibl.ai/ontology serves Stripe as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Stripe with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Stripe tile picked under Systems, beside the HTTP API form it fills: name `stripe`, base URL `https://api.stripe.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/stripe.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_balance` | `GET /v1/balance` | Returns the account’s balance: what is available and what is pending, by currency. |
| `list_balance_transactions` | `GET /v1/balance_transactions` | Lists the movements in the account’s balance, newest first: charges, refunds, fees, payouts; payout narrows to the ones a payout settled. |
| `list_charges` | `GET /v1/charges` | Lists charges, newest first. |
| `search_charges` | `GET /v1/charges/search` | Searches charges with Stripe’s search syntax, e.g. status:'failed' AND created>1735689600; page takes the next_page of the answer before. |
| `get_charge` | `GET /v1/charges/{charge}` | Returns one charge. |
| `list_customers` | `GET /v1/customers` | Lists customers, newest first; email matches one address exactly. |
| `search_customers` | `GET /v1/customers/search` | Searches customers with Stripe’s search syntax, e.g. name~'Rivera' or email:'ana@example.com'; page takes the next_page of the answer before. |
| `get_customer` | `GET /v1/customers/{customer}` | Returns one customer. |
| `list_invoices` | `GET /v1/invoices` | Lists invoices, newest first; status is draft, open, paid, uncollectible or void. |
| `search_invoices` | `GET /v1/invoices/search` | Searches invoices with Stripe’s search syntax, e.g. status:'open' AND total>100000; page takes the next_page of the answer before. |
| `get_invoice` | `GET /v1/invoices/{invoice}` | Returns one invoice. |
| `list_subscriptions` | `GET /v1/subscriptions` | Lists subscriptions; without status it leaves out canceled ones, and status=all returns every one. |
| `list_payouts` | `GET /v1/payouts` | Lists payouts to the account’s bank accounts and cards, newest first. |
| `get_payout` | `GET /v1/payouts/{payout}` | Returns one payout. |
| `list_refunds` | `GET /v1/refunds` | Lists refunds, newest first. |
| `list_disputes` | `GET /v1/disputes` | Lists disputes (chargebacks), newest first. |

In a deployment each tool's name starts with the system's, e.g. `stripe_get_balance`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `stripe_get_balance`

`GET /v1/balance` · reads

Returns the account’s balance: what is available and what is pending, by currency.

It takes no parameters.

### `stripe_list_balance_transactions`

`GET /v1/balance_transactions` · reads

Lists the movements in the account’s balance, newest first: charges, refunds, fees, payouts; payout narrows to the ones a payout settled.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `type` | query | no | Only returns transactions of the given type. One of: `tax_fund`, `adjustment`, `advance`, `advance_funding`, `anticipation_repayment`, `application_fee`, `application_fee_refund`, `charge`, `climate_order_purchase`, `climate_order_refund`, `connect_collection_transfer`, `contribution`, `inbound_tran |
| `currency` | query | no | Only return transactions in a certain currency. Three-letter [ISO currency code](https://www.iso.org/iso-4217-currency-codes.html), in lowercase. Must be a [supported currency](https://stripe.com/docs/currencies). |
| `payout` | query | no | For automatic Stripe payouts only, only returns transactions that were paid out on the specified payout ID. |
| `source` | query | no | Only returns transactions associated with the given object. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

### `stripe_list_charges`

`GET /v1/charges` · reads

Lists charges, newest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `customer` | query | no | Only return charges for the customer specified by this customer ID. |
| `payment_intent` | query | no | Only return charges that were created by the PaymentIntent specified by this PaymentIntent ID. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

### `stripe_search_charges`

`GET /v1/charges/search` · reads

Searches charges with Stripe’s search syntax, e.g. status:'failed' AND created>1735689600; page takes the next_page of the answer before.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | The search query string. See [search query language](https://docs.stripe.com/search#search-query-language) and the list of supported [query fields for charges](https://docs.stripe.com/search#query-fields-for-charges). |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `page` | query | no | A cursor for pagination across multiple pages of results. Don't include this parameter on the first call. Use the next_page value returned in a previous response to request subsequent results. |

### `stripe_get_charge`

`GET /v1/charges/{charge}` · reads

Returns one charge.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `charge` | path | yes | — |

### `stripe_list_customers`

`GET /v1/customers` · reads

Lists customers, newest first; email matches one address exactly.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `email` | query | no | A case-sensitive filter on the list based on the customer's `email` field. The value must be a string. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

### `stripe_search_customers`

`GET /v1/customers/search` · reads

Searches customers with Stripe’s search syntax, e.g. name~'Rivera' or email:'ana@example.com'; page takes the next_page of the answer before.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | The search query string. See [search query language](https://docs.stripe.com/search#search-query-language) and the list of supported [query fields for customers](https://docs.stripe.com/search#query-fields-for-customers). |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `page` | query | no | A cursor for pagination across multiple pages of results. Don't include this parameter on the first call. Use the next_page value returned in a previous response to request subsequent results. |

### `stripe_get_customer`

`GET /v1/customers/{customer}` · reads

Returns one customer.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `customer` | path | yes | — |

### `stripe_list_invoices`

`GET /v1/invoices` · reads

Lists invoices, newest first; status is draft, open, paid, uncollectible or void.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `customer` | query | no | Only return invoices for the customer specified by this customer ID. |
| `status` | query | no | The status of the invoice, one of `draft`, `open`, `paid`, `uncollectible`, or `void`. [Learn more](https://docs.stripe.com/billing/invoices/workflow#workflow-overview) |
| `subscription` | query | no | Only return invoices for the subscription specified by this subscription ID. |
| `collection_method` | query | no | The collection method of the invoice to retrieve. Either `charge_automatically` or `send_invoice`. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

### `stripe_search_invoices`

`GET /v1/invoices/search` · reads

Searches invoices with Stripe’s search syntax, e.g. status:'open' AND total>100000; page takes the next_page of the answer before.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | The search query string. See [search query language](https://docs.stripe.com/search#search-query-language) and the list of supported [query fields for invoices](https://docs.stripe.com/search#query-fields-for-invoices). |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `page` | query | no | A cursor for pagination across multiple pages of results. Don't include this parameter on the first call. Use the next_page value returned in a previous response to request subsequent results. |

### `stripe_get_invoice`

`GET /v1/invoices/{invoice}` · reads

Returns one invoice.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `invoice` | path | yes | — |

### `stripe_list_subscriptions`

`GET /v1/subscriptions` · reads

Lists subscriptions; without status it leaves out canceled ones, and status=all returns every one.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `customer` | query | no | The ID of the customer whose subscriptions you're retrieving. |
| `status` | query | no | The status of the subscriptions to retrieve. Passing in a value of `canceled` will return all canceled subscriptions, including those belonging to deleted customers. Pass `ended` to find subscriptions that are canceled and subscriptions that are expired due to incomplete payment |
| `price` | query | no | Filter for subscriptions that contain this recurring price ID. |
| `collection_method` | query | no | The collection method of the subscriptions to retrieve. Either `charge_automatically` or `send_invoice`. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

### `stripe_list_payouts`

`GET /v1/payouts` · reads

Lists payouts to the account’s bank accounts and cards, newest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `status` | query | no | Only return payouts that have the given status: `pending`, `paid`, `failed`, or `canceled`. |
| `destination` | query | no | The ID of an external account - only return payouts sent to this external account. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

### `stripe_get_payout`

`GET /v1/payouts/{payout}` · reads

Returns one payout.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `payout` | path | yes | — |

### `stripe_list_refunds`

`GET /v1/refunds` · reads

Lists refunds, newest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `charge` | query | no | Only return refunds for the charge specified by this charge ID. |
| `payment_intent` | query | no | Only return refunds for the PaymentIntent specified by this ID. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

### `stripe_list_disputes`

`GET /v1/disputes` · reads

Lists disputes (chargebacks), newest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `charge` | query | no | Only return disputes associated to the charge specified by this charge ID. |
| `payment_intent` | query | no | Only return disputes associated to the PaymentIntent specified by this PaymentIntent ID. |
| `limit` | query | no | A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10. |
| `starting_after` | query | no | A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list. |
| `ending_before` | query | no | A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A restricted API key (rk_live_…) with Read access to the resources below, from Developers, API keys in the Stripe Dashboard.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `STRIPE_API_KEY`; the stored definition keeps only `Authorization: Bearer ${STRIPE_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `stripe_get_balance` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/stripe/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"stripe_get_balance","arguments":{}}}'
```

The server makes `GET /v1/balance` on Stripe with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Stripe's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Stripe's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A restricted secret key, read-only.** In the Stripe Dashboard, open the API keys page (https://dashboard.stripe.com/apikeys) and choose **Create secret key**.
  1. On **Choose how you'll use this key**, pick the option that fits. Stripe offers one for giving an AI agent access; keys tagged that way are subject to Stripe's approval rules.
  2. On **Assign permissions to your key**, choose custom permissions and give **Read** (never Write) to: Balance, Balance transactions, Charges, Customers, Invoices, Subscriptions, Payouts, Refunds and Disputes. Leave everything else at None.
  3. Name the key, create it and copy it at once: in live mode Stripe shows it one time only.
  - Such a key starts with `rk_live_` (or `rk_test_` in a sandbox).
  - Stripe recommends attaching an **access policy** (allowed IPs or ASNs) to every live key.
  - Source: https://docs.stripe.com/keys (sections "Create a secret key", "Assign permissions to a secret key", "Access policies").
- **No base URL to choose.** Every account uses `https://api.stripe.com`.

## How sign-in works

- **One fixed header** on every request: `Authorization: Bearer rk_live_…`.
- Stripe's reference describes HTTP Basic with the key as the user name as the main method, and states that bearer auth works too: "use `-H "Authorization: Bearer <<YOUR_SECRET_KEY>>"` instead of `-u`". Source: https://docs.stripe.com/api/authentication
- No token exchange, nothing expires unless the customer rotates or expires the key.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Stripe** tile.
2. Enter the address (`https://api.stripe.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "stripe",
    "key": "${STRIPE_KEY}"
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

## Connect Stripe to Claude, ChatGPT, Gemini, Copilot and Grok

Once Stripe's tools are in a deployed server (here named `stripe`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/stripe/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `stripe_get_balance` and so on, only those in the toolsets the key reaches.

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

### How to connect Stripe to Claude

#### Claude Code

```bash
claude mcp add --transport http stripe https://ontology.school.edu/<platform>/stripe/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"stripe": {"type": "http", "url": "https://ontology.school.edu/<platform>/stripe/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Stripe` and the URL `https://ontology.school.edu/<platform>/stripe/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "stripe": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/stripe/mcp",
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
      "content": "Which tools do you have from Stripe?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/stripe/mcp",
      "name": "stripe",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "stripe"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Stripe to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Stripe today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Stripe?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "stripe",
      "server_url": "https://ontology.school.edu/<platform>/stripe/mcp",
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
[mcp_servers.stripe]
url = "https://ontology.school.edu/<platform>/stripe/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Stripe to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "stripe": {
      "httpUrl": "https://ontology.school.edu/<platform>/stripe/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" stripe https://ontology.school.edu/<platform>/stripe/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Stripe?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "stripe",
      "url": "https://ontology.school.edu/<platform>/stripe/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Stripe that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Stripe to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "stripe": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/stripe/mcp",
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
copilot mcp add --transport http stripe https://ontology.school.edu/<platform>/stripe/mcp \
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
    "stripe": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/stripe/mcp",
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
    "stripe": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/stripe/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Stripe`, a description and the URL `https://ontology.school.edu/<platform>/stripe/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Stripe to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Stripe?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/stripe/mcp",
      "server_label": "stripe",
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
    server_url="https://ontology.school.edu/<platform>/stripe/mcp",
    server_label="stripe",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http stripe https://ontology.school.edu/<platform>/stripe/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.stripe]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Stripe that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Stripe to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "stripe": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/stripe/mcp",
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
    "stripe": {
      "url": "https://ontology.school.edu/<platform>/stripe/mcp",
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

- **Cursor paging on the list tools.** `limit` is 1 to 100, default 10. Pass the last object's `id` as `starting_after` for the next page; the answer's `has_more` says whether there is one. Source: https://docs.stripe.com/api/pagination
- **Search paging is different.** The search tools take `page`, set to the `next_page` value of the answer before; `limit` is the same 1 to 100. Search takes up to 10 clauses joined by AND or OR (not both), and data is searchable "in under 1 minute" after it changes, so search is wrong for read-after-write. Search is not available to businesses in India. Source: https://docs.stripe.com/search
- **Date filters.** The list endpoints' `created` filter is a nested parameter (`created[gte]=…`), which a tool's flat query cannot carry, so it is left out. Filter by date through the search tools instead, e.g. `created>1735689600` (Unix seconds).
- **`expand` is left out** for the same reason: Stripe takes it as an array (`expand[]=customer`).
- **Rate limits.** 100 requests per second in live mode and 25 in a sandbox, account-wide; 25 per second per endpoint unless noted; search endpoints 20 reads per second. A 429 carries a `Stripe-Rate-Limited-Reason` header. Reads are also allocated: on average no more than 500 read requests per transaction over a rolling 30 days, with a floor of 10,000 a month. Source: https://docs.stripe.com/rate-limits
- **Versioning.** Requests run on the account's pinned API version unless a `Stripe-Version` header says otherwise; the host does not send one. Search needs version `2020-08-27` or later. The OpenAPI document read for this definition is version `2026-09-30.endive`.
- **Subscriptions.** Without `status`, the list leaves out canceled subscriptions; `status=all` returns every one (the parameter's own description in the OpenAPI document).
- **Test-clock objects** are left out of an unfiltered list; filter by customer or subscription to see them. Source: https://docs.stripe.com/search ("Test clock objects omitted in list all results").

## What was verified and how

- **Every path and query parameter** comes from Stripe's published OpenAPI document, https://raw.githubusercontent.com/stripe/openapi/master/openapi/spec3.json, read by `node scripts/library.mjs stripe --check`, which fails on any operation or parameter the document does not hold. It passes.
- **All 16 tools are GET.** None creates a charge, refund, payout, transfer or invoice.
- **Search fields used in the examples** (`status`, `created`, `name`, `email`, `total`) are listed for their resources at https://docs.stripe.com/search.
- **Key creation steps, prefixes and permission model:** https://docs.stripe.com/keys
- **Bearer header accepted:** https://docs.stripe.com/api/authentication
- **Rate limits:** https://docs.stripe.com/rate-limits
- **No live read was made.** No Stripe account or key was used.

## Not verified

- **No live call.** The exact names of the permission rows in the Dashboard's custom-permission screen are as the docs describe them, not seen in a Dashboard.
- **Whether a read-only restricted key with exactly these nine permissions answers all 16 tools** without a permission error. Stripe's permissions reference (https://docs.stripe.com/keys/permissions-reference) maps each endpoint to its permission; it was not checked row by row.

## Free test access

- **Free sandbox.** A new Stripe account gets sandbox (test) keys at once, with no business verification; sandbox data is simulated. Sign up at https://dashboard.stripe.com/register. Sandboxes: https://docs.stripe.com/sandboxes

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/stripe/openapi/master/openapi/spec3.json (version 2026-09-30.endive)
