# How to connect Ironclad to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/ironclad.md`](https://github.com/iblai/ontology/blob/main/docs/systems/ironclad.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/ironclad.png" alt="Ironclad logo" width="56" height="56">

ibl.ai/ontology serves Ironclad as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Ironclad with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Ironclad tile picked under Systems, beside the HTTP API form it fills: name `ironclad`, a base URL of the shape `https://ironcladapp.com/public/api/v1`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/ironclad.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_records` | `GET /records` | Lists contract records, filtered by type, last update, a filter expression or a search term, a page at a time. |
| `get_record` | `GET /records/{id}` | Returns one contract record: its type, name, status, properties, attachments, links, amendments and parent and child records. |
| `get_records_schema` | `GET /records/metadata` | Returns the schema of contract records: the record types and the metadata properties each may have. |
| `list_workflows` | `GET /workflows` | Lists workflows, filtered by status, template, last update, a filter expression or a search term, a page at a time. |
| `get_workflow` | `GET /workflows/{id}` | Returns one workflow: its title, template, step, status, attributes, roles, approvals, signatures and linked records. |
| `list_workflow_schemas` | `GET /workflow-schemas` | Lists the workflow templates' schemas, each the fields of a workflow's launch form. |
| `list_workflow_approvals` | `GET /workflows/{id}/approvals` | Lists a workflow's approvals; only approvals that have been triggered are shown. |
| `list_my_approvals` | `GET /me/approvals` | Lists the pending approvals of the user the agent acts as, across all active workflows, oldest first. |
| `list_workflow_participants` | `GET /workflows/{id}/participants` | Lists a workflow's participants. |
| `list_workflow_comments` | `GET /workflows/{id}/comments` | Lists the comments in a workflow's activity feed. |
| `list_workflow_documents` | `GET /workflows/{id}/documents` | Lists a workflow's documents, those included in and excluded from the signature packet. |
| `list_obligations` | `GET /obligations` | Lists source obligations taken from contracts, with filtering; include=occurrences also returns each one's first occurrences. |
| `list_entities` | `GET /entities` | Lists the company's entities, with filtering by a filter expression or a search term. |
| `add_workflow_comment` | `POST /workflows/{id}/comments` | Adds a comment to a workflow's activity feed as the user the agent acts as. Body: {"comment": "Text, with <@jane.doe@example.com> to mention someone"}. |

In a deployment each tool's name starts with the system's, e.g. `ironclad_list_records`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `ironclad_list_records`

`GET /records` · reads

Lists contract records, filtered by type, last update, a filter expression or a search term, a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `page` | query | no | The page number used when paginating through a list of results. |
| `pageSize` | query | no | A limit of the number of results to return. |
| `hydrateEntities` | query | no | Indicates whether to fully hydrate related entities (true) or return minimal information (false). |
| `types` | query | no | Comma separated (no spaces) record types to export. Use the [Retrieve Records Schema](https://developer.ironcladapp.com/reference/list-all-records-metadata) endpoint to retrieve a list of types. |
| `lastUpdated` | query | no | Get records updated since (UTC) |
| `filter` | query | no | Filter records using a formula. The record property ID should be enclosed in brackets `[ ]` and the value should be enclosed in single quotes `' '`. Record properties can be identified using the [Retrieve Records Schema](https://developer.ironcladapp.com/reference/list-all-records-metadata) endpoint |
| `search` | query | no | Free-text search across all record properties, matching the in-app search. Combined with `filter` and any other parameters using logical AND. Maximum 1000 characters. |
| `sortField` | query | no | The field to sort Records. Only one field is supported in the sort operation. |
| `sortDirection` | query | no | The direction the records are sorted by in correlation with the `sortField`. |
| `addressAsObject` | query | no | When true, returns addresses as objects instead of strings. |

### `ironclad_get_record`

`GET /records/{id}` · reads

Returns one contract record: its type, name, status, properties, attachments, links, amendments and parent and child records.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID or Ironclad ID of the Record. |
| `hydrateEntities` | query | no | Indicates whether to fully hydrate related entities (true) or return minimal information (false). |
| `addressAsObject` | query | no | When true, returns addresses as objects instead of strings. |

### `ironclad_get_records_schema`

`GET /records/metadata` · reads

Returns the schema of contract records: the record types and the metadata properties each may have.

It takes no parameters.

### `ironclad_list_workflows`

`GET /workflows` · reads

Lists workflows, filtered by status, template, last update, a filter expression or a search term, a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `page` | query | no | The page number used when paginating through a list of results. |
| `pageSize` | query | no | A limit of the number of results to return. |
| `hydrateEntities` | query | no | Indicates whether to fully hydrate related entities (true) or return minimal information (false). |
| `status` | query | no | Filter the workflows that are listed based on their status. If this parameter is omitted, `active` workflows will be returned. Active workflows include workflows in the Create, Review, Sign, and Archive stages. To get workflows in more than one status, pass a comma-separated list (`status=active,com |
| `template` | query | no | Filter workflows to a specific Template ID. |
| `lastUpdated` | query | no | Retrieve workflows that have been updated since a UTC date. |
| `filter` | query | no | Filter workflows using a formula. The workflow attribute ID should be enclosed in brackets `[ ]` and the value should be enclosed in single quotes `' '`. Workflow attributes for a specific workflow design can be identified using the List All Workflow Schemas |
| `search` | query | no | Free-text search across all workflow properties, matching the in-app search. Combined with `filter` and any other parameters using logical AND. Maximum 1000 characters. |

