# How to connect HubSpot CRM to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/hubspot.md`](https://github.com/iblai/ontology/blob/main/docs/systems/hubspot.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/hubspot.png" alt="HubSpot CRM logo" width="56" height="56">

ibl.ai/ontology serves HubSpot CRM as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read HubSpot CRM with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The HubSpot CRM tile picked under Systems, beside the HTTP API form it fills: name `hubspot`, base URL `https://api.hubapi.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/hubspot.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_records` | `POST /crm/objects/2026-09/{objectType}/search` | Searches CRM records of one type (contacts, companies, deals, tickets, notes) by text or filters. Body: {"query": "acme", "filterGroups": [{"filters": [{"propertyName": "dealstage", "operator": "EQ", "value"}]}], "properties": ["dealname", "amount"], "sorts": [{"propertyName": "hs_lastmodifieddate", "direction": "DESCENDING"}], "limit": 100, "after"}. |
| `get_contact` | `GET /crm/objects/2026-09/contacts/{contactId}` | Returns one contact; only a few default properties come back unless properties names more, e.g. firstname,lastname,email,phone,jobtitle,hubspot_owner_id. associations names types to list alongside, e.g. companies,deals. |
| `get_company` | `GET /crm/objects/2026-09/companies/{companyId}` | Returns one company; properties names the fields, e.g. name,domain,industry,numberofemployees,annualrevenue. |
| `get_deal` | `GET /crm/objects/2026-09/0-3/{dealId}` | Returns one deal; properties names the fields, e.g. dealname,amount,dealstage,pipeline,closedate,hubspot_owner_id. |
| `get_ticket` | `GET /crm/objects/2026-09/tickets/{ticketId}` | Returns one ticket; properties names the fields, e.g. subject,content,hs_pipeline_stage,hs_ticket_priority. |
| `list_records` | `GET /crm/objects/2026-09/{objectType}` | Lists the records of one type (contacts, companies, deals, tickets), a page at a time; page with the after value of the response’s paging.next. |
| `list_associations` | `GET /crm/objects/2026-09/{objectType}/{objectId}/associations/{toObjectType}` | Lists the records of another type linked to one record, e.g. a company’s contacts or a contact’s deals. |
| `list_owners` | `GET /crm/owners/2026-09` | Lists the users who can own records, with the IDs that hubspot_owner_id holds. |
| `list_pipelines` | `GET /crm/pipelines/2026-09/{objectType}` | Lists the pipelines of deals or tickets, with each stage’s ID and label: what dealstage and hs_pipeline_stage hold. |
| `list_properties` | `GET /crm/properties/2026-09/{objectType}` | Lists the properties a record type has, built-in and custom, with their internal names and options. |
| `create_contact` | `POST /crm/objects/2026-09/contacts` | Creates a contact. Body: {"properties": {"email", "firstname", "lastname", "company", "phone"}}. |
| `update_record` | `PATCH /crm/objects/2026-09/{objectType}/{objectId}` | Changes a record’s properties, e.g. a deal’s stage. Body: {"properties": {"dealstage": "closedwon"}}. |
| `create_ticket` | `POST /crm/objects/2026-09/tickets` | Creates a ticket. Body: {"properties": {"subject", "content", "hs_pipeline": "0", "hs_pipeline_stage": "1", "hs_ticket_priority"}}. |
| `create_note` | `POST /crm/objects/2026-09/notes` | Logs a note on records. Body: {"properties": {"hs_note_body", "hs_timestamp"}, "associations": [{"to": {"id"}, "types": [{"associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 202}]}]} (202 is note to contact). |

In a deployment each tool's name starts with the system's, e.g. `hubspot_search_records`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `hubspot_search_records`

`POST /crm/objects/2026-09/{objectType}/search` · reads (a question sent as a POST, ticked as a read)

Searches CRM records of one type (contacts, companies, deals, tickets, notes) by text or filters. Body: {"query": "acme", "filterGroups": [{"filters": [{"propertyName": "dealstage", "operator": "EQ", "value"}]}], "properties": ["dealname", "amount"], "sorts": [{"propertyName": "hs_lastmodifieddate", "direction": "DESCENDING"}], "limit": 100, "after"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `objectType` | path | yes | The type of CRM object to search, such as contacts, companies, or deals. |
| `body` | body | yes | The JSON body to send, as one object. |

### `hubspot_get_contact`

`GET /crm/objects/2026-09/contacts/{contactId}` · reads

Returns one contact; only a few default properties come back unless properties names more, e.g. firstname,lastname,email,phone,jobtitle,hubspot_owner_id. associations names types to list alongside, e.g. companies,deals.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `contactId` | path | yes | — |
| `properties` | query | no | A comma separated list of the properties to be returned in the response. If any of the specified properties are not present on the requested object(s), they will be ignored. |
| `associations` | query | no | A comma separated list of object types to retrieve associated IDs for. If any of the specified associations do not exist, they will be ignored. |
| `idProperty` | query | no | The name of a property whose values are unique for this object type |

### `hubspot_get_company`

`GET /crm/objects/2026-09/companies/{companyId}` · reads

Returns one company; properties names the fields, e.g. name,domain,industry,numberofemployees,annualrevenue.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `companyId` | path | yes | — |
| `properties` | query | no | A comma separated list of the properties to be returned in the response. If any of the specified properties are not present on the requested object(s), they will be ignored. |
| `associations` | query | no | A comma separated list of object types to retrieve associated IDs for. If any of the specified associations do not exist, they will be ignored. |

### `hubspot_get_deal`

`GET /crm/objects/2026-09/0-3/{dealId}` · reads

Returns one deal; properties names the fields, e.g. dealname,amount,dealstage,pipeline,closedate,hubspot_owner_id.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `dealId` | path | yes | — |
| `properties` | query | no | A comma separated list of the properties to be returned in the response. If any of the specified properties are not present on the requested object(s), they will be ignored. |
| `associations` | query | no | A comma separated list of object types to retrieve associated IDs for. If any of the specified associations do not exist, they will be ignored. |

### `hubspot_get_ticket`

`GET /crm/objects/2026-09/tickets/{ticketId}` · reads

Returns one ticket; properties names the fields, e.g. subject,content,hs_pipeline_stage,hs_ticket_priority.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ticketId` | path | yes | — |
| `properties` | query | no | A comma separated list of the properties to be returned in the response. If any of the specified properties are not present on the requested object(s), they will be ignored. |
| `associations` | query | no | A comma separated list of object types to retrieve associated IDs for. If any of the specified associations do not exist, they will be ignored. |

### `hubspot_list_records`

`GET /crm/objects/2026-09/{objectType}` · reads

Lists the records of one type (contacts, companies, deals, tickets), a page at a time; page with the after value of the response’s paging.next.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `objectType` | path | yes | The type of CRM object to list. This parameter specifies which object type's records will be retrieved. |
| `properties` | query | no | A comma separated list of the properties to be returned in the response. If any of the specified properties are not present on the requested object(s), they will be ignored. |
| `associations` | query | no | A comma separated list of object types to retrieve associated IDs for. If any of the specified associations do not exist, they will be ignored. |
| `limit` | query | no | The maximum number of results to display per page. |
| `after` | query | no | The paging cursor token of the last successfully read resource will be returned as the `paging.next.after` JSON property of a paged response containing more results. |
| `archived` | query | no | Whether to return only results that have been archived. |

### `hubspot_list_associations`

`GET /crm/objects/2026-09/{objectType}/{objectId}/associations/{toObjectType}` · reads

Lists the records of another type linked to one record, e.g. a company’s contacts or a contact’s deals.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `objectType` | path | yes | The type of the object for which associations are being listed. |
| `objectId` | path | yes | The unique identifier of the object for which associations are being listed. |
| `toObjectType` | path | yes | The type of the associated object to retrieve. |
| `limit` | query | no | The maximum number of results to display per page. |
| `after` | query | no | The paging cursor token of the last successfully read resource will be returned as the `paging.next.after` JSON property of a paged response containing more results. |

### `hubspot_list_owners`

`GET /crm/owners/2026-09` · reads

Lists the users who can own records, with the IDs that hubspot_owner_id holds.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `email` | query | no | Filter by email address (optional) |
| `limit` | query | no | The maximum number of results to display per page. |
| `after` | query | no | The paging cursor token of the last successfully read resource will be returned as the `paging.next.after` JSON property of a paged response containing more results. |

### `hubspot_list_pipelines`

`GET /crm/pipelines/2026-09/{objectType}` · reads

Lists the pipelines of deals or tickets, with each stage’s ID and label: what dealstage and hs_pipeline_stage hold.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `objectType` | path | yes | The type of object for which pipelines are being retrieved. This is a required parameter and must be specified in the path. |

### `hubspot_list_properties`

`GET /crm/properties/2026-09/{objectType}` · reads

Lists the properties a record type has, built-in and custom, with their internal names and options.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `objectType` | path | yes | The type of CRM object for which properties are being retrieved, such as 'contacts', 'companies', etc. |
| `archived` | query | no | Whether to return only results that have been archived. |

### `hubspot_create_contact`

`POST /crm/objects/2026-09/contacts` · writes: left unticked when the tile fills the form

Creates a contact. Body: {"properties": {"email", "firstname", "lastname", "company", "phone"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `hubspot_update_record`

`PATCH /crm/objects/2026-09/{objectType}/{objectId}` · writes: left unticked when the tile fills the form

Changes a record’s properties, e.g. a deal’s stage. Body: {"properties": {"dealstage": "closedwon"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `objectType` | path | yes | The type of the object to update. |
| `objectId` | path | yes | The unique identifier of the object to update. |
| `body` | body | yes | The JSON body to send, as one object. |

### `hubspot_create_ticket`

`POST /crm/objects/2026-09/tickets` · writes: left unticked when the tile fills the form

Creates a ticket. Body: {"properties": {"subject", "content", "hs_pipeline": "0", "hs_pipeline_stage": "1", "hs_ticket_priority"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `hubspot_create_note`

`POST /crm/objects/2026-09/notes` · writes: left unticked when the tile fills the form

Logs a note on records. Body: {"properties": {"hs_note_body", "hs_timestamp"}, "associations": [{"to": {"id"}, "types": [{"associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 202}]}]} (202 is note to contact).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A service key from Development, Keys, Service keys in your HubSpot account, with the CRM read scopes (and write scopes for contacts, tickets and notes) the tools need; an existing legacy private app’s token works too.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `HUBSPOT_API_KEY`; the stored definition keeps only `Authorization: Bearer ${HUBSPOT_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `hubspot_list_owners` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/hubspot/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"hubspot_list_owners","arguments":{}}}'
```

The server makes `GET /crm/owners/2026-09` on HubSpot CRM with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<HubSpot CRM's JSON answer, as text>"
      }
    ]
  }
}
```

The text is HubSpot CRM's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A service key**, HubSpot's credential for single-account integrations, made like this by a super admin or a user with Developer tools access:
  1. In the HubSpot account, go to Development, then Keys, Service keys, and click Create service key.
  2. Name it, click Add new scope, and tick the scopes the tools need, then Update:
     - reading: `crm.objects.contacts.read`, `crm.objects.companies.read`, `crm.objects.deals.read`, `tickets`, `crm.objects.owners.read`, `crm.schemas.*.read` as offered for properties and pipelines;
     - writing: `crm.objects.contacts.write`, `crm.objects.deals.write` (for `update_record` on deals), `tickets`, and the notes write scope.
  3. Review, click Create and confirm. On the key's page click Show, then Copy.
  - A key can only hold scopes its creator has. Source: https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/account-service-keys
- **Legacy private apps** can no longer be created as of 2026-10-26; an existing one's access token (Development, Legacy apps, the app, Auth, Show token) works the same way. Source: https://developers.hubspot.com/docs/apps/legacy-apps/private-apps/overview
- The scope names above are HubSpot's usual CRM scope names; pick them by name in the scope picker, which searches them.

## How sign-in works

- **A fixed header:** `Authorization: Bearer <service key>`, base URL `https://api.hubapi.com` (same service-key page).
- **No refresh.** Keys last until rotated. Manual rotation can expire the old key now or in 7 days; automatic rotation (3, 6 or 12 months) can be turned on and would break a stored key without notice to the host, so leave it off or plan to re-enter the key. HubSpot recommends rotating every six months.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **HubSpot CRM** tile.
2. Enter the address (`https://api.hubapi.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "hubspot",
    "key": "${HUBSPOT_KEY}"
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

## Connect HubSpot CRM to Claude, ChatGPT, Gemini, Copilot and Grok

Once HubSpot CRM's tools are in a deployed server (here named `hubspot`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/hubspot/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `hubspot_search_records` and so on, only those in the toolsets the key reaches.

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

### How to connect HubSpot CRM to Claude

#### Claude Code

```bash
claude mcp add --transport http hubspot https://ontology.school.edu/<platform>/hubspot/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"hubspot": {"type": "http", "url": "https://ontology.school.edu/<platform>/hubspot/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `HubSpot CRM` and the URL `https://ontology.school.edu/<platform>/hubspot/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "hubspot": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/hubspot/mcp",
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
      "content": "Which tools do you have from HubSpot CRM?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/hubspot/mcp",
      "name": "hubspot",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "hubspot"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect HubSpot CRM to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect HubSpot CRM today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from HubSpot CRM?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "hubspot",
      "server_url": "https://ontology.school.edu/<platform>/hubspot/mcp",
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
[mcp_servers.hubspot]
url = "https://ontology.school.edu/<platform>/hubspot/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect HubSpot CRM to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "hubspot": {
      "httpUrl": "https://ontology.school.edu/<platform>/hubspot/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" hubspot https://ontology.school.edu/<platform>/hubspot/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from HubSpot CRM?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "hubspot",
      "url": "https://ontology.school.edu/<platform>/hubspot/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting HubSpot CRM that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect HubSpot CRM to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "hubspot": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/hubspot/mcp",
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
copilot mcp add --transport http hubspot https://ontology.school.edu/<platform>/hubspot/mcp \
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
    "hubspot": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/hubspot/mcp",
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
    "hubspot": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/hubspot/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `HubSpot CRM`, a description and the URL `https://ontology.school.edu/<platform>/hubspot/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect HubSpot CRM to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from HubSpot CRM?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/hubspot/mcp",
      "server_label": "hubspot",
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
    server_url="https://ontology.school.edu/<platform>/hubspot/mcp",
    server_label="hubspot",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http hubspot https://ontology.school.edu/<platform>/hubspot/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.hubspot]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting HubSpot CRM that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect HubSpot CRM to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "hubspot": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/hubspot/mcp",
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
    "hubspot": {
      "url": "https://ontology.school.edu/<platform>/hubspot/mcp",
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

- **Date-based versions.** HubSpot now versions the CRM API by date in the path (`/crm/objects/2026-09/...`). The pick file uses `2026-09`, the version HubSpot's spec catalog marks LATEST and the one the service-key page's example calls. The older `/crm/v3/...` paths still answer (a live call gave an authentication error, not 404) but are not what these tools call.
- **Deals by type ID.** The deals document writes its paths with the object type ID `0-3` instead of `deals`; the generic tools take either the name (`deals`) or the ID.
- **Properties must be named.** Reads return a few default properties unless `properties` lists more; `list_properties` gives the internal names.
- **Search is a POST that only asks**, marked in `ask`. It returns at most 200 per page; page with `after`.
- **Notes need an association type ID.** 202 is note-to-contact, as HubSpot's 2026-03 notes guide uses: https://developers.hubspot.com/docs/api-reference/2026-03/crm/activities/notes/guide.md. Other pairs (note to company, deal, ticket) have their own IDs, readable from the associations labels endpoint.
- **Rate limits** for privately distributed apps: 100 requests per 10 seconds on Free and Starter, 190 on Professional and Enterprise; 250,000 to 1,000,000 a day per account. Service keys are subject to "the same limits" as privately distributed apps. Sources: https://developers.hubspot.com/docs/developer-tooling/platform/usage-guidelines and the service-key page. The CRM Search API has separate, stricter limits and sends no rate-limit headers.

## What was verified and how

- **Every path and query parameter** comes from HubSpot's own OpenAPI documents, listed by HubSpot's spec catalog https://api.hubspot.com/public/api/spec/v1/specs: Associations (also holding the generic objects paths), Contacts, Companies, Deals, Tickets, Notes, Owners, Pipelines and Properties, each at version 2026-09. `node scripts/library.mjs hubspot --check` passes.
- **Live, unauthenticated calls on 2026-12-26:** `GET /crm/objects/2026-09/contacts` answered 401 "Authentication credentials not found", while `/crm/objects/2026-99/contacts` answered 404: the 2026-09 path is live. No data was read.
- **Service keys, legacy private app sunset and rate limits:** the HubSpot pages above, read on 2026-12-26.

## Not verified

- **No authenticated call**, so no response shape and none of the three writes (`create_contact`, `create_ticket`, `create_note`) or `update_record` were exercised.
- **Exact scope names** for notes, pipelines and properties were not confirmed against the scope picker.
- **Search API numbers** (requests per second, the 10,000-result ceiling commonly cited) were not read from a HubSpot page.
- **Ticket pipeline defaults** (`hs_pipeline` "0", stage "1") are the usual defaults of a new account, not checked; `list_pipelines` gives the real IDs.

## Free test access

- **HubSpot's free CRM**: https://app.hubspot.com/signup-hubspot/crm. Whether a free account shows Development, Keys, Service keys was not checked.
- **A developer account** with test accounts: https://app.hubspot.com/signup-hubspot/developers (redirects to the CRM sign-up with `intent=developer`).

## Vendor documents the tools were cut from

- https://api.hubspot.com/public/api/spec/v2/specs/release/165139/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/165147/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/165146/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/165150/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/165172/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/165161/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/211252/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/165192/version/2026-09 (version 2026-09)
- https://api.hubspot.com/public/api/spec/v2/specs/release/211231/version/2026-09 (version 2026-09)
