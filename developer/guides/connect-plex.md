# How to connect Plex Smart Manufacturing to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/plex.md`](https://github.com/iblai/ontology/blob/main/docs/systems/plex.md). This page is generated — edit it in the repository, not here.

ibl.ai/ontology serves Plex Smart Manufacturing as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Plex Smart Manufacturing with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Plex Smart Manufacturing tile picked under Systems, beside the HTTP API form it fills: name `plex`, base URL `https://connect.plex.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/plex.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_tenants` | `GET /mdm/v1/tenants` | Lists the Plex tenants (PCNs) the key can reach, by ID or code; a check that the sign-in works. |
| `list_parts` | `GET /mdm/v2/parts` | Lists parts from master data, filtered by number, revision, type, status, source or modified date. |
| `get_part` | `GET /mdm/v2/parts/{id}` | Returns one part by its ID. |
| `list_bom_components` | `GET /engineering/v1/boms` | Lists the bill-of-material components of a part, optionally for one part operation. |
| `list_customers` | `GET /mdm/v1/customers` | Lists customers, filtered by code, name, status, type or modified date. |
| `get_customer` | `GET /mdm/v1/customers/{id}` | Returns one customer by its ID. |
| `list_suppliers` | `GET /mdm/v1/suppliers` | Lists suppliers, filtered by code, name, status, type, category or modified date. |
| `list_purchase_orders` | `GET /purchasing/v1/purchase-orders` | Lists purchase orders, filtered by PO number, status, type, supplier, ordered date or due date. |
| `get_purchase_order` | `GET /purchasing/v1/purchase-orders/{id}` | Returns one purchase order by its ID. |
| `list_sales_orders` | `GET /sales/v1/orders` | Lists sales orders, filtered by customer, order number, customer PO number, status, type or order date. |
| `list_sales_order_lines` | `GET /sales/v1/orders/{id}/lines` | Lists the lines of one sales order. |
| `list_jobs` | `GET /scheduling/v1/jobs` | Lists production jobs, filtered by part, job number, status, due date, building, completed date or priority. |
| `list_containers` | `GET /inventory/v1/inventory-tracking/containers` | Lists active inventory containers, filtered by part, location, master unit, lot or inventory type. |
| `list_workcenters` | `GET /production/v1/production-definitions/workcenters` | Lists workcenters, filtered by code, name, type, group or building. |
| `list_production_entries` | `GET /production/v1/production-history/production-entries` | Lists recorded production between a begin and end date, like the Detailed Production History report, optionally by workcenter, job, part or part operation. |
| `list_equipment` | `GET /maintenance/v1/equipment` | Lists maintenance equipment, filtered by type, building, location, workcenter, part, status, serial number or active flag. |

In a deployment each tool's name starts with the system's, e.g. `plex_list_tenants`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `plex_list_tenants`

`GET /mdm/v1/tenants` · reads

Lists the Plex tenants (PCNs) the key can reach, by ID or code; a check that the sign-in works.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `idList` | query | no | A list of Tenant IDs. |
| `code` | query | no | The Company Code as seen on Plex login screens. |
| `codeList` | query | no | A list of Company Codes as seen on Plex login screens. |

### `plex_list_parts`

`GET /mdm/v2/parts` · reads

Lists parts from master data, filtered by number, revision, type, status, source or modified date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | A list of part IDs. |
| `number` | query | no | The part number. |
| `revision` | query | no | The part revision. |
| `type` | query | no | The part type. Setup Table: Part_Type. |
| `status` | query | no | The status of the part. Setup Table: Part_Status. |
| `source` | query | no | The part source, which represents the origin of the part. Setup Table: Part_Source. |
| `modifiedDateTimeBegin` | query | no | The beginning date on which the record was last modified. |
| `modifiedDateTimeEnd` | query | no | The end date on which the record was last modified. |

### `plex_get_part`

`GET /mdm/v2/parts/{id}` · reads

Returns one part by its ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | Required. The unique identifier for the part. |

### `plex_list_bom_components`

