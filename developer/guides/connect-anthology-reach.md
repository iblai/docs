# How to connect Anthology Reach to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/anthology-reach.md`](https://github.com/iblai/ontology/blob/main/docs/systems/anthology-reach.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/anthology-reach.png" alt="Anthology Reach logo" width="56" height="56">

ibl.ai/ontology serves Anthology Reach as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Anthology Reach with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Anthology Reach tile picked under Systems, beside the HTTP API form it fills: name `anthology-reach`, a base URL of the shape `https://school.crm.dynamics.com/api/data/v9.2`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/anthology-reach.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `who_am_i` | `GET /WhoAmI` | Returns the signed-in application user's ID, business unit and organization; a check that the sign-in works. |
| `list_tables` | `GET /EntityDefinitions` | Lists the environment's table definitions, including Reach's own tables; EntitySetName is the name list_rows takes. |
| `list_rows` | `GET /{entity_set}` | Lists rows of any table by its entity set name, such as a Reach table that list_tables shows. |
| `list_contacts` | `GET /contacts` | Lists contacts: prospects, applicants, students and other people the institution tracks. |
| `list_leads` | `GET /leads` | Lists leads: inquiries not yet qualified to contacts. |
| `list_accounts` | `GET /accounts` | Lists accounts: organizations such as high schools, employers and partner institutions. |
| `list_activities` | `GET /activitypointers` | Lists activities of every type (emails, calls, tasks, appointments); filter on _regardingobjectid_value for one record's history. |
| `list_emails` | `GET /emails` | Lists email activities with their subject, sender, recipients and status. |
| `list_phone_calls` | `GET /phonecalls` | Lists phone call activities with their subject, direction and outcome. |
| `list_tasks` | `GET /tasks` | Lists task activities with their subject, due date and status. |
| `list_appointments` | `GET /appointments` | Lists appointment activities with their subject, start and end. |
| `list_notes` | `GET /annotations` | Lists notes; filter on _objectid_value for the notes on one record. |
| `list_users` | `GET /systemusers` | Lists the environment's users, such as admissions counselors and advisors. |

In a deployment each tool's name starts with the system's, e.g. `anthology_reach_who_am_i`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `anthology_reach_who_am_i`

`GET /WhoAmI` · reads

Returns the signed-in application user's ID, business unit and organization; a check that the sign-in works.

It takes no parameters.

### `anthology_reach_list_tables`

`GET /EntityDefinitions` · reads

Lists the environment's table definitions, including Reach's own tables; EntitySetName is the name list_rows takes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The definition properties to return, e.g. LogicalName,EntitySetName,DisplayName; leave out and the answer is very large. |
| `$filter` | query | no | An OData filter on definition properties, e.g. IsCustomEntity eq true. |

### `anthology_reach_list_rows`

`GET /{entity_set}` · reads

Lists rows of any table by its entity set name, such as a Reach table that list_tables shows.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `entity_set` | path | yes | The table's EntitySetName, as list_tables returns it, e.g. contacts or a Reach table's plural name. |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_contacts`

`GET /contacts` · reads

Lists contacts: prospects, applicants, students and other people the institution tracks.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_leads`

`GET /leads` · reads

Lists leads: inquiries not yet qualified to contacts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_accounts`

`GET /accounts` · reads

Lists accounts: organizations such as high schools, employers and partner institutions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_activities`

`GET /activitypointers` · reads

Lists activities of every type (emails, calls, tasks, appointments); filter on _regardingobjectid_value for one record's history.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_emails`

`GET /emails` · reads

Lists email activities with their subject, sender, recipients and status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_phone_calls`

`GET /phonecalls` · reads

Lists phone call activities with their subject, direction and outcome.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_tasks`

`GET /tasks` · reads

Lists task activities with their subject, due date and status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_appointments`

`GET /appointments` · reads

Lists appointment activities with their subject, start and end.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_notes`

`GET /annotations` · reads

Lists notes; filter on _objectid_value for the notes on one record.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

### `anthology_reach_list_users`

`GET /systemusers` · reads