### `ironclad_get_workflow`

`GET /workflows/{id}` · reads

Returns one workflow: its title, template, step, status, attributes, roles, approvals, signatures and linked records.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The unique identifier or Ironclad ID of a workflow. |
| `hydrateEntities` | query | no | Indicates whether to fully hydrate related entities (true) or return minimal information (false). |

### `ironclad_list_workflow_schemas`

`GET /workflow-schemas` · reads

Lists the workflow templates' schemas, each the fields of a workflow's launch form.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `form` | query | no | The launch form is the only form supported at this time. |

### `ironclad_list_workflow_approvals`

`GET /workflows/{id}/approvals` · reads

Lists a workflow's approvals; only approvals that have been triggered are shown.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The unique identifier or Ironclad ID of a workflow. |

### `ironclad_list_my_approvals`

`GET /me/approvals` · reads

Lists the pending approvals of the user the agent acts as, across all active workflows, oldest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `status` | query | no | The approval status to list. Only `pending` is supported: approvals waiting on the user. |
| `page` | query | no | The page number used when paginating through a list of results. |
| `pageSize` | query | no | The number of approvals to return per page. |
| `sortField` | query | no | The field to sort by. `requestStartTime` is when the user was asked to approve. Rows with the same value are ordered by approval ID. |
| `sortDirection` | query | no | The sort direction. `ASC` lists the oldest first; `DESC` lists the newest first. |

### `ironclad_list_workflow_participants`

`GET /workflows/{id}/participants` · reads

Lists a workflow's participants.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The unique identifier or Ironclad ID of a workflow. |
| `page` | query | no | The page number used when paginating through a list of results. |
| `pageSize` | query | no | A limit of the number of results to return. |
| `email` | query | no | The Ironclad user's email address. |

### `ironclad_list_workflow_comments`

`GET /workflows/{id}/comments` · reads

Lists the comments in a workflow's activity feed.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The unique identifier or Ironclad ID of a workflow. |
| `page` | query | no | The page number used when paginating through a list of results. |
| `pageSize` | query | no | A limit of the number of results to return. |

### `ironclad_list_workflow_documents`

`GET /workflows/{id}/documents` · reads

Lists a workflow's documents, those included in and excluded from the signature packet.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The unique identifier or Ironclad ID of a workflow. |

### `ironclad_list_obligations`

`GET /obligations` · reads