`GET /engineering/v1/boms` · reads

Lists the bill-of-material components of a part, optionally for one part operation.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `partId` | query | no | Required. A unique identifier for the part resource. |
| `partOperationId` | query | no | A unique identifier for the part operation identifier. |

### `plex_list_customers`

`GET /mdm/v1/customers` · reads

Lists customers, filtered by code, name, status, type or modified date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | A list of customer IDs. |
| `code` | query | no | — |
| `name` | query | no | — |
| `status` | query | no | Setup Table: Customer Status |
| `type` | query | no | Setup Table: Customer Type |
| `modifiedDateBegin` | query | no | The beginning date on which the record was last modified. |
| `modifiedDateEnd` | query | no | The ending date on which the record was last modified. |

### `plex_get_customer`

`GET /mdm/v1/customers/{id}` · reads

Returns one customer by its ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | Required. The customer ID. |

### `plex_list_suppliers`

`GET /mdm/v1/suppliers` · reads

Lists suppliers, filtered by code, name, status, type, category or modified date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | A list of supplier IDs. |
| `code` | query | no | The Supplier Code used in Plex to identify the supplier. This must be unique in the context of a tenant. |
| `name` | query | no | — |
| `status` | query | no | Setup Table: Supplier_Status |
| `type` | query | no | Setup Table: Supplier_Type |
| `category` | query | no | Setup Table: Supplier_Category |
| `modifiedDateBegin` | query | no | — |
| `modifiedDateEnd` | query | no | — |

### `plex_list_purchase_orders`

`GET /purchasing/v1/purchase-orders` · reads

Lists purchase orders, filtered by PO number, status, type, supplier, ordered date or due date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | A list of purchase order IDs. |
| `pONumber` | query | no | The purchase order number. |
| `status` | query | no | Setup Table: PO Status |
| `active` | query | no | This flag will be set to true by default. |
| `type` | query | no | Application: PO Type |
| `supplierId` | query | no | A unique identifier for the supplier. |
| `orderedDateBegin` | query | no | The date on which the status was set to On Order. |
| `orderedDateEnd` | query | no | The date on which the status was set to On Order. |
| `dueDateBegin` | query | no | The Due Date for the PO, not for individual lines or releases. |
| `dueDateEnd` | query | no | The Due Date for the PO, not for individual lines or releases. |

### `plex_get_purchase_order`

`GET /purchasing/v1/purchase-orders/{id}` · reads

Returns one purchase order by its ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | Required. A unique identifier for the purchase order. |

### `plex_list_sales_orders`

`GET /sales/v1/orders` · reads

Lists sales orders, filtered by customer, order number, customer PO number, status, type or order date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | A unique identifier for the sales order. This will be automatically generated if omitted from the request. |
| `customerId` | query | no | The ID of the customer associated with the sales order. |
| `orderNumber` | query | no | The internal order number generated by Plex that corresponds to a given sales order. (Applicable to two-tier ordering only.) |
| `poNumber` | query | no | The customer's purchase order number on the sales order. |
| `status` | query | no | The purchase order status. |
| `type` | query | no | The purchase order type. |
| `orderDateBegin` | query | no | The beginning date used to return orders that were placed within a time frame. |
| `orderDateEnd` | query | no | The end date used to return orders that were placed within a time frame. |

### `plex_list_sales_order_lines`

`GET /sales/v1/orders/{id}/lines` · reads

Lists the lines of one sales order.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | Required. The order id. |

### `plex_list_jobs`

`GET /scheduling/v1/jobs` · reads