Lists the environment's users, such as admissions counselors and advisors.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `$select` | query | no | The columns to return, by logical name, separated by commas, e.g. fullname,emailaddress1; leave out for all. |
| `$filter` | query | no | An OData filter on logical names, e.g. lastname eq 'Rivera' or createdon ge 2027-01-01. |
| `$orderby` | query | no | The columns to sort by, e.g. createdon desc. |
| `$top` | query | no | How many rows to return; without it Dataverse returns up to 5,000. |
| `$expand` | query | no | Related rows to include through a navigation property, e.g. parentcustomerid_account($select=name). |
| `$count` | query | no | true to include the number of matching rows in @odata.count. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An app registration in your Microsoft Entra tenant bound to a Dataverse application user with a read-only security role in the Reach environment; the scope is the environment URL followed by /.default.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://login.microsoftonline.com/your-directory-id/oauth2/v2.0/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `ANTHOLOGY_REACH_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `anthology_reach_who_am_i` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/anthology-reach/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"anthology_reach_who_am_i","arguments":{}}}'
```

The server makes `GET /WhoAmI` on Anthology Reach with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Anthology Reach's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Anthology Reach's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

Anthology Reach runs inside the institution's own Microsoft Dynamics 365 / Dataverse environment, so the credentials are Microsoft's, issued by the institution's Microsoft administrators, not by Anthology.

1. The environment URL, e.g. `https://school.crm.dynamics.com` (Power Platform admin center, Environments, the Reach environment's details). The base address is that URL plus `/api/data/v9.2`.
2. An app registration in the institution's Microsoft Entra tenant with a client secret: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/walkthrough-register-app-azure-active-directory. For server-to-server use no delegated "Access Dynamics 365 as organization users" permission is needed (https://learn.microsoft.com/en-us/power-apps/developer/data-platform/authenticate-oauth, "Connect as an app").
3. A custom security role that may only read the tables the agent needs, then an application user in the Reach environment bound to that app registration and given that role: https://learn.microsoft.com/en-us/power-platform/admin/manage-application-users#create-an-application-user. The role is what keeps the agent read-only and away from tables it should not see.
4. The directory (tenant) ID, which goes in the token address, and the app's client ID and secret.

## How sign-in works

```
POST https://login.microsoftonline.com/<directory-id>/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=<client id>&client_secret=<secret>&scope=https://school.crm.dynamics.com/.default
```

Microsoft's Dataverse page says a confidential client uses the scope `<environment-url>/.default`. The scope differs per customer, so the pick file leaves `scope` empty and the hint says what to enter. Calls then carry `Authorization: Bearer <token>`:

```
GET https://school.crm.dynamics.com/api/data/v9.2/contacts?$select=fullname,emailaddress1&$top=10
```

This fits the host's `client_credentials` grant with `clientAuth: body`.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Anthology Reach** tile.
2. Enter the address, of the shape `https://school.crm.dynamics.com/api/data/v9.2` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "anthology-reach",
    "baseUrl": "https://school.crm.dynamics.com/api/data/v9.2",
    "tokenUrl": "https://login.microsoftonline.com/your-directory-id/oauth2/v2.0/token",
    "clientId": "…",
    "clientSecret": "${ANTHOLOGY_REACH_SECRET}"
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

## Connect Anthology Reach to Claude, ChatGPT, Gemini, Copilot and Grok

Once Anthology Reach's tools are in a deployed server (here named `anthology-reach`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/anthology-reach/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `anthology_reach_who_am_i` and so on, only those in the toolsets the key reaches.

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

### How to connect Anthology Reach to Claude

#### Claude Code

