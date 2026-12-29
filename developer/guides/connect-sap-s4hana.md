# How to connect SAP S/4HANA Cloud to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/sap-s4hana.md`](https://github.com/iblai/ontology/blob/main/docs/systems/sap-s4hana.md). This page is generated — edit it in the repository, not here.

ibl.ai/ontology serves SAP S/4HANA Cloud as 12 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read SAP S/4HANA Cloud with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The SAP S/4HANA Cloud tile picked under Systems, beside the HTTP API form it fills: name `sap-s4hana`, a base URL of the shape `https://my123456-api.s4hana.cloud.sap`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/sap-s4hana.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_business_partners` | `GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_BusinessPartner` | Lists business partners: the people and organizations that are customers, suppliers or both. |
| `list_customers` | `GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_Customer` | Lists customers. |
| `list_suppliers` | `GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_Supplier` | Lists suppliers. |
| `list_journal_entry_items` | `GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_JournalEntryItemBasic` | Lists general-ledger journal entry line items with their amounts, accounts, cost centers and profit centers. |
| `list_gl_accounts` | `GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_GLAccountInChartOfAccounts` | Lists the general-ledger accounts of a chart of accounts. |
| `list_company_codes` | `GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_CompanyCode` | Lists company codes: the legal entities the books are kept for. |
| `list_profit_centers` | `GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_ProfitCenter` | Lists profit centers. |
| `list_cost_centers` | `GET /sap/opu/odata/sap/API_COSTCENTER_SRV/A_CostCenter` | Lists cost centers with their category, company code and validity. |
| `list_sales_orders` | `GET /sap/opu/odata/sap/API_SALES_ORDER_SRV/A_SalesOrder` | Lists sales orders with their customer, net amount and status. |
| `list_sales_order_items` | `GET /sap/opu/odata/sap/API_SALES_ORDER_SRV/A_SalesOrderItem` | Lists sales order line items. |
| `list_billing_documents` | `GET /sap/opu/odata/sap/API_BILLING_DOCUMENT_SRV/A_BillingDocument` | Lists billing documents (customer invoices and credit memos) with their payer, net amount and posting status. |
| `list_purchase_orders` | `GET /sap/opu/odata/sap/API_PURCHASEORDER_PROCESS_SRV/A_PurchaseOrder` | Lists purchase orders with their supplier, company code and date. |

In a deployment each tool's name starts with the system's, e.g. `sap_s4hana_list_business_partners`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `sap_s4hana_list_business_partners`

`GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_BusinessPartner` · reads

Lists business partners: the people and organizations that are customers, suppliers or both.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. BusinessPartnerCategory eq '2' and LastChangeDate ge datetime'2026-01-01T00:00:00'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. BusinessPartner,BusinessPartnerFullName,BusinessPartnerCategory. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_customers`

`GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_Customer` · reads

Lists customers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. CustomerName eq 'Acme Corp'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. Customer,CustomerName,CreationDate. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_suppliers`

`GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_Supplier` · reads

Lists suppliers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. SupplierName eq 'Acme Corp'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. Supplier,SupplierName,CreationDate. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_journal_entry_items`

`GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_JournalEntryItemBasic` · reads

Lists general-ledger journal entry line items with their amounts, accounts, cost centers and profit centers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. CompanyCode eq '1010' and LedgerFiscalYear eq '2026' and GLAccount eq '0000400000'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. CompanyCode,GLAccount,GLAccountName,CostCenter,FiscalYearPeriod,AmountInCompanyCodeCurrency,CompanyCodeCurrency. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_gl_accounts`

`GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_GLAccountInChartOfAccounts` · reads

Lists the general-ledger accounts of a chart of accounts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. ChartOfAccounts eq 'YCOA'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. ChartOfAccounts,GLAccount. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_company_codes`

`GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_CompanyCode` · reads

Lists company codes: the legal entities the books are kept for.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. CompanyCode eq '1010'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. CompanyCode,CompanyCodeName. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_profit_centers`

`GET /sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV/A_ProfitCenter` · reads

Lists profit centers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. ControllingArea eq 'A000'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. ControllingArea,ProfitCenter,ValidityEndDate. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_cost_centers`