Lists production jobs, filtered by part, job number, status, due date, building, completed date or priority.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `partId` | query | no | A unique identifier of the part. |
| `jobNumber` | query | no | Job number, including prefix and suffix, assigned to a production job. |
| `jobStatuses` | query | no | Status of the job. More than one status can be specified. Setup Table "Job Status" (part.dbo.Job_Status). |
| `dueDateBegin` | query | no | Start of the date range for the job due date. |
| `dueDateEnd` | query | no | End of the date range for the job due date. |
| `buildingId` | query | no | A unique identifier of the building in which the job is completed. |
| `completedDateBegin` | query | no | Start of the date range for the job completed date. If completedDate range parameters are specified, only jobs that have a completed date within the date/time range will be returned. |
| `completedDateEnd` | query | no | End of the date range for the job completed date. If completedDate range parameters are specified, only jobs that have a completed date within the date/time range will be returned. |
| `priority` | query | no | The priority of the job. Setup Table "Priority (Part)" (part.dbo.Priority). If not provided the default priority will be used. |

### `plex_list_containers`

`GET /inventory/v1/inventory-tracking/containers` · reads

Lists active inventory containers, filtered by part, location, master unit, lot or inventory type.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `partId` | query | no | The ID of the part. |
| `locationId` | query | no | The ID associated with the inventory location. |
| `masterUnitId` | query | no | The ID of the master unit associated with the container. |
| `lotId` | query | no | The lot ID associated with the container. |
| `eun` | query | no | The EUN associated with the container. |
| `inventoryType` | query | no | The list of inventory types. |

### `plex_list_workcenters`

`GET /production/v1/production-definitions/workcenters` · reads

Lists workcenters, filtered by code, name, type, group or building.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workcenterCode` | query | no | A short name associated to the workcenterID , and a unique code to reference the workcenter. This code displays throughout the system, primarily on the Control Panel. 50 characters max. |
| `name` | query | no | The full name associated to the workcenterID that serves as a more descriptive name for the workcenter. Depending on your settings, this name can also display on the Control Panel and sequence board. 100 characters max. |
| `workcenterType` | query | no | A grouping of similar workcenters. The workcenter type influences how the workcenter behaves and is also available as a filter in different areas of the application, such as the Control Panel, Production Statuses, and more. Setup table "Workcenter Type" (part.dbo.workcenter_type). 50 characters max. |
| `workcenterGroup` | query | no | 50 characters max. Setup table "Workcenter Group" (part.dbo.workcenter_group). An optional grouping of similar workcenters. This is helpful when there are many workcenters that can be chosen from the Control Panel. If the Workcenter Group setting is on, the Control Panel will display the Workcenter  |
| `buildingId` | query | no | UUID of the building the workcenter is located in. |

### `plex_list_production_entries`

`GET /production/v1/production-history/production-entries` · reads

Lists recorded production between a begin and end date, like the Detailed Production History report, optionally by workcenter, job, part or part operation.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `workcenterId` | query | no | UUID of the workcenter where the production transaction was recorded. |
| `jobId` | query | no | UUID of the production job that production was recorded against. Note that a production job is not necessary to record production. Another scheduling method such as Kanban may have been used. |
| `partId` | query | no | UUID of the part that was produced. |
| `partOperationId` | query | no | UUID of the part operation that was produced. |
| `beginDate` | query | no | Required. The beginning date when recorded production transactions were retrieved within a time frame. |
| `endDate` | query | no | Required. The end date when recorded production transactions were retrieved within a time frame. |

### `plex_list_equipment`

`GET /maintenance/v1/equipment` · reads

Lists maintenance equipment, filtered by type, building, location, workcenter, part, status, serial number or active flag.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `equipmentId` | query | no | The Equipment ID. |
| `equipmentTypeId` | query | no | The ID of the Equipment Type. |
| `buildingId` | query | no | The ID of the Equipment Building. |
| `locationId` | query | no | The ID of the Equipment Location. |
| `workcenterId` | query | no | The ID of the Equipment Workcenter. |
| `partId` | query | no | The ID of the associated Part. |
| `partType` | query | no | The associated Part Type. |
| `status` | query | no | The associated Equipment Status. |
| `serialNo` | query | no | The Equipment Serial Number. |
| `active` | query | no | The Equipment Active flag. |

## How does the server sign in?

One fixed header on every call: `X-Plex-Connect-Api-Key: <key>`.

What to have ready: The Consumer Key of an app you create in the Plex Developer Portal (developers.plex.com, My Apps, Add a New App) with the API products below; your company needs Plex IAM and a developer portal account, set up through a Plex support case.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `X-Plex-Connect-Api-Key: `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `PLEX_API_KEY`; the stored definition keeps only `X-Plex-Connect-Api-Key: ${PLEX_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `plex_list_tenants` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/plex/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"plex_list_tenants","arguments":{}}}'
```

The server makes `GET /mdm/v1/tenants` on Plex Smart Manufacturing with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Plex Smart Manufacturing's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Plex Smart Manufacturing's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A Plex Developer Portal account.** Plex's Get Started guide says the company must have **Plex IAM** activated, and access to the portal is opened through a support case filed by the company's Plex Champion at https://plex.my.site.com/community/s/my-plex ; then the user signs in at https://developers.plex.com with the company code, email and password.
- **An app's Consumer Key.** In the portal, account name > **My Apps** > **Add a New App**, choose the API products (API categories) the app may use, **Create App**; the Consumer Key and Consumer Secret appear. Only the **Consumer Key** is used: it is the value of `X-Plex-Connect-Api-Key`. Choose only the products the tools below need (master data, engineering, purchasing, sales, scheduling, inventory, production, maintenance) and only those the agent should read.
- **Which environment**: production `https://connect.plex.com` (the base URL), or test `https://test.connect.plex.com` (Plex: "Tier represents the Product or Test environment").