Lists source obligations taken from contracts, with filtering; include=occurrences also returns each one's first occurrences.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `page` | query | no | The page number used when paginating through a list of results. |
| `pageSize` | query | no | A limit of the number of results to return. |
| `filter` | query | no | Filter obligations using a formula. The obligation property ID should be enclosed in brackets `[ ]` and the value should be enclosed in single quotes `' '`. Supported formula operations include the following with documentation found here: <ul> <li>Equals / NotEqual</ |
| `search` | query | no | Free-text search across all obligation properties, matching the in-app search. Combined with `filter` and any other parameters using logical AND. Maximum 1000 characters. |
| `sortField` | query | no | The field to sort by. Default is 'name'. |
| `sortDirection` | query | no | The direction to sort by. Default is 'DESC'. |
| `include` | query | no | Set to `occurrences` to add `occurrences` (each source obligation's first 5 occurrences, ordered by due date with undated last) and `occurrenceCount` (its total) to every obligation in the list. |

### `ironclad_list_entities`

`GET /entities` · reads

Lists the company's entities, with filtering by a filter expression or a search term.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `page` | query | no | The page number used when paginating through a list of results. |
| `pageSize` | query | no | A limit of the number of results to return. |
| `filter` | query | no | Filter entities using a formula. The entity property ID should be enclosed in brackets `[ ]` and the value should be enclosed in single quotes `' '`. Entity properties can be identified using the Get All Entity Relationship Types |
| `search` | query | no | Free-text search across all entity properties, matching the in-app search. Combined with `filter` and any other parameters using logical AND. Maximum 1000 characters. |
| `sortField` | query | no | The field to sort Entities. Only one field is supported in the sort operation. Default is `name`. |
| `sortDirection` | query | no | The direction the entities are sorted by in correlation with the `sortField`. Default is `DESC`. |

### `ironclad_add_workflow_comment`

`POST /workflows/{id}/comments` · writes: left unticked when the tile fills the form

Adds a comment to a workflow's activity feed as the user the agent acts as. Body: {"comment": "Text, with <@jane.doe@example.com> to mention someone"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The unique identifier or Ironclad ID of a workflow. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `/oauth/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it. Every call also carries a second key, `x-as-user-email: <key>`, from the server's secrets.

What to have ready: Your environment's API address (ironcladapp.com, eu1.ironcladapp.com or demo.ironcladapp.com, then /public/api/v1), the client ID and secret of an app made under Company Settings > API with the Client Credentials grant and the scopes below, and the email of the Ironclad user the agent acts as, whose permissions limit what it sees.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `/oauth/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `IRONCLAD_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `public.records.readRecords public.records.readSchemas public.workflows.readWorkflows public.workflows.readSchemas public.workflows.readApprovals public.workflows.readParticipants public.workflows.readComments public.workflows.readDocuments public.workflows.createComments public.obligations.readObligations public.entities.readEntities`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header**, filled with `x-as-user-email: `: add the key after it. It goes to the platform's env file on the server (mode 0600) as `IRONCLAD_API_KEY`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `ironclad_list_records` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/ironclad/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"ironclad_list_records","arguments":{}}}'
```

The server makes `GET /records` on Ironclad with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Ironclad's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Ironclad's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The environment's API address:** `https://ironcladapp.com/public/api/v1` (most customers), `https://eu1.ironcladapp.com/public/api/v1` (EU) or `https://demo.ironcladapp.com/public/api/v1` (demo), the three servers in the OpenAPI document. A separately purchased sandbox may have its own address (authentication page).
- **An OAuth client app.** Company Settings > API > Create new app; the API tab shows only if the instance has the API add-on. Ironclad shows the client ID and secret once. In the app's details, allow the **Client Credentials** grant and the resource scopes the definition asks for. Apps exist per environment and cannot be moved between them. Source: https://developer.ironcladapp.com/reference/register-oauth-client
- **The email of the Ironclad user the agent acts as**, entered as the second key (`x-as-user-email`). Every call is scoped to that user's permissions and the records they can see.

## How sign-in works

