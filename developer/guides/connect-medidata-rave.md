# How to connect Medidata Rave EDC to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/medidata-rave.md`](https://github.com/iblai/ontology/blob/main/docs/systems/medidata-rave.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/medidata-rave.png" alt="Medidata Rave EDC logo" width="56" height="56">

ibl.ai/ontology serves Medidata Rave EDC as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Medidata Rave EDC with the credentials you gave the server, which stay on it.

**How it was checked:** Live, partly: some tools were called against a live system and answered; the others stand on the vendor's documents. Details under [What was verified and how](#what-was-verified-and-how).

![The Medidata Rave EDC tile picked under Systems, beside the HTTP API form it fills: name `medidata-rave`, a base URL of the shape `https://innovate.mdsol.com/RaveWebServices`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/medidata-rave.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_version` | `GET /version` | Returns the Rave Web Services version as plain text; it needs no sign-in, so it checks only that the address is right. |
| `list_studies` | `GET /studies` | Lists the clinical studies (with their environments) the signed-in Rave user can see as an EDC user, as ODM XML. |
| `list_architect_studies` | `GET /metadata/studies` | Lists the Architect (study design) projects the user can see, as ODM XML. |
| `list_study_versions` | `GET /metadata/studies/{project_name}/versions` | Lists the published CRF versions of an Architect project, as ODM XML. |
| `get_study_version` | `GET /metadata/studies/{project_name}/versions/{version_oid}` | Returns the full study design (forms, fields, folders, data dictionaries) of one CRF version as ODM metadata XML. |
| `list_study_drafts` | `GET /metadata/studies/{project_name}/drafts` | Lists the CRF drafts of an Architect project, as ODM XML. |
| `list_subjects` | `GET /studies/{study_env}/subjects` | Lists the subjects of a study environment as ODM XML; status=all adds subject workflow status, include adds inactive or deleted subjects. |
| `get_study_data` | `GET /studies/{study_env}/datasets/{dataset_type}` | Returns the clinical data of a whole study environment as ODM XML (can be large: use start for changes since a date). |
| `get_study_form_data` | `GET /studies/{study_env}/datasets/{dataset_type}/{form_oid}` | Returns the clinical data of one form across a study environment as ODM XML. |
| `get_subject_data` | `GET /studies/{study_env}/subjects/{subject_key}/datasets/{dataset_type}` | Returns all clinical data of one subject as ODM XML. |
| `get_audit_records` | `GET /datasets/ClinicalAuditRecords.odm` | Returns the clinical audit trail of a study environment as ODM XML, paged by audit ID: startid where to begin, per_page how many. |
| `list_sites` | `GET /datasets/Sites.odm` | Lists study sites as ODM XML; studyoid narrows to one study environment. |
| `list_study_users` | `GET /datasets/Users.odm` | Lists the users of a study environment as ODM XML; locationoid narrows to one site. |

In a deployment each tool's name starts with the system's, e.g. `medidata_rave_get_version`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `medidata_rave_get_version`

`GET /version` · reads

Returns the Rave Web Services version as plain text; it needs no sign-in, so it checks only that the address is right.

It takes no parameters.

### `medidata_rave_list_studies`

`GET /studies` · reads

Lists the clinical studies (with their environments) the signed-in Rave user can see as an EDC user, as ODM XML.

It takes no parameters.

### `medidata_rave_list_architect_studies`

`GET /metadata/studies` · reads

Lists the Architect (study design) projects the user can see, as ODM XML.

It takes no parameters.

### `medidata_rave_list_study_versions`

`GET /metadata/studies/{project_name}/versions` · reads

Lists the published CRF versions of an Architect project, as ODM XML.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_name` | path | yes | The Rave project (study) name, without an environment. |

### `medidata_rave_get_study_version`

`GET /metadata/studies/{project_name}/versions/{version_oid}` · reads

Returns the full study design (forms, fields, folders, data dictionaries) of one CRF version as ODM metadata XML.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_name` | path | yes | The Rave project (study) name. |
| `version_oid` | path | yes | The CRF version number (an integer) from list_study_versions. |

### `medidata_rave_list_study_drafts`

`GET /metadata/studies/{project_name}/drafts` · reads

Lists the CRF drafts of an Architect project, as ODM XML.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project_name` | path | yes | The Rave project (study) name. |

### `medidata_rave_list_subjects`

`GET /studies/{study_env}/subjects` · reads

Lists the subjects of a study environment as ODM XML; status=all adds subject workflow status, include adds inactive or deleted subjects.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `study_env` | path | yes | The study and environment as Rave writes them, project(environment), e.g. Mediflex(Prod). |
| `status` | query | no | all to add subject-level workflow status. |
| `include` | query | no | inactive, deleted or inactiveAndDeleted. |
| `subjectKeyType` | query | no | SubjectName (default) or SubjectUUID. |
| `links` | query | no | all to add deep links to the output. |

### `medidata_rave_get_study_data`

`GET /studies/{study_env}/datasets/{dataset_type}` · reads

Returns the clinical data of a whole study environment as ODM XML (can be large: use start for changes since a date).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `study_env` | path | yes | The study and environment as Rave writes them, project(environment), e.g. Mediflex(Prod). |
| `dataset_type` | path | yes | regular (coded values) or raw. |
| `start` | query | no | Only data changed since this date, YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS, for an incremental extract. |
| `rawsuffix` | query | no | Adds raw values, each marked with this suffix. |
| `versionitem` | query | no | Adds the subject's CRF version, marked with this name. |
| `codelistsuffix` | query | no | Adds code list OIDs, marked with this suffix. |
| `decodesuffix` | query | no | Adds decoded values of coded items, marked with this suffix. |
| `stdsuffix` | query | no | Adds standard data values, marked with this suffix. |

### `medidata_rave_get_study_form_data`

`GET /studies/{study_env}/datasets/{dataset_type}/{form_oid}` · reads

Returns the clinical data of one form across a study environment as ODM XML.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `study_env` | path | yes | The study and environment as Rave writes them, project(environment), e.g. Mediflex(Prod). |
| `dataset_type` | path | yes | regular (coded values) or raw. |
| `form_oid` | path | yes | The form's OID from the study design. |
| `start` | query | no | Only data changed since this date, YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS, for an incremental extract. |
| `rawsuffix` | query | no | Adds raw values, each marked with this suffix. |
| `versionitem` | query | no | Adds the subject's CRF version, marked with this name. |
| `codelistsuffix` | query | no | Adds code list OIDs, marked with this suffix. |
| `decodesuffix` | query | no | Adds decoded values of coded items, marked with this suffix. |
| `stdsuffix` | query | no | Adds standard data values, marked with this suffix. |

### `medidata_rave_get_subject_data`

`GET /studies/{study_env}/subjects/{subject_key}/datasets/{dataset_type}` · reads

Returns all clinical data of one subject as ODM XML.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `study_env` | path | yes | The study and environment as Rave writes them, project(environment), e.g. Mediflex(Prod). |
| `subject_key` | path | yes | The subject's name (or UUID). |
| `dataset_type` | path | yes | regular (coded values) or raw. |
| `start` | query | no | Only data changed since this date, YYYY-MM-DD or YYYY-MM-DDTHH:MM:SS, for an incremental extract. |
| `rawsuffix` | query | no | Adds raw values, each marked with this suffix. |
| `versionitem` | query | no | Adds the subject's CRF version, marked with this name. |
| `codelistsuffix` | query | no | Adds code list OIDs, marked with this suffix. |
| `decodesuffix` | query | no | Adds decoded values of coded items, marked with this suffix. |
| `stdsuffix` | query | no | Adds standard data values, marked with this suffix. |

### `medidata_rave_get_audit_records`

`GET /datasets/ClinicalAuditRecords.odm` · reads

Returns the clinical audit trail of a study environment as ODM XML, paged by audit ID: startid where to begin, per_page how many.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `studyoid` | query | no | The study and environment as Rave writes them, project(environment), e.g. Mediflex(Prod). |
| `startid` | query | no | The audit ID to start from; 1 by default. |
| `per_page` | query | no | Audit records per page; 100 by default. |
| `mode` | query | no | default, all or enhanced, for more audit subcategories. |

### `medidata_rave_list_sites`

`GET /datasets/Sites.odm` · reads

Lists study sites as ODM XML; studyoid narrows to one study environment.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `studyoid` | query | no | The study and environment as Rave writes them, project(environment), e.g. Mediflex(Prod). |

### `medidata_rave_list_study_users`

`GET /datasets/Users.odm` · reads

Lists the users of a study environment as ODM XML; locationoid narrows to one site.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `studyoid` | query | no | The study and environment as Rave writes them, project(environment), e.g. Mediflex(Prod). |
| `locationoid` | query | no | The study site name to filter by. |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: Your Rave URL with /RaveWebServices after it and a dedicated Rave (not iMedidata) integration user with read rights on the studies, given as the Base64 of username:password.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `MEDIDATA_RAVE_API_KEY`; the stored definition keeps only `Authorization: Basic ${MEDIDATA_RAVE_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `medidata_rave_get_version` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/medidata-rave/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"medidata_rave_get_version","arguments":{}}}'
```

The server makes `GET /version` on Medidata Rave EDC with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Medidata Rave EDC's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Medidata Rave EDC's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The Rave URL with the Rave Web Services directory**, e.g. `https://innovate.mdsol.com/RaveWebServices` (Medidata's developer host) or the customer's own `https://{name}.mdsol.com/RaveWebServices`. Medidata's client library builds the base URL exactly so: "the domain name to end with 'mdsol.com' and the virtual directory to be 'RaveWebServices'" (https://github.com/mdsol/rwslib/blob/develop/docs/source/getting_started.rst).
- **A dedicated Rave integration user** with read rights on the studies the agent needs. The same page: "Requests can be authenticated through Basic Authentication by providing a Rave (not iMedidata) username and password."
- **The credential the host stores** is the Base64 of `username:password`, e.g. `printf 'rws_agent:PASSWORD' | base64`, sent after `Authorization: Basic `.

## How sign-in works

- **HTTP Basic with a Rave user name and password**, a fixed header. Calls run with that user's rights in Rave.
- **Passwords expire.** Medidata's page notes that "a user account associated with MAuth App ID does not have password expiry so MAuth is a better approach to long-term integrations". With Basic, the customer must renew the stored credential whenever Rave forces a password change.
- **MAuth does not fit.** Medidata's preferred machine sign-in signs each request with an app UUID and an RSA private key (`requests_mauth`). The host does not sign requests.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Medidata Rave EDC** tile.
2. Enter the address, of the shape `https://innovate.mdsol.com/RaveWebServices` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "medidata-rave",
    "baseUrl": "https://innovate.mdsol.com/RaveWebServices",
    "key": "${MEDIDATA_RAVE_KEY}"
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

## Connect Medidata Rave EDC to Claude, ChatGPT, Gemini, Copilot and Grok

Once Medidata Rave EDC's tools are in a deployed server (here named `medidata-rave`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/medidata-rave/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `medidata_rave_get_version` and so on, only those in the toolsets the key reaches.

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

### How to connect Medidata Rave EDC to Claude

#### Claude Code

```bash
claude mcp add --transport http medidata-rave https://ontology.school.edu/<platform>/medidata-rave/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"medidata-rave": {"type": "http", "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Medidata Rave EDC` and the URL `https://ontology.school.edu/<platform>/medidata-rave/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "medidata-rave": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/medidata-rave/mcp",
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
      "content": "Which tools do you have from Medidata Rave EDC?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
      "name": "medidata-rave",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "medidata-rave"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Medidata Rave EDC to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Medidata Rave EDC today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Medidata Rave EDC?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "medidata_rave",
      "server_url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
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
[mcp_servers.medidata_rave]
url = "https://ontology.school.edu/<platform>/medidata-rave/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Medidata Rave EDC to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "medidata-rave": {
      "httpUrl": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" medidata-rave https://ontology.school.edu/<platform>/medidata-rave/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Medidata Rave EDC?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "medidata_rave",
      "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Medidata Rave EDC that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Medidata Rave EDC to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "medidata-rave": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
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
copilot mcp add --transport http medidata-rave https://ontology.school.edu/<platform>/medidata-rave/mcp \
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
    "medidata-rave": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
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
    "medidata-rave": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Medidata Rave EDC`, a description and the URL `https://ontology.school.edu/<platform>/medidata-rave/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Medidata Rave EDC to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Medidata Rave EDC?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
      "server_label": "medidata_rave",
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
    server_url="https://ontology.school.edu/<platform>/medidata-rave/mcp",
    server_label="medidata_rave",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http medidata-rave https://ontology.school.edu/<platform>/medidata-rave/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.medidata_rave]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Medidata Rave EDC that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Medidata Rave EDC to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "medidata-rave": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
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
    "medidata-rave": {
      "url": "https://ontology.school.edu/<platform>/medidata-rave/mcp",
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

- **Answers are ODM XML (CDISC), not JSON**, except `get_version` (plain text). The agent receives the XML as text.
- **Study and environment are one value**: `project(environment)`, e.g. `Mediflex(Prod)`, both in the path (`study_env`) and in the `studyoid` query parameter, as rwslib writes it (`"%s(%s)" % (project_name, environment_name)`). The parentheses are sent URL-encoded as `%28`/`%29` by most clients; whether Rave accepts both forms was not confirmed (both answered 401 unauthenticated).
- **Clinical data extracts can be large.** `get_study_data` returns a whole study environment; use `start` for an incremental extract, or the form or subject tools.
- **Audit records page by ID**: `startid` and `per_page` (100 by default).
- **No writes.** Rave's data-posting endpoint (`webservice.aspx?PostODMClinicalData`) was left out on purpose.

## What was verified and how

- **Medidata's own API reference (learn.medidata.com, "Rave Web Services" bundle) is behind a Medidata sign-in**: `https://learn.medidata.com/en-US/bundle/rave-web-services/page/odm_operational_data_model_adapter.html` answered 302 to `/login` on 2026-12-26. So every path and parameter was taken from **Medidata's own open-source RWS client in its GitHub organisation**, https://github.com/mdsol/rwslib (branch `develop`, last pushed 2026-11-04): `rwslib/rws_requests/__init__.py` (`VersionRequest`, `ClinicalStudiesRequest`, `MetadataStudiesRequest`, `StudyVersionsRequest`, `StudyVersionRequest`, `StudyDraftsRequest`, `StudySubjectsRequest`, `StudyDatasetRequest`, `SubjectDatasetRequest`), `rwslib/rws_requests/odm_adapter.py` (`AuditRecordsRequest`, `SitesMetadataRequest`, `UsersRequest`) and `docs/source/getting_started.rst` (base URL and sign-in).
- `node scripts/library.mjs medidata-rave --check` passes (13 endpoints).
- **Live, without credentials, against `https://innovate.mdsol.com/RaveWebServices`, 2026-12-26:**
  - `GET /version` answered 200 `1.16.0` (text/plain) and `GET /version/build` answered `2026.1.0.0`: `get_version` works with no sign-in.
  - `GET /studies`, `GET /metadata/studies`, `GET /metadata/studies/Mediflex/versions`, `GET /studies/Mediflex(Prod)/subjects`, `GET /studies/Mediflex%28Prod%29/datasets/regular`, `GET /datasets/Sites.odm` and `GET /datasets/ClinicalAuditRecords.odm?studyoid=Mediflex(Prod)` each answered 401 "Authorization Header not provided": the paths exist and want the Basic header.

## Not verified

- **No authenticated call**, so no tool except `get_version` has returned data.
- The paths come from Medidata's client library, not from the signed-in reference; a Medidata customer with learn.medidata.com access should compare them with the "Rave Web Services" bundle, in particular the query options (`status`, `include`, `subjectKeyType`, `links`, the dataset suffixes, `mode`).
- Whether the gateway passes an XML answer through unchanged.

## Free test access

None self-service. Medidata's rwslib page says integration access to a Rave environment comes through Medidata's _Developer Central_ programme, by application: https://www.mdsol.com/en/who-we-are/clients-partners/developer-central/ . Customers use their own Rave URL and a test study environment.

## Host support needed

- None for Basic sign-in (the customer Base64-encodes `username:password` themselves).
- MAuth (Medidata's non-expiring machine sign-in) would need request signing with an RSA key.