## How sign-in works

One fixed header, which the host supports: `X-Plex-Connect-Api-Key: <Consumer Key>`. Plex: "All Plex API requests require a valid subscription key header. The request header X-Plex-Connect-Api-Key is a subscription key that provides access to the API." A missing or wrong key answers `{"code": "REQUEST_NOT_AUTHENTICATED", "message": "The request could not be authenticated."}`. Source: Plex's Get Started guide, served by the portal at https://developers.plex.com/api/Markdown/GETSTARTEDTEMPLATE.md (the page https://developers.plex.com/getstarted renders it).

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Plex Smart Manufacturing** tile.
2. Enter the address (`https://connect.plex.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "plex",
    "key": "${PLEX_KEY}"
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

## Connect Plex Smart Manufacturing to Claude, ChatGPT, Gemini, Copilot and Grok

Once Plex Smart Manufacturing's tools are in a deployed server (here named `plex`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/plex/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `plex_list_tenants` and so on, only those in the toolsets the key reaches.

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

### How to connect Plex Smart Manufacturing to Claude

#### Claude Code

```bash
claude mcp add --transport http plex https://ontology.school.edu/<platform>/plex/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"plex": {"type": "http", "url": "https://ontology.school.edu/<platform>/plex/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Plex Smart Manufacturing` and the URL `https://ontology.school.edu/<platform>/plex/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "plex": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/plex/mcp",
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
      "content": "Which tools do you have from Plex Smart Manufacturing?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/plex/mcp",
      "name": "plex",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "plex"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Plex Smart Manufacturing to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Plex Smart Manufacturing today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Plex Smart Manufacturing?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "plex",
      "server_url": "https://ontology.school.edu/<platform>/plex/mcp",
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
[mcp_servers.plex]
url = "https://ontology.school.edu/<platform>/plex/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Plex Smart Manufacturing to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "plex": {
      "httpUrl": "https://ontology.school.edu/<platform>/plex/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" plex https://ontology.school.edu/<platform>/plex/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Plex Smart Manufacturing?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "plex",
      "url": "https://ontology.school.edu/<platform>/plex/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Plex Smart Manufacturing that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Plex Smart Manufacturing to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "plex": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/plex/mcp",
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
copilot mcp add --transport http plex https://ontology.school.edu/<platform>/plex/mcp \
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
    "plex": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/plex/mcp",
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
    "plex": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/plex/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Plex Smart Manufacturing`, a description and the URL `https://ontology.school.edu/<platform>/plex/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Plex Smart Manufacturing to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Plex Smart Manufacturing?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/plex/mcp",
      "server_label": "plex",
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
    server_url="https://ontology.school.edu/<platform>/plex/mcp",
    server_label="plex",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http plex https://ontology.school.edu/<platform>/plex/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.plex]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Plex Smart Manufacturing that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Plex Smart Manufacturing to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "plex": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/plex/mcp",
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
    "plex": {
      "url": "https://ontology.school.edu/<platform>/plex/mcp",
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

- **One tenant per call.** Requests run against the key's default tenant (PCN). Plex documents `X-Plex-Connect-Tenant-Id` (a tenant ID) or `X-Plex-Connect-Customer-Id` (a PCN) to act on another tenant; the host sends neither, so a company with several PCNs needs one app (and one API definition) per default tenant, or host support.
- **List parameters** take several values by repeating the parameter (`?id=a&id=b`), per the Get Started guide. The tools pass one value each.
- **Dates** are `YYYY-MM-DDThh:mm:ss.fffffffZ`, UTC, with a time and a zone; dates without times are refused (Get Started guide).
- **`list_production_entries`** requires `beginDate` and `endDate`; `list_bom_components` requires `partId` (marked required in Plex's operation documents).
- **Parts** use `/mdm/v2/parts`, the newer of the two versions Plex documents (v1 and v2).
- **IDs are UUIDs**; find a record's ID with the list tool, then use the get tool.
- **Read-only.** No creates or updates are offered (Plex documents creates for parts, purchase orders and others).
- **"Try It"** in the portal works for GET only (Get Started guide).

## What was verified and how

- **Every path and parameter** comes from Plex's own documentation data, the JSON the developer portal renders its API pages from: the catalog `https://developers.plex.com/api/documentation/info` (73 APIs) and one operation document per tool, `https://developers.plex.com/api/documentation/<api>/<operation>`, e.g. `.../customers-api/list-customers`, `.../parts-api/list-parts` (v2 taken), `.../bom-api/list-bom-components`, `.../job-scheduling-api/list-jobs`, `.../production-operations-management-api/list-production-entries`, `.../inventory-operations-management-api/list-containers`, `.../equipment-api/list-equipment`, `.../tenant-directory-api/list-tenants`, `.../suppliers-api/list-suppliers`, `.../purchase-orders-api/list-purchase-orders` and `get-purchase-order`, `.../sales-orders-api/list-sales-orders` and `list-sales-order-lines`, `.../production-operations-management-api/list-workcenters`. Each operation's `BasePath` + `Path` gave the tool's path; its `QueryParams` gave the parameter names (long lists trimmed to the most used) and their notes, copied from Plex's descriptions.
- **Sign-in** from the Get Started guide above.
- `node scripts/library.mjs plex --check` passes.
- **Live, without a key** (2026-12-26): `GET https://connect.plex.com/mdm/v1/customers`, `/mdm/v2/parts`, `/scheduling/v1/jobs` and `/production/v1/production-definitions/workcenters`, and `GET https://test.connect.plex.com/mdm/v1/tenants`, each answered **401**; the first showed the `REQUEST_NOT_AUTHENTICATED` body. This proves the hosts and that the paths need the key. 0 of 16 tools returned data.

## Not verified

- Any tool's answer with a real key.
- Paging: no paging parameter appears on these list operations; whether Plex caps list sizes was not found.
- Whether a single API product selection covers all the collections used (`mdm`, `engineering`, `purchasing`, `sales`, `scheduling`, `inventory`, `production`, `maintenance`).

## Free test access

None. Plex's guide makes portal access depend on a Plex customer's IAM activation and a support case; there is no public sign-up or sandbox. The `test.connect.plex.com` tier is the customer's own test environment. The owner would need a Plex customer to create an app and share a Consumer Key.

## Host support needed

1. **A second fixed header** (`X-Plex-Connect-Tenant-Id` or `X-Plex-Connect-Customer-Id`) to act on a tenant other than the key's default. Optional: one definition per tenant works today.
2. **Repeated query parameters** for list filters (`jobStatuses`, `id`), if several values per call are wanted.
