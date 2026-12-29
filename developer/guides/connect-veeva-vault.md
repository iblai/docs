# How to connect Veeva Vault to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/veeva-vault.md`](https://github.com/iblai/ontology/blob/main/docs/systems/veeva-vault.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/veeva-vault.png" alt="Veeva Vault logo" width="56" height="56">

ibl.ai/ontology serves Veeva Vault as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Veeva Vault with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Veeva Vault tile picked under Systems, beside the HTTP API form it fills: name `veeva-vault`, a base URL of the shape `https://myvault.veevavault.com/api/v26.3`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/veeva-vault.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `query` | `POST /query` | Runs a Vault Query Language (VQL) query and returns the matching records, e.g. q=SELECT id, name__v, status__v FROM documents WHERE type__v = 'Standard Operating Procedure' or SELECT id, name__v FROM product__v; no body is needed. Results page through next_page URLs in responseDetails. |
| `get_document` | `GET /objects/documents/{doc_id}` | Returns all metadata of a document's latest version: name, type, lifecycle, status, version numbers, owner and every field. |
| `list_document_versions` | `GET /objects/documents/{doc_id}/versions` | Lists every version of a document, each with its major and minor version number and a link to it. |
| `get_document_version_text` | `GET /objects/documents/{doc_id}/versions/{major_version}/{minor_version}/text` | Returns the plain text of one document version. |
| `list_document_relationships` | `GET /objects/documents/{doc_id}/versions/{major_version}/{minor_version}/relationships` | Lists all relationships of one document version, such as supporting documents and references, with the target document and version. |
| `list_document_annotations` | `GET /objects/documents/{doc_id}/versions/{major_version}/{minor_version}/annotations` | Lists the annotations on one document version (notes, links, anchors and more; replies only when asked), needing View Content permission on it. |
| `get_document_audit_trail` | `GET /objects/documents/{doc_id}/audittrail` | Returns the complete audit history of one document, optionally between start_date and end_date and for chosen events. |
| `list_document_types` | `GET /metadata/objects/documents/types` | Lists all document types, the top level of the Type > Subtype > Classification hierarchy. |
| `list_objects` | `GET /metadata/vobjects` | Lists all Vault objects in the Vault (standard and custom), with their names and labels. |
| `get_object_metadata` | `GET /metadata/vobjects/{object_name}` | Returns the metadata of one Vault object: its fields, relationships and settings. |
| `get_object_record` | `GET /vobjects/{object_name}/{object_record_id}` | Returns one object record with its field values. |
| `get_binder` | `GET /objects/binders/{binder_id}` | Returns a binder's fields and the first level of its structure; depth=all returns every level. |
| `list_workflows` | `GET /objects/objectworkflows` | Lists current, cancelled and completed workflow instances, either for one object record (object__v and record_id__v) or for a participant (participant=me() for the caller). |
| `list_workflow_tasks` | `GET /objects/objectworkflows/tasks` | Lists workflow tasks, either for one object record (object__v and record_id__v) or for an assignee (assignee__v=me() for the caller's own tasks). |
| `get_workflow_task` | `GET /objects/objectworkflows/tasks/{task_id}` | Returns the details of one workflow task: its workflow, assignee, status, due date and the record it is on. |
| `get_current_user` | `GET /objects/users/me` | Returns the user the token belongs to; a check that the sign-in works. |

In a deployment each tool's name starts with the system's, e.g. `veeva_vault_query`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `veeva_vault_query`

`POST /query` · reads (a question sent as a POST, ticked as a read)

Runs a Vault Query Language (VQL) query and returns the matching records, e.g. q=SELECT id, name__v, status__v FROM documents WHERE type__v = 'Standard Operating Procedure' or SELECT id, name__v FROM product__v; no body is needed. Results page through next_page URLs in responseDetails.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | A VQL query of up to 50,000 characters, e.g. SELECT id, name__v FROM documents. Sent as a query parameter. |
| `body` | body | yes | The JSON body to send, as one object. |

### `veeva_vault_get_document`

`GET /objects/documents/{doc_id}` · reads

Returns all metadata of a document's latest version: name, type, lifecycle, status, version numbers, owner and every field.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `doc_id` | path | yes | The document id field value. |

### `veeva_vault_list_document_versions`

`GET /objects/documents/{doc_id}/versions` · reads

Lists every version of a document, each with its major and minor version number and a link to it.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `doc_id` | path | yes | The document id field value. |

### `veeva_vault_get_document_version_text`

`GET /objects/documents/{doc_id}/versions/{major_version}/{minor_version}/text` · reads

Returns the plain text of one document version.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `doc_id` | path | yes | The document id field value. |
| `major_version` | path | yes | The document major_version_number__v field value. |
| `minor_version` | path | yes | The document minor_version_number__v field value. |

### `veeva_vault_list_document_relationships`

`GET /objects/documents/{doc_id}/versions/{major_version}/{minor_version}/relationships` · reads

Lists all relationships of one document version, such as supporting documents and references, with the target document and version.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `doc_id` | path | yes | The document id field value. |
| `major_version` | path | yes | The document major_version_number__v field value. |
| `minor_version` | path | yes | The document minor_version_number__v field value. |

### `veeva_vault_list_document_annotations`

`GET /objects/documents/{doc_id}/versions/{major_version}/{minor_version}/annotations` · reads

Lists the annotations on one document version (notes, links, anchors and more; replies only when asked), needing View Content permission on it.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `doc_id` | path | yes | The document id field value. |
| `major_version` | path | yes | The document major_version_number__v field value. |
| `minor_version` | path | yes | The document minor_version_number__v field value. |
| `annotation_types` | query | no | Comma-separated types, e.g. note__sys,anchor__sys; omitted means all types except reply__sys. |
| `limit` | query | no | Records per page, 1 to 500; defaults to 500. |
| `offset` | query | no | Offset from the first record, for paging. |
| `pagination_id` | query | no | The identifier Vault returned for a paginated result. |

### `veeva_vault_get_document_audit_trail`

`GET /objects/documents/{doc_id}/audittrail` · reads

Returns the complete audit history of one document, optionally between start_date and end_date and for chosen events.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `doc_id` | path | yes | The document ID for which to retrieve audit history. |
| `start_date` | query | no | YYYY-MM-DDTHH:MM:SSZ, e.g. 2018-01-15T07:00:00Z; defaults to the Vault's creation date. |
| `end_date` | query | no | YYYY-MM-DDTHH:MM:SSZ; defaults to today. |
| `events` | query | no | Comma-separated, case-sensitive audit events, e.g. WorkflowCompletion,TaskAssignment; omitted means all. |

### `veeva_vault_list_document_types`

`GET /metadata/objects/documents/types` · reads

Lists all document types, the top level of the Type > Subtype > Classification hierarchy.

It takes no parameters.

### `veeva_vault_list_objects`

`GET /metadata/vobjects` · reads

Lists all Vault objects in the Vault (standard and custom), with their names and labels.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `loc` | query | no | true to include localized label strings. |

### `veeva_vault_get_object_metadata`

`GET /metadata/vobjects/{object_name}` · reads

Returns the metadata of one Vault object: its fields, relationships and settings.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `object_name` | path | yes | The object name__v field value, e.g. product__v, country__v, custom_object__c. |
| `loc` | query | no | true to include localized label strings. |

### `veeva_vault_get_object_record`

`GET /vobjects/{object_name}/{object_record_id}` · reads

Returns one object record with its field values.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `object_name` | path | yes | The object name__v field value, e.g. product__v. |
| `object_record_id` | path | yes | The object record id field value. |

### `veeva_vault_get_binder`

`GET /objects/binders/{binder_id}` · reads

Returns a binder's fields and the first level of its structure; depth=all returns every level.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `binder_id` | path | yes | The binder id field value. |
| `depth` | query | no | all to retrieve every level; omitted means the first level only. |

### `veeva_vault_list_workflows`

`GET /objects/objectworkflows` · reads

Lists current, cancelled and completed workflow instances, either for one object record (object__v and record_id__v) or for a participant (participant=me() for the caller).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `object__v` | query | no | The Vault object name__v; required with record_id__v when participant is not used. |
| `record_id__v` | query | no | The object record id. |
| `participant` | query | no | A user id, or me() for the caller's own workflows. |
| `status__v` | query | no | One or more of active__v, completed__v, cancelled__v, comma-separated. |
| `offset` | query | no | Offset from the first record, for paging. |
| `page_size` | query | no | Records per page, 200 by default, up to 1000. |

### `veeva_vault_list_workflow_tasks`

`GET /objects/objectworkflows/tasks` · reads

Lists workflow tasks, either for one object record (object__v and record_id__v) or for an assignee (assignee__v=me() for the caller's own tasks).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `object__v` | query | no | The Vault object name__v; required with record_id__v when assignee__v is not used. |
| `record_id__v` | query | no | The object record id. |
| `assignee__v` | query | no | A user id, or me() for the caller's own tasks. |
| `status__v` | query | no | One or more status names, e.g. available__v,completed__v. |
| `offset` | query | no | Offset from the first record, for paging. |
| `page_size` | query | no | Records per page, 200 by default, up to 1000. |

### `veeva_vault_get_workflow_task`

`GET /objects/objectworkflows/tasks/{task_id}` · reads

Returns the details of one workflow task: its workflow, assignee, status, due date and the record it is on.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `task_id` | path | yes | The task id field value. |
| `loc` | query | no | true to include localized strings. |

### `veeva_vault_get_current_user`

`GET /objects/users/me` · reads

Returns the user the token belongs to; a check that the sign-in works.

It takes no parameters.

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: Your Vault's address with the API version (https://{vault}.veevavault.com/api/v26.3) and an API access token (it starts veeva-vault-) generated for a dedicated integration user with API access and read permissions.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `VEEVA_VAULT_API_KEY`; the stored definition keeps only `Authorization: Bearer ${VEEVA_VAULT_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `veeva_vault_list_document_types` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/veeva-vault/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"veeva_vault_list_document_types","arguments":{}}}'
```

The server makes `GET /metadata/objects/documents/types` on Veeva Vault with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Veeva Vault's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Veeva Vault's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The Vault's API address with the version**, e.g. `https://myvault.veevavault.com/api/v26.3`. The tools' paths are written after `/api/{version}`, so the version sits in the base URL and the customer can change it there (for example to `v26.2`) without touching the tools. Endpoint structure: https://general.veevavault.dev/vault-api/getting-started/endpoint-structure/
- **An API access token** (its value starts `veeva-vault-`) for a dedicated integration user whose security profile grants API access and read permission on the documents and objects the agent needs. Source: https://general.veevavault.dev/vault-api/explanation/api-access-tokens/
  - A user can generate one for themselves in the Vault UI (their profile page) or through the API: authenticate once with user name and password (`POST /api/{version}/auth`), then `POST /api/{version}/objects/users/me/api_access_token__sys` with `name__v` and an optional `expiry_date__v`. Sources: https://general.veevavault.dev/vault-api/getting-started/authenticating/ and https://general.veevavault.dev/vault-api/api-reference/26.3/users/api-access-tokens/generate-my-api-access-token/
  - The value is shown once. Each user may hold up to 25 active tokens. The getting-started page says a token "may be valid for up to 90 days", so plan a renewal.
  - Tokens are tied to one Vault: they are not copied into a new sandbox or a production Vault promoted from pre-production, and are deleted if the user is converted to VeevaID (same explanation page).

## How sign-in works

- **A fixed header: `Authorization: Bearer veeva-vault-…`.** The explanation page: "The Authorization HTTP header accepts the access token value preceded by the Bearer keyword", with the example `curl -X GET -H "Authorization: Bearer veeva-vault-B5A79AAD..." https://myvault.veevavault.com/api/v26.2/metadata/vobjects/product__v`. The user-name-and-password reference now says "We recommend using API access tokens to authenticate to Vault API."
- **Why not the session sign-in.** `POST /api/{version}/auth` takes `username` and `password` as a form and answers `{"responseStatus": "SUCCESS", "sessionId": "…"}`, sent later as `Authorization: {sessionId}` with no Bearer word. The host's `password` grant expects `access_token` in the answer and sends `Bearer`, so it does not fit. Sessions also end after the Vault's inactivity timeout and at 48 hours at most (https://general.veevavault.dev/vault-api/explanation/session-management/).
- **Why not OAuth 2.0 / OIDC.** Vault's OAuth route (`POST https://login.veevavault.com/auth/oauth/session/{oath_oidc_profile_id}` with the customer's IdP access token as a bearer) also returns a Vault `sessionId`, not an OAuth token, so no supported grant fits it (https://general.veevavault.dev/vault-api/api-reference/26.3/authentication/oauth-20-openid-connect/). Vault has no client-credentials grant of its own.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Veeva Vault** tile.
2. Enter the address, of the shape `https://myvault.veevavault.com/api/v26.3` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "veeva-vault",
    "baseUrl": "https://myvault.veevavault.com/api/v26.3",
    "key": "${VEEVA_VAULT_KEY}"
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

## Connect Veeva Vault to Claude, ChatGPT, Gemini, Copilot and Grok

Once Veeva Vault's tools are in a deployed server (here named `veeva-vault`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/veeva-vault/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `veeva_vault_query` and so on, only those in the toolsets the key reaches.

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

### How to connect Veeva Vault to Claude

#### Claude Code

```bash
claude mcp add --transport http veeva-vault https://ontology.school.edu/<platform>/veeva-vault/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"veeva-vault": {"type": "http", "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Veeva Vault` and the URL `https://ontology.school.edu/<platform>/veeva-vault/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "veeva-vault": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/veeva-vault/mcp",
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
      "content": "Which tools do you have from Veeva Vault?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
      "name": "veeva-vault",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "veeva-vault"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Veeva Vault to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Veeva Vault today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Veeva Vault?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "veeva_vault",
      "server_url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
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
[mcp_servers.veeva_vault]
url = "https://ontology.school.edu/<platform>/veeva-vault/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Veeva Vault to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "veeva-vault": {
      "httpUrl": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" veeva-vault https://ontology.school.edu/<platform>/veeva-vault/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Veeva Vault?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "veeva_vault",
      "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Veeva Vault that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Veeva Vault to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "veeva-vault": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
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
copilot mcp add --transport http veeva-vault https://ontology.school.edu/<platform>/veeva-vault/mcp \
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
    "veeva-vault": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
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
    "veeva-vault": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Veeva Vault`, a description and the URL `https://ontology.school.edu/<platform>/veeva-vault/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Veeva Vault to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Veeva Vault?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
      "server_label": "veeva_vault",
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
    server_url="https://ontology.school.edu/<platform>/veeva-vault/mcp",
    server_label="veeva_vault",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http veeva-vault https://ontology.school.edu/<platform>/veeva-vault/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.veeva_vault]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Veeva Vault that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Veeva Vault to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "veeva-vault": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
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
    "veeva-vault": {
      "url": "https://ontology.school.edu/<platform>/veeva-vault/mcp",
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

- **No OpenAPI document.** Veeva publishes its reference as web pages and a Postman collection, not an OpenAPI document, so every tool is hand-written under `extra`, each checked against its reference page (listed below).
- **Listing records is done with VQL.** The reference pages for "Retrieve Object Records" and binders say to use VQL (or Direct Data API) to list records, e.g. `SELECT id, name__v FROM product__v` or `SELECT id FROM binders`; there is no plain list endpoint. The `query` tool is the way to find documents and records, and it only reads, so it is listed in `ask`.
- **`query` sends `q` as a query parameter.** The reference documents `q` as a form body field (`application/x-www-form-urlencoded`) and adds that "submitting the query as a query parameter instead may cause you to exceed the maximum URL length", i.e. the query-parameter form is accepted but long queries may not fit. The host sends POST bodies as JSON, which Vault's query endpoint does not list, hence the query parameter.
- **Paging:** VQL answers carry `responseDetails` with `next_page` / `previous_page` URLs; workflow lists take `offset` and `page_size` (200 by default, up to 1000); annotations take `limit` (up to 500) and `pagination_id`.
- **Document versions** are addressed by `major_version` and `minor_version` (the document's `major_version_number__v` and `minor_version_number__v`), which `get_document` and `list_document_versions` return.
- **Workflow lists need a filter:** either `object__v` with `record_id__v`, or `participant` (workflows) / `assignee__v` (tasks); `me()` means the token's user.
- **No writes** were included (Vault is usually a validated GxP system).
- **Authentication rate limits** apply per user name and domain to `/auth`; with a token the host does not call `/auth`.

## What was verified and how

- **Every path and parameter** was read from Veeva's own Vault API v26.3 reference at https://general.veevavault.dev/vault-api/api-reference/26.3/ on 2026-12-26: Submitting a Query (`vault-query-language-vql/submitting-a-query`), Retrieve Document, Retrieve Document Versions, Retrieve Document Version Text (`documents/retrieve-documents/…`), Retrieve Document Relationships (`documents/document-relationships/retrieve-document-relationships`), Read Annotations by Document Version and Type (`documents/document-annotations/…`), Retrieve Complete Audit History for a Single Document (`logs/audit-history/…`), Retrieve All Document Types, Retrieve Object Collection, Retrieve Object Metadata, Retrieve Object Record (`vault-objects/…`), Retrieve Binder (`binders/retrieve-binders/retrieve-binder`), Retrieve Workflows, Retrieve Workflow Tasks, Retrieve Workflow Task Details (`workflows/…`) and Validate Session User (`users/validate-session-user`).
- `node scripts/library.mjs veeva-vault --check` passes (16 endpoints).
- **The token header** and token lifetime: the explanation and getting-started pages above.
- **No live call** reached a Vault: there is no public Vault, and a made-up Vault host does not resolve. `https://login.veevavault.com/api/v26.3/objects/users/me` answered 404 (login.veevavault.com is Veeva's sign-in host, not a Vault), which says nothing about the paths.

## Not verified

- **No call was made with or without a token** against a real Vault, so no tool has returned data and no 401 was observed.
- Whether `POST /query` with `q` as a query parameter and a JSON content type (or an empty body) is accepted: the reference implies the query-parameter form works but documents only form-encoded bodies. If it is refused, the query tool needs host support for a form body (below).
- Whether an access token is accepted on API versions older than the one the explanation's example uses (v26.2). The "Generate My API Access Token" endpoints appear in the v26.3 reference and not in v26.1 or v25.3, so keep the base URL on v26.2 or later.
- The 90-day figure comes from the getting-started page's wording ("may be valid for up to 90 days"); the exact maximum was not checked elsewhere.

## Free test access

Veeva's own pages describe no free developer Vault that can be had without a contract. Sandboxes are created from a customer's own Vault against its sandbox entitlements (https://general.veevavault.dev/vault-api/api-reference/26.2/sandbox-vaults/retrieve-sandboxes/), and an access token for a sandbox is made with "Generate API Access Token for Sandbox". The customer should use a sandbox Vault for testing.

## Host support needed

- None for the token sign-in.
- For long VQL queries: a way to send a POST body as `application/x-www-form-urlencoded` (`q=…`), which is how Veeva documents the query endpoint.