`GET /sap/opu/odata/sap/API_COSTCENTER_SRV/A_CostCenter` · reads

Lists cost centers with their category, company code and validity.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. ControllingArea eq 'A000' and CompanyCode eq '1010'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. ControllingArea,CostCenter,CostCenterCategory,CompanyCode,ValidityEndDate. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_sales_orders`

`GET /sap/opu/odata/sap/API_SALES_ORDER_SRV/A_SalesOrder` · reads

Lists sales orders with their customer, net amount and status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. SoldToParty eq '17100001' and CreationDate ge datetime'2026-01-01T00:00:00'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. SalesOrder,SoldToParty,CreationDate,TotalNetAmount,TransactionCurrency,OverallSDProcessStatus. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_sales_order_items`

`GET /sap/opu/odata/sap/API_SALES_ORDER_SRV/A_SalesOrderItem` · reads

Lists sales order line items.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. SalesOrder eq '1234'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. SalesOrder,SalesOrderItem,Material,RequestedQuantity,NetAmount. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_billing_documents`

`GET /sap/opu/odata/sap/API_BILLING_DOCUMENT_SRV/A_BillingDocument` · reads

Lists billing documents (customer invoices and credit memos) with their payer, net amount and posting status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. BillingDocumentDate ge datetime'2026-01-01T00:00:00' and PayerParty eq '17100001'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. BillingDocument,BillingDocumentDate,PayerParty,TotalNetAmount,TransactionCurrency,AccountingPostingStatus. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

### `sap_s4hana_list_purchase_orders`

`GET /sap/opu/odata/sap/API_PURCHASEORDER_PROCESS_SRV/A_PurchaseOrder` · reads

Lists purchase orders with their supplier, company code and date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$filter` | query | no | An OData filter, e.g. Supplier eq '17300001' and PurchaseOrderDate ge datetime'2026-01-01T00:00:00'. |
| `$select` | query | no | Properties to return, comma-separated, e.g. PurchaseOrder,Supplier,CompanyCode,PurchaseOrderDate. |
| `$orderby` | query | no | — |
| `$top` | query | no | How many to return; keep it small, e.g. 50. |
| `$skip` | query | no | How many to skip, for the next page. |
| `$inlinecount` | query | no | allpages to include the total count. |
| `$format` | query | no | json; the default is XML. |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: A communication user’s name and password, base64-encoded as user:password, from a communication arrangement for each API below, and your system’s API host.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `SAP_S4HANA_API_KEY`; the stored definition keeps only `Authorization: Basic ${SAP_S4HANA_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `sap_s4hana_list_business_partners` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/sap-s4hana/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"sap_s4hana_list_business_partners","arguments":{}}}'
```

The server makes `GET /sap/opu/odata/sap/API_BUSINESS_PARTNER/A_BusinessPartner` on SAP S/4HANA Cloud with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<SAP S/4HANA Cloud's JSON answer, as text>"
      }
    ]
  }
}
```

The text is SAP S/4HANA Cloud's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A communication user, system and arrangement** in S/4HANA Cloud (Public Edition), set up by an administrator in the Fiori launchpad:
  1. **Maintain Communication Users**: create a user with a long generated password.
  2. **Communication Systems**: create a system for the agent and add that user as its inbound user, authentication method User ID and Password.
  3. **Communication Arrangements**: for each API below, create an arrangement from the communication scenario the SAP Business Accelerator Hub names for that API (on each API's page at https://api.sap.com, "Configuration Details"), pointing at the system. Where the arrangement offers a read-only or restricted access option for an inbound service, choose it.
  - The base64 of `user:password` is what goes into the host (the hint says so).
  - These app names are from SAP's standard Fiori apps for communication management; not confirmed on a page fetched for this note.
- **The API host**, e.g. `https://my123456-api.s4hana.cloud.sap`; each arrangement's overview shows the service URL (older tenants use `https://my123456-api.s4hana.ondemand.com`). Not confirmed on a page fetched for this note.
- **Read-only.** All 12 tools are GET. What really keeps the agent from posting is the arrangements: only arrange the APIs listed here and, where offered, restrict them to read access.