- **Client credentials**, which the host supports: `POST https://ironcladapp.com/oauth/token` with `grant_type=client_credentials`, `scope`, and the client ID and secret, which "can be optionally included in the Authorization header prepended with the "Basic" keyword". Tokens last 6 hours; there is no refresh token. Source: https://developer.ironcladapp.com/reference/client-credentials-grant . The definition's `tokenUrl` is `/oauth/token`, on the base URL's origin, so EU and demo work too; `clientAuth` is `basic`.
- **The scope** asked for is the space-separated list of the tools' scopes, each taken from the operation's "OAuth Scope required" line: `public.records.readRecords public.records.readSchemas public.workflows.readWorkflows public.workflows.readSchemas public.workflows.readApprovals public.workflows.readParticipants public.workflows.readComments public.workflows.readDocuments public.workflows.createComments public.obligations.readObligations public.entities.readEntities`. Ironclad says requested scopes must be equal to or a subset of the app's registered scopes.
- **The acting user.** "Requests made with access tokens resulting from the client credentials grant must be made with either the `x-as-user-id` or `x-as-user-email` header" (https://developer.ironcladapp.com/reference/authenticate-a-request ). The host sends it as the OAuth sign-in's second header.
- Legacy access tokens are deprecated and "will be disabled in the near future" (https://developer.ironcladapp.com/reference/legacy-access-token ), so they were not used.
- Unauthenticated `GET /public/api/v1/records` on ironcladapp.com and `GET /public/api/v1/workflows` on demo.ironcladapp.com answered 401 `{"code":"UNAUTHORIZED","message":"invalid authentication token"}` (2026-12-26).

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Ironclad** tile.
2. Enter the address, of the shape `https://ironcladapp.com/public/api/v1` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "ironclad",
    "baseUrl": "https://ironcladapp.com/public/api/v1",
    "clientId": "…",
    "clientSecret": "${IRONCLAD_SECRET}",
    "key": "${IRONCLAD_KEY}"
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

## Connect Ironclad to Claude, ChatGPT, Gemini, Copilot and Grok

Once Ironclad's tools are in a deployed server (here named `ironclad`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/ironclad/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `ironclad_list_records` and so on, only those in the toolsets the key reaches.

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

### How to connect Ironclad to Claude

#### Claude Code

```bash
claude mcp add --transport http ironclad https://ontology.school.edu/<platform>/ironclad/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"ironclad": {"type": "http", "url": "https://ontology.school.edu/<platform>/ironclad/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Ironclad` and the URL `https://ontology.school.edu/<platform>/ironclad/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "ironclad": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/ironclad/mcp",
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
      "content": "Which tools do you have from Ironclad?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/ironclad/mcp",
      "name": "ironclad",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "ironclad"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Ironclad to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Ironclad today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Ironclad?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "ironclad",
      "server_url": "https://ontology.school.edu/<platform>/ironclad/mcp",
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
[mcp_servers.ironclad]
url = "https://ontology.school.edu/<platform>/ironclad/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Ironclad to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ironclad": {
      "httpUrl": "https://ontology.school.edu/<platform>/ironclad/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" ironclad https://ontology.school.edu/<platform>/ironclad/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Ironclad?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "ironclad",
      "url": "https://ontology.school.edu/<platform>/ironclad/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Ironclad that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Ironclad to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ironclad": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ironclad/mcp",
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
copilot mcp add --transport http ironclad https://ontology.school.edu/<platform>/ironclad/mcp \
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
    "ironclad": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ironclad/mcp",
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
    "ironclad": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ironclad/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Ironclad`, a description and the URL `https://ontology.school.edu/<platform>/ironclad/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Ironclad to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Ironclad?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/ironclad/mcp",
      "server_label": "ironclad",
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
    server_url="https://ontology.school.edu/<platform>/ironclad/mcp",
    server_label="ironclad",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http ironclad https://ontology.school.edu/<platform>/ironclad/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.ironclad]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Ironclad that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Ironclad to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "ironclad": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/ironclad/mcp",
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
    "ironclad": {
      "url": "https://ontology.school.edu/<platform>/ironclad/mcp",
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

- **Token request encoding (uncertain).** Ironclad's OAuth OpenAPI document (https://developer.ironcladapp.com/openapi/ironclad-oauth-20-api.json ) lists only `application/json` for the token request body, and the client-credentials page says the parameters go "in JSON format" while printing them as `key=value` lines. The host sends the RFC 6749 form encoding (`application/x-www-form-urlencoded`). Whether Ironclad accepts the form was not tested; if it does not, the sign-in fails at the token step (see "Host support needed").
- **One write.** `add_workflow_comment` posts to a workflow's activity feed as the acting user. `<@email>` mentions a user.
- **Filters.** `list_records` and `list_workflows` take `filter` (Ironclad's filter expression), `search`, `lastUpdated`, `types`/`status`/`template`, and `page`/`pageSize`.
- Scopes are per endpoint; a tool whose scope is missing from the app answers an error for that tool only.

## What was verified and how

- **Source:** all 14 tools are cut from Ironclad's own OpenAPI document, https://developer.ironcladapp.com/openapi/ironclad-public-api.json , listed at https://developer.ironcladapp.com/openapi . (Ironclad's GitHub repository https://github.com/ironclad/openapi says it is deprecated and points to that address.) Each `says` was checked against the operation's description and response schema (record and workflow properties).
- Sign-in facts: the pages linked above, read through https://developer.ironcladapp.com/llms.txt.
- `node scripts/library.mjs ironclad --check` passes (14 endpoints).
- **Live:** only the unauthenticated 401s above. 0 of 14 tools returned data.

## Not verified

- That the token endpoint accepts a form-encoded body with a Basic header.
- Every tool's response with a real token.
- That `x-as-user-email` is accepted on every chosen endpoint (Ironclad says it is required with client-credentials tokens).

## Free test access

Ironclad runs a demo environment, https://demo.ironcladapp.com , with its own client apps, and mentions separately purchased sandbox instances. No page read offers a free developer account; API access needs the API add-on on an Ironclad instance.

## Host support needed

None if Ironclad accepts the form-encoded token request. If it does not, the host would need an option to send the token request as JSON (`{"grant_type": "client_credentials", "client_id", "client_secret", "scope"}`).

## Vendor documents the tools were cut from

- https://developer.ironcladapp.com/openapi/ironclad-public-api.json (version 1)