```bash
claude mcp add --transport http anthology-reach https://ontology.school.edu/<platform>/anthology-reach/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"anthology-reach": {"type": "http", "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Anthology Reach` and the URL `https://ontology.school.edu/<platform>/anthology-reach/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "anthology-reach": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/anthology-reach/mcp",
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
      "content": "Which tools do you have from Anthology Reach?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
      "name": "anthology-reach",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "anthology-reach"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Anthology Reach to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Anthology Reach today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Anthology Reach?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "anthology_reach",
      "server_url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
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
[mcp_servers.anthology_reach]
url = "https://ontology.school.edu/<platform>/anthology-reach/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Anthology Reach to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "anthology-reach": {
      "httpUrl": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" anthology-reach https://ontology.school.edu/<platform>/anthology-reach/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Anthology Reach?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "anthology_reach",
      "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Anthology Reach that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Anthology Reach to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "anthology-reach": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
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
copilot mcp add --transport http anthology-reach https://ontology.school.edu/<platform>/anthology-reach/mcp \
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
    "anthology-reach": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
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
    "anthology-reach": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Anthology Reach`, a description and the URL `https://ontology.school.edu/<platform>/anthology-reach/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Anthology Reach to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Anthology Reach?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
      "server_label": "anthology_reach",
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
    server_url="https://ontology.school.edu/<platform>/anthology-reach/mcp",
    server_label="anthology_reach",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http anthology-reach https://ontology.school.edu/<platform>/anthology-reach/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.anthology_reach]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Anthology Reach that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Anthology Reach to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "anthology-reach": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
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
    "anthology-reach": {
      "url": "https://ontology.school.edu/<platform>/anthology-reach/mcp",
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

- Anthology's own tables are not publicly documented. `list_tables` (`GET /EntityDefinitions?$select=LogicalName,EntitySetName,DisplayName&$filter=IsCustomEntity eq true`) shows them in the customer's environment, and `list_rows` reads any of them by its EntitySetName. The other tools read Dataverse's standard tables (contact, lead, account, the activity tables, annotation, systemuser), which Microsoft documents.
- A single row cannot be fetched by key: Dataverse writes it as `/contacts(<guid>)`, and the host's paths take no parentheses. Use `$filter=contactid eq <guid>` on the list tool instead.
- Paging: without a limit Dataverse returns up to 5,000 rows, and an `@odata.nextLink` with a `$skiptoken` when there are more. Microsoft says not to change that link; the tools cannot follow it, so narrow with `$filter` and `$top`. `$skip` is not supported. `Prefer: odata.maxpagesize` cannot be sent by these tools.
- Option names are case-sensitive (`$select`, not `$Select`); column names are logical names, lower case. Lookup columns read as `_<name>_value`, e.g. `_regardingobjectid_value` on activities and `_objectid_value` on notes.
- Service protection limits per user per web server: 6,000 requests and 20 minutes of execution time in a 5-minute sliding window, and 52 concurrent requests; over them, 429 with a `Retry-After` header in seconds.
- Version: the pick file's example uses v9.2, the version in Microsoft's current examples.

## What was verified and how

- That Reach data sits in Dataverse and is read through the Dataverse Web API with an Azure (Entra) application: Anthology's own Reach deployment page (https://help.anthology.com/INT/Content/Integrations/Reach/Overview/Deployment.htm) lists configuring Azure applications to authenticate Dataverse API calls; this was seen only in a search engine's extract, because the page itself (now redirecting to anthology-help.ellucian.com) refused automated fetches with a 403.
- Query options, the 5,000-row default, unsupported `$skip`: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/query/overview
- Paging and `@odata.nextLink`: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/query/page-results
- Application user, client secret, `<environment-url>/.default` scope: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/authenticate-oauth
- `EntityDefinitions` with `$select`/`$filter`, `EntitySetName`, no paging on metadata: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/query-metadata-web-api
- `WhoAmI` as a function returning the user's ID: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/reference/whoami and the `GetAsync("WhoAmI")` sample on the OAuth page.
- Entity set paths and lookup columns: the Web API entity reference, e.g. https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/reference/annotation and .../reference/activitypointer (same pattern for contact, lead, account, email, phonecall, task, appointment, systemuser).
- Limits: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/api-limits
- No live read was made.

## Not verified

- Anthology Reach's own table names, columns and relationships: Anthology publishes them only behind its customer login, so no tool names a Reach-specific table.
- That a given Reach environment keeps prospects in `contacts` and inquiries in `leads`; the descriptions say what Dataverse's standard tables hold, and a Reach configuration may use its own tables instead.
- Whether a Reach customer's Microsoft tenant restricts app registrations or application users.

## Free test access

Microsoft offers a free Power Apps Developer Plan with a Dataverse developer environment: https://learn.microsoft.com/en-us/power-platform/developer/plan. It has the standard tables, not Anthology Reach; Anthology does not publish a free Reach sandbox. Nothing was signed up for here.
