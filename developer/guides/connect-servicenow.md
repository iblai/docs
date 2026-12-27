# How to connect ServiceNow to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/servicenow.md`](https://github.com/iblai/ontology/blob/main/docs/systems/servicenow.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/servicenow.png" alt="ServiceNow logo" width="56" height="56">

ibl.ai/ontology serves ServiceNow as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read ServiceNow with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The ServiceNow tile picked under Systems, beside the HTTP API form it fills: name `servicenow`, a base URL of the shape `https://acme.service-now.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/servicenow.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_incidents` | `GET /api/now/table/incident` | Lists incidents, filtered and sorted by an encoded query, e.g. active=true^assignment_group.name=Service Desk^ORDERBYDESCsys_created_on. |
| `get_incident` | `GET /api/now/table/incident/{sys_id}` | Returns one incident by its sys_id; to find one by number, list_incidents with number=INC0010001. |
| `list_requested_items` | `GET /api/now/table/sc_req_item` | Lists requested catalog items (RITMs): what people ordered and where each stands. |
| `list_change_requests` | `GET /api/now/table/change_request` | Lists change requests, e.g. state=-1 for those being implemented, or by start_date. |
| `list_problems` | `GET /api/now/table/problem` | Lists problem records: the root causes behind repeated incidents. |
| `search_knowledge` | `GET /api/now/table/kb_knowledge` | Finds knowledge articles, e.g. workflow_state=published^short_descriptionLIKEvpn; the article body is in the text field. |
| `list_users` | `GET /api/now/table/sys_user` | Finds users, e.g. email=dana@acme.com or nameLIKErivera; their sys_id is what caller_id and assigned_to take. |
| `list_groups` | `GET /api/now/table/sys_user_group` | Finds assignment groups, e.g. nameLIKEservice desk; their sys_id is what assignment_group takes. |
| `list_configuration_items` | `GET /api/now/table/cmdb_ci` | Finds configuration items in the CMDB: servers, applications, devices. |
| `list_journal_entries` | `GET /api/now/table/sys_journal_field` | Lists the comments and work notes on a record, e.g. element_id=<the record’s sys_id>^ORDERBYDESCsys_created_on; element is comments or work_notes. |
| `list_records` | `GET /api/now/table/{tableName}` | Lists the records of any table the account can read, e.g. sc_task, asset or a custom u_ table. |
| `create_incident` | `POST /api/now/table/incident` | Opens an incident. Body: {"short_description", "description", "caller_id" (a user’s sys_id), "urgency": "2", "impact": "2", "assignment_group" (a group’s sys_id)}. |
| `update_incident` | `PATCH /api/now/table/incident/{sys_id}` | Changes an incident or adds to it: "comments" are seen by the caller, "work_notes" only by agents. Body: {"state", "assigned_to", "comments", "work_notes", "close_code", "close_notes"}. |

In a deployment each tool's name starts with the system's, e.g. `servicenow_list_incidents`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `servicenow_list_incidents`

`GET /api/now/table/incident` · reads

Lists incidents, filtered and sorted by an encoded query, e.g. active=true^assignment_group.name=Service Desk^ORDERBYDESCsys_created_on.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_get_incident`

`GET /api/now/table/incident/{sys_id}` · reads

Returns one incident by its sys_id; to find one by number, list_incidents with number=INC0010001.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sys_id` | path | yes | The record’s 32-character sys_id. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_requested_items`

`GET /api/now/table/sc_req_item` · reads

Lists requested catalog items (RITMs): what people ordered and where each stands.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_change_requests`

`GET /api/now/table/change_request` · reads

Lists change requests, e.g. state=-1 for those being implemented, or by start_date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_problems`

`GET /api/now/table/problem` · reads

Lists problem records: the root causes behind repeated incidents.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_search_knowledge`

`GET /api/now/table/kb_knowledge` · reads

Finds knowledge articles, e.g. workflow_state=published^short_descriptionLIKEvpn; the article body is in the text field.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_users`

`GET /api/now/table/sys_user` · reads

Finds users, e.g. email=dana@acme.com or nameLIKErivera; their sys_id is what caller_id and assigned_to take.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_groups`

`GET /api/now/table/sys_user_group` · reads

Finds assignment groups, e.g. nameLIKEservice desk; their sys_id is what assignment_group takes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_configuration_items`

`GET /api/now/table/cmdb_ci` · reads

Finds configuration items in the CMDB: servers, applications, devices.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_journal_entries`

`GET /api/now/table/sys_journal_field` · reads