## How sign-in works

- **One fixed header**, which the host supports: `Authorization: Basic base64(user:password)` on every request. No token exchange.
- S/4HANA Cloud also accepts client certificates and OAuth 2.0 (authorization code or SAML bearer) for inbound communication; none of those is used here.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **SAP S/4HANA Cloud** tile.
2. Enter the address, of the shape `https://my123456-api.s4hana.cloud.sap` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "sap-s4hana",
    "baseUrl": "https://my123456-api.s4hana.cloud.sap",
    "key": "${SAP_S4HANA_KEY}"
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

## Connect SAP S/4HANA Cloud to Claude, ChatGPT, Gemini, Copilot and Grok

Once SAP S/4HANA Cloud's tools are in a deployed server (here named `sap-s4hana`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/sap-s4hana/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `sap_s4hana_list_business_partners` and so on, only those in the toolsets the key reaches.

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

### How to connect SAP S/4HANA Cloud to Claude

#### Claude Code

```bash
claude mcp add --transport http sap-s4hana https://ontology.school.edu/<platform>/sap-s4hana/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"sap-s4hana": {"type": "http", "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `SAP S/4HANA Cloud` and the URL `https://ontology.school.edu/<platform>/sap-s4hana/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "sap-s4hana": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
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
      "content": "Which tools do you have from SAP S/4HANA Cloud?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
      "name": "sap-s4hana",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "sap-s4hana"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect SAP S/4HANA Cloud to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect SAP S/4HANA Cloud today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from SAP S/4HANA Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "sap_s4hana",
      "server_url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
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
[mcp_servers.sap_s4hana]
url = "https://ontology.school.edu/<platform>/sap-s4hana/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect SAP S/4HANA Cloud to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "sap-s4hana": {
      "httpUrl": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" sap-s4hana https://ontology.school.edu/<platform>/sap-s4hana/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from SAP S/4HANA Cloud?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "sap_s4hana",
      "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting SAP S/4HANA Cloud that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect SAP S/4HANA Cloud to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "sap-s4hana": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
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
copilot mcp add --transport http sap-s4hana https://ontology.school.edu/<platform>/sap-s4hana/mcp \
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
    "sap-s4hana": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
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
    "sap-s4hana": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `SAP S/4HANA Cloud`, a description and the URL `https://ontology.school.edu/<platform>/sap-s4hana/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect SAP S/4HANA Cloud to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from SAP S/4HANA Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
      "server_label": "sap_s4hana",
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
    server_url="https://ontology.school.edu/<platform>/sap-s4hana/mcp",
    server_label="sap_s4hana",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http sap-s4hana https://ontology.school.edu/<platform>/sap-s4hana/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.sap_s4hana]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting SAP S/4HANA Cloud that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect SAP S/4HANA Cloud to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "sap-s4hana": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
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
    "sap-s4hana": {
      "url": "https://ontology.school.edu/<platform>/sap-s4hana/mcp",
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

- **OData v2.** Each tool is an entity set of an OData v2 service under `/sap/opu/odata/sap/<SERVICE>/`. Query options are `$filter`, `$select`, `$orderby`, `$top`, `$skip`, `$inlinecount=allpages` and `$format=json` (the default answer is XML unless JSON is asked for). Date literals look like `datetime'2026-01-01T00:00:00'`.
- **No get-by-key tools.** An OData v2 key read is `A_BusinessPartner('17100001')`, a path segment with parentheses and quotes that a tool's path cannot carry, so a single record is read by `$filter` on its key with `$top=1`.
- **Always `$select` and `$top`.** Entity sets such as `A_JournalEntryItemBasic` are very large; ask for few properties and page with `$skip`.
- **Rate limits:** SAP publishes no per-API numeric limit for S/4HANA Cloud inbound OData; not checked.

## What was verified and how

- **No OpenAPI document could be read.** The SAP Business Accelerator Hub (https://api.sap.com) serves its OpenAPI and EDMX files only after sign-in (an anonymous request is redirected to the login page), so every tool is an `extra` entry.
- **Service paths, entity sets and property names** were checked against SAP's own Virtual Data Model packages for the SAP Cloud SDK for JavaScript, which SAP generated from the Business Accelerator Hub's service definitions, version 2.1.0 on npm:
  - `@sap/cloud-sdk-vdm-business-partner-service`: path `/sap/opu/odata/sap/API_BUSINESS_PARTNER`, entity sets `A_BusinessPartner`, `A_Customer`, `A_Supplier`; properties used in the examples (`BusinessPartnerFullName`, `BusinessPartnerCategory`, `LastChangeDate`, `CustomerName`, `SupplierName`, `CreationDate`).
  - `@sap/cloud-sdk-vdm-journal-entry-item-basic-service` (published 2026-05-21): path `/sap/opu/odata/sap/API_JOURNALENTRYITEMBASIC_SRV`, entity sets `A_JournalEntryItemBasic`, `A_GLAccountInChartOfAccounts`, `A_CompanyCode`, `A_ProfitCenter`; properties `CompanyCode`, `LedgerFiscalYear`, `GLAccount`, `GLAccountName`, `CostCenter`, `FiscalYearPeriod`, `AmountInCompanyCodeCurrency`, `CompanyCodeCurrency`, `CompanyCodeName`, `ChartOfAccounts`, `ControllingArea`, `ProfitCenter`, `ValidityEndDate`.
  - `@sap/cloud-sdk-vdm-cost-center-service`: `/sap/opu/odata/sap/API_COSTCENTER_SRV`, `A_CostCenter`.
  - `@sap/cloud-sdk-vdm-sales-order-service`: `/sap/opu/odata/sap/API_SALES_ORDER_SRV`, `A_SalesOrder`, `A_SalesOrderItem`.
  - `@sap/cloud-sdk-vdm-billing-document-service`: `/sap/opu/odata/sap/API_BILLING_DOCUMENT_SRV`, `A_BillingDocument`.
  - `@sap/cloud-sdk-vdm-purchase-order-service`: `/sap/opu/odata/sap/API_PURCHASEORDER_PROCESS_SRV`, `A_PurchaseOrder`.
  - Each package's `*Api.js` sets `_defaultServicePath` and each entity class `_entityName`; property names were matched in the `*Api.js` field lists.
- **The sandbox exists and needs a key:** `GET https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER/$metadata` without a key answered 401 on 2026-12-26.
- `node scripts/library.mjs sap-s4hana --check` passes (it checks names and path shapes, not SAP).
- **No live read with data was made.**

## Not verified

- **Whether each API is still active, not deprecated,** on the current Business Accelerator Hub. All but one of the npm packages date from November 2022; in particular SAP has been moving purchase orders to an OData v4 API, and `API_PURCHASEORDER_PROCESS_SRV` may be marked deprecated for S/4HANA Cloud Public Edition. Check each API's state on its Hub page before offering the definition.
- **The communication scenario IDs** for each API, and whether each offers read-only inbound access.
- **The API host format** and the Fiori app names above.
- **Example values** in the notes (company code `1010`, chart of accounts `YCOA`, controlling area `A000`, partner numbers) are typical of SAP's preconfigured content, not checked against a system.

## Free test access

- **SAP Business Accelerator Hub sandbox:** with a free SAP account, every S/4HANA Cloud API page offers "Try Out" against SAP's sandbox at `https://sandbox.api.sap.com/s4hanacloud` with an API key sent as the header `APIKey: <key>` (the key is shown under the account's settings on the Hub). That fits the host's one fixed header: base URL `https://sandbox.api.sap.com/s4hanacloud`, header `APIKey: `. The sandbox is read-mostly sample data. Sign-up: https://api.sap.com (Log On, then Register).
- **SAP S/4HANA Cloud Public Edition trial:** a free 14-day guided trial at https://www.sap.com/products/erp/s4hana/trial.html; whether a trial lets an administrator create communication arrangements was not checked.