Lists the comments and work notes on a record, e.g. element_id=<the record’s sys_id>^ORDERBYDESCsys_created_on; element is comments or work_notes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_list_records`

`GET /api/now/table/{tableName}` · reads

Lists the records of any table the account can read, e.g. sc_task, asset or a custom u_ table.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `tableName` | path | yes | The table’s name, e.g. sc_task or alm_asset. |
| `sysparm_query` | query | no | An encoded query: conditions joined by ^ (and) or ^OR, sorted by ORDERBY or ORDERBYDESC, e.g. active=true^priority<=2^ORDERBYDESCsys_updated_on. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_limit` | query | no | How many records to return; ServiceNow’s default is 10000, so set one, e.g. 20. |
| `sysparm_offset` | query | no | The index of the first record, for paging: add sysparm_limit each page. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `sysparm_exclude_reference_link` | query | no | true drops the API links ServiceNow adds to reference fields. |

### `servicenow_create_incident`

`POST /api/now/table/incident` · writes: left unticked when the tile fills the form

Opens an incident. Body: {"short_description", "description", "caller_id" (a user’s sys_id), "urgency": "2", "impact": "2", "assignment_group" (a group’s sys_id)}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `body` | body | yes | The JSON body to send, as one object. |

### `servicenow_update_incident`

`PATCH /api/now/table/incident/{sys_id}` · writes: left unticked when the tile fills the form

Changes an incident or adds to it: "comments" are seen by the caller, "work_notes" only by agents. Body: {"state", "assigned_to", "comments", "work_notes", "close_code", "close_notes"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sys_id` | path | yes | The incident’s 32-character sys_id. |
| `sysparm_fields` | query | no | The fields to return, separated by commas, e.g. number,short_description,state,assigned_to; leave out for all. |
| `sysparm_display_value` | query | no | true returns labels (a user’s name, a state’s label), false the stored values, all both. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `/oauth_token.do`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: Your instance’s address and the client ID and secret of an OAuth client (System OAuth, Application Registry) with the client credentials grant turned on and an OAuth Application User whose roles cover the tables below.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `/oauth_token.do`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `SERVICENOW_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `servicenow_list_incidents` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/servicenow/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"servicenow_list_incidents","arguments":{}}}'
```

The server makes `GET /api/now/table/incident` on ServiceNow with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<ServiceNow's JSON answer, as text>"
      }
    ]
  }
}
```

The text is ServiceNow's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The instance address**, e.g. `https://acme.service-now.com`.
- **An OAuth client with the client credentials grant**, set up by an admin (roles `oauth_admin`, `mi_admin` or `admin`):
  1. Turn the grant on: the system property `glide.oauth.inbound.client.credential.grant_type.enabled` set to `true`. It is false by default.
  2. In System OAuth, Application Registry, create an OAuth API endpoint for external clients. Copy its client ID and client secret.
  3. On that registry record, set the OAuth Application User: the account every call acts as. Give it only the roles the tools need (e.g. `itil` for incidents, requests, changes and problems; `knowledge` to read articles), and add the field to the form first if it is not shown.
  - Sources: https://www.servicenow.com/docs/r/platform-security/authentication/client-credentials-grant-workflow.html (read: token request and roles) and search summaries of https://www.servicenow.com/docs/r/platform-security/authentication/oauth-inbound.html and a ServiceNow developer blog on inbound client credentials (Washington DC release) for steps 1 to 3; the blog answered 403 to the fetcher.
- **Release:** the inbound client credentials grant arrived in the Washington DC release (2024). An older instance can only use basic auth or other grants.

## How sign-in works

- **The token request:** `POST https://<instance>/oauth_token.do` with form fields `grant_type=client_credentials`, `client_id`, `client_secret` (and an optional `scope`). Calls then send `Authorization: Bearer <access_token>`. Source: the client-credentials page above, which shows the ID and secret in the body.
- **No refresh token** in this grant; the host asks again when the token expires or a call answers 401.
- **Fallback:** basic auth with a dedicated integration user also works on the Table API and fits the host's fixed header (`Authorization: Basic base64(user:password)`), but stores a password.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **ServiceNow** tile.
2. Enter the address, of the shape `https://acme.service-now.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "servicenow",
    "baseUrl": "https://acme.service-now.com",
    "clientId": "…",
    "clientSecret": "${SERVICENOW_SECRET}"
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

## Connect ServiceNow to Claude, ChatGPT, Gemini, Copilot and Grok

Once ServiceNow's tools are in a deployed server (here named `servicenow`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/servicenow/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `servicenow_list_incidents` and so on, only those in the toolsets the key reaches.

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

### How to connect ServiceNow to Claude

#### Claude Code

```bash
claude mcp add --transport http servicenow https://ontology.school.edu/<platform>/servicenow/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"servicenow": {"type": "http", "url": "https://ontology.school.edu/<platform>/servicenow/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `ServiceNow` and the URL `https://ontology.school.edu/<platform>/servicenow/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "servicenow": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/servicenow/mcp",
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
      "content": "Which tools do you have from ServiceNow?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/servicenow/mcp",
      "name": "servicenow",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "servicenow"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect ServiceNow to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect ServiceNow today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ServiceNow?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "servicenow",
      "server_url": "https://ontology.school.edu/<platform>/servicenow/mcp",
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
[mcp_servers.servicenow]
url = "https://ontology.school.edu/<platform>/servicenow/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect ServiceNow to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "servicenow": {
      "httpUrl": "https://ontology.school.edu/<platform>/servicenow/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" servicenow https://ontology.school.edu/<platform>/servicenow/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ServiceNow?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "servicenow",
      "url": "https://ontology.school.edu/<platform>/servicenow/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting ServiceNow that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect ServiceNow to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "servicenow": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/servicenow/mcp",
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
copilot mcp add --transport http servicenow https://ontology.school.edu/<platform>/servicenow/mcp \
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
    "servicenow": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/servicenow/mcp",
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
    "servicenow": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/servicenow/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `ServiceNow`, a description and the URL `https://ontology.school.edu/<platform>/servicenow/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect ServiceNow to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ServiceNow?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/servicenow/mcp",
      "server_label": "servicenow",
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
    server_url="https://ontology.school.edu/<platform>/servicenow/mcp",
    server_label="servicenow",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http servicenow https://ontology.school.edu/<platform>/servicenow/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.servicenow]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting ServiceNow that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect ServiceNow to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "servicenow": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/servicenow/mcp",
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
    "servicenow": {
      "url": "https://ontology.school.edu/<platform>/servicenow/mcp",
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

- **One API, many tables.** Every tool is the Table API (`/api/now/table/{table}`); the tools differ only by table: `incident`, `sc_req_item`, `change_request`, `problem`, `kb_knowledge`, `sys_user`, `sys_user_group`, `cmdb_ci`, `sys_journal_field`, plus `list_records` for any other.
- **Always set `sysparm_limit`.** The default is 10,000 records. Page with `sysparm_offset` (add the limit each page) or follow the `Link` header; `X-Total-Count` gives the total. Source: https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html
- **Encoded queries** filter and sort: `^` is AND, `^OR` is OR, `ORDERBY`/`ORDERBYDESC` sort, `LIKE` matches a substring (same page).
- **Reference fields** come back as sys_ids with API links unless `sysparm_display_value=true` (labels) or `all` (both); `sysparm_exclude_reference_link=true` drops the links. Display values can slow large reads (same page).
- **Comments vs work notes.** On an incident, `comments` are visible to the caller and `work_notes` only to agents; both are journal fields, written through `update_incident` and read through `list_journal_entries`.
- **State codes** are numbers stored per table (an incident's `state` 1 is New, 6 Resolved, 7 Closed in a default instance); `sysparm_display_value=true` shows the labels.
- **Rate limits:** the Table API page names none. Instances can define REST rate-limit rules; a limited call gets 429.
- **Access control** applies per table and field: a field the Application User cannot read is simply left out.

## What was verified and how

- **Paths and parameters** were written by hand from ServiceNow's Table API reference, https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html, read on 2026-12-26: GET/POST on `/now/table/{tableName}`, GET/PATCH on `/now/table/{tableName}/{sys_id}`, under `/api`, and the six `sysparm_` parameters the tools use. `node scripts/library.mjs servicenow --check` passes. ServiceNow publishes no OpenAPI document for the Table API outside an instance.
- **Table names** are ServiceNow's standard ones; not read from a page this round.
- **No live call was made.** There is no public instance to try; a probe of a made-up instance did not resolve.

## Not verified

- **No call of any kind**, so the token request, response shapes and both writes are unexercised.
- **Setup steps 1 to 3** rest on search summaries and community posts; the official page read confirms only the token request and admin roles.
- **The role list** for the Application User and the incident state numbers are typical defaults, not checked on an instance.

## Free test access

- **Personal Developer Instance (PDI):** free, from the ServiceNow Developer Program at https://developer.servicenow.com/dev.do. Instances sleep when idle and are reclaimed after a period without use.
