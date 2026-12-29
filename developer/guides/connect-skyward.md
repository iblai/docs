# How to connect Skyward SMS 2.0 to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/skyward.md`](https://github.com/iblai/ontology/blob/main/docs/systems/skyward.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/skyward.png" alt="Skyward SMS 2.0 logo" width="56" height="56">

ibl.ai/ontology serves Skyward SMS 2.0 as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Skyward SMS 2.0 with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Skyward SMS 2.0 tile picked under Systems, beside the HTTP API form it fills: name `skyward`, a base URL of the shape `https://school.k12.state.us/api`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/skyward.png)

The pick file reads Skyward's **LMS API, version 1**, the REST API Skyward's API Server installs beside SMS 2.0 (Student Management or the combined School Management database). The same server also serves a OneRoster 1.1 API at `{API URL}/ims/oneroster/v1p1/`. This file does not cover that API, and it does not cover Skyward Qmlativ.

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_schools` | `GET /v1/schools` | Lists the district's schools. |
| `list_students` | `GET /v1/students` | Lists students; username finds one by sign-in name. |
| `find_students_by_last_name` | `GET /v1/studentsByLastName` | Lists students whose last names fall between lastNameLow and lastNameHigh. |
| `get_student` | `GET /v1/students/{nameId}` | Returns one student by Name ID. |
| `list_school_students` | `GET /v1/schools/{schoolId}/students` | Lists a school's students. |
| `list_staff` | `GET /v1/staffmembers` | Lists staff members; username or employeeId finds one. |
| `get_staff_member` | `GET /v1/staffmembers/{nameId}` | Returns one staff member by Name ID. |
| `list_school_sections` | `GET /v1/schools/{schoolId}/sections` | Lists a school's class sections for a school year (the current one if left out). |
| `get_section` | `GET /v1/sections/{sectionId}` | Returns one class section. |
| `list_section_enrollments` | `GET /v1/sections/{sectionId}/enrollments` | Lists the enrollments in a section: who is in the class. |
| `list_student_enrollments` | `GET /v1/students/{nameId}/enrollments` | Lists a student's section enrollments, i.e. their schedule; the school's current year if schoolYear is left out. |
| `list_grading_periods` | `GET /v1/schools/{schoolId}/gradingperiods` | Lists a school's grading periods for a school year. |
| `list_guardians` | `GET /v1/guardians` | Lists guardians; studentNameId gives one student's guardians. |
| `list_section_assignments` | `GET /v1/sections/{sectionId}/assignments` | Lists the gradebook assignments of a section. |
| `get_assignment_score` | `GET /v1/assignments/{assignmentId}/assignmentscores` | Returns one student's score on a gradebook assignment; studentNameId is required. |

In a deployment each tool's name starts with the system's, e.g. `skyward_list_schools`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `skyward_list_schools`

`GET /v1/schools` · reads

Lists the district's schools.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_list_students`

`GET /v1/students` · reads

Lists students; username finds one by sign-in name.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `username` | query | no | — |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_find_students_by_last_name`

`GET /v1/studentsByLastName` · reads

Lists students whose last names fall between lastNameLow and lastNameHigh.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `lastNameLow` | query | no | — |
| `lastNameHigh` | query | no | — |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_get_student`

`GET /v1/students/{nameId}` · reads

Returns one student by Name ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `nameId` | path | yes | — |

### `skyward_list_school_students`

`GET /v1/schools/{schoolId}/students` · reads

Lists a school's students.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schoolId` | path | yes | — |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_list_staff`

`GET /v1/staffmembers` · reads

Lists staff members; username or employeeId finds one.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `username` | query | no | — |
| `employeeId` | query | no | — |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_get_staff_member`

`GET /v1/staffmembers/{nameId}` · reads

Returns one staff member by Name ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `nameId` | path | yes | — |

### `skyward_list_school_sections`

`GET /v1/schools/{schoolId}/sections` · reads

Lists a school's class sections for a school year (the current one if left out).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schoolId` | path | yes | Unique School Id |
| `schoolYear` | query | no | School Year |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_get_section`

`GET /v1/sections/{sectionId}` · reads

Returns one class section.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sectionId` | path | yes | — |

### `skyward_list_section_enrollments`

`GET /v1/sections/{sectionId}/enrollments` · reads

Lists the enrollments in a section: who is in the class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sectionId` | path | yes | Unique Section Id |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_list_student_enrollments`

`GET /v1/students/{nameId}/enrollments` · reads

Lists a student's section enrollments, i.e. their schedule; the school's current year if schoolYear is left out.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `nameId` | path | yes | Unique Name Id |
| `schoolId` | query | no | Course's School |
| `schoolYear` | query | no | Course's Year |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_list_grading_periods`

`GET /v1/schools/{schoolId}/gradingperiods` · reads

Lists a school's grading periods for a school year.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schoolId` | path | yes | — |
| `schoolYear` | query | no | — |
| `periodNbr` | query | no | — |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_list_guardians`

`GET /v1/guardians` · reads

Lists guardians; studentNameId gives one student's guardians.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `guardianNameId` | query | no | — |
| `studentNameId` | query | no | — |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_list_section_assignments`

`GET /v1/sections/{sectionId}/assignments` · reads

Lists the gradebook assignments of a section.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sectionId` | path | yes | Section Unique Id |
| `paging.limit` | query | no | The number of items per page |
| `paging.cursor` | query | no | The cursor to the next page |

### `skyward_get_assignment_score`

`GET /v1/assignments/{assignmentId}/assignmentscores` · reads

Returns one student's score on a gradebook assignment; studentNameId is required.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `assignmentId` | path | yes | — |
| `studentNameId` | query | no | — |

## How does the server sign in?

OAuth 2.0 password grant, the key and secret as username and password; token address `./token`, under the system's own address; username and password in the form body, no client header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: The LMS API URL, and a Key and Secret generated for a secured Organization user (Product Setup > Skyward Contact Access > Security > Secured User > API), entered as the username and password; the host trades them at {API URL}/token. The API Server must be installed.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Password grant**.
- **Token URL**, filled with `./token`.
- **Username**: the vendor's key (kept in the definition; it is not a secret).
- **Password**: the vendor's secret; it goes to the platform's env file on the server (mode 0600) as `SKYWARD_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `skyward_list_schools` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/skyward/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"skyward_list_schools","arguments":{}}}'
```

The server makes `GET /v1/schools` on Skyward SMS 2.0 with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Skyward SMS 2.0's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Skyward SMS 2.0's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

1. **The API Server must be installed.** It is a separate IIS web application. Self-hosted districts install it themselves from the Launch Kit. For cloud-hosted and Managed Services districts, Skyward IT Services installs it after the district opens a service call. Minimum version for the LMS API: 05.16.06.00.10 (2016 June Release + Addendum 10). Source: Skyward, _API Server Launch Kit_ (12.21.2023), https://support.skyward.com/DeptDocs/Corporate/IT%20Services/Public%20Website/Technical%20Information/system/current_requirements/Api%20Server%20Launch%20kit.pdf
2. **Create a secured user for the vendor.** Go to Product Setup > Skyward Contact Access > Security > Users > Secured User, then click Add. Choose the Organization radio button and enter the vendor's name. Save the address and demographic screens (both optional), then save the Security Info. The user must stay an Active Secured User.
3. **Generate the key and secret.** Highlight the new Organization user, click the **API** button in the lower right corner, and click **Generate a New Secret**. The key and secret on that screen are what we use. The password on the Security Information page is not used by the API. Source: the Launch Kit, pages 14–16, and Skyward, _API Quick Start Guide_ (05/21/2020), https://support.skyward.com/DeptDocs/Corporate/Documentation/Public%20Website/Tutorials/Software/4402515_API_Quick_Start_Guide.pdf
4. **Give us the API URL.** It is listed at Product Setup > Skyward Contact Access > District Setup > Configuration > API Configuration. Use the **LMS API URL**, not the OneRoster API URL. The Launch Kit's examples are `https://school.k12.state.us/api` (on premises) and `https://skyward.iscorp.com/APIdistrictnameSTU` (ISCorp hosted).

## How sign-in works

Skyward's own Swagger page gets a token like this (its `SAPI-SwaggerExtensions-onComplete` script, served at `{API URL}/swagger/ui/ext/SAPI-SwaggerExtensions-onComplete-js`):

```
POST {API URL}/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=<Key>&password=<Secret>
```

The answer is JSON carrying `access_token`. Every call then sends `Authorization: Bearer <access_token>`.

This is the OAuth 2.0 resource-owner **password** grant, with the key and secret sent as username and password. The pick file uses the host's `password` grant with the token address `./token`, a path under the API URL, so the server signs in itself and renews the token.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Skyward SMS 2.0** tile.
2. Enter the address, of the shape `https://school.k12.state.us/api` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "skyward",
    "baseUrl": "https://school.k12.state.us/api",
    "clientId": "…",
    "clientSecret": "${SKYWARD_SECRET}"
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

## Connect Skyward SMS 2.0 to Claude, ChatGPT, Gemini, Copilot and Grok

Once Skyward SMS 2.0's tools are in a deployed server (here named `skyward`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/skyward/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `skyward_list_schools` and so on, only those in the toolsets the key reaches.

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

### How to connect Skyward SMS 2.0 to Claude

#### Claude Code

```bash
claude mcp add --transport http skyward https://ontology.school.edu/<platform>/skyward/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"skyward": {"type": "http", "url": "https://ontology.school.edu/<platform>/skyward/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Skyward SMS 2.0` and the URL `https://ontology.school.edu/<platform>/skyward/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "skyward": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/skyward/mcp",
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
      "content": "Which tools do you have from Skyward SMS 2.0?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/skyward/mcp",
      "name": "skyward",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "skyward"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Skyward SMS 2.0 to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Skyward SMS 2.0 today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Skyward SMS 2.0?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "skyward",
      "server_url": "https://ontology.school.edu/<platform>/skyward/mcp",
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
[mcp_servers.skyward]
url = "https://ontology.school.edu/<platform>/skyward/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Skyward SMS 2.0 to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "skyward": {
      "httpUrl": "https://ontology.school.edu/<platform>/skyward/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" skyward https://ontology.school.edu/<platform>/skyward/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Skyward SMS 2.0?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "skyward",
      "url": "https://ontology.school.edu/<platform>/skyward/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Skyward SMS 2.0 that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Skyward SMS 2.0 to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "skyward": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/skyward/mcp",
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
copilot mcp add --transport http skyward https://ontology.school.edu/<platform>/skyward/mcp \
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
    "skyward": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/skyward/mcp",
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
    "skyward": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/skyward/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Skyward SMS 2.0`, a description and the URL `https://ontology.school.edu/<platform>/skyward/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Skyward SMS 2.0 to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Skyward SMS 2.0?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/skyward/mcp",
      "server_label": "skyward",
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
    server_url="https://ontology.school.edu/<platform>/skyward/mcp",
    server_label="skyward",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http skyward https://ontology.school.edu/<platform>/skyward/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.skyward]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Skyward SMS 2.0 that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Skyward SMS 2.0 to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "skyward": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/skyward/mcp",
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
    "skyward": {
      "url": "https://ontology.school.edu/<platform>/skyward/mcp",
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

- **Paging is cursor-based.** The parameters are `paging.limit` (items per page) and `paging.cursor` (the cursor to the next page). Where the next cursor is returned (response header or body) is not stated in the Swagger document.
- **Read-only unless licensed.** The LMS API is read-only unless the district buys the LMS/OneRoster API license. The pick file uses only GETs.
- **IDs.** People are keyed by a Skyward `nameId`. Sections, schools and assignments have their own unique IDs.
- **School year.** Year-scoped endpoints use the school's current year when `schoolYear` is left out (stated on the enrollment endpoints).
- **Per-district path.** A server hosting several districts serves one IIS application per district, e.g. `https://{DNSNAME}/DistrictOneAPI` (Launch Kit, "Advanced Configuration Options"). The API URL therefore differs per district, and the base URL is left blank.
- **State builds.** The demo document includes Florida-only endpoints (`/v1/students/florida`, …). A district's own build may differ. The district's own Swagger page at `{API URL}/swagger/ui/index` is authoritative.
- **Gradebook data.** `get_assignment_score` requires `studentNameId`. There is no attendance-record endpoint in the document; there are only absence reasons and absence types, which are not picked.

## What was verified and how

- **Endpoints, paths and query parameters:** read from Skyward's own Swagger 2.0 document, "Skyward API Version 1", served unauthenticated by Skyward's demo server at https://esdemo1.skyward.com/api/swagger/docs/1 (basePath `/API`). The builder checks every pick against this document. Fetched 2026-12-26.
- **The OneRoster 1.1 operation list** (not used here): https://esdemo1.skyward.com/api/swagger/docs/OneRoster. The demo URL `https://esdemo1.skyward.com/api/ims/oneroster/v1p1/` also appears in Google's Classroom SIS guide.
- **The token request:** Skyward's Swagger UI script at https://esdemo1.skyward.com/api/swagger/ui/ext/SAPI-SwaggerExtensions-onComplete-js.
- **Credential steps, API URL format, licensing and versions:** the Launch Kit and Quick Start Guide PDFs linked above.
- **What was fetched:** documentation only. No token was requested and no data endpoint was called. **No live read was made.** The host's password-grant request (form fields, no client header, `./token` resolved under the API URL) is checked by unit tests against a stub, not against Skyward.

## Not verified

- The token's lifetime, and whether `/token` also accepts `grant_type=client_credentials`.
- Rate limits: none are documented.
- How the next `paging.cursor` is handed back.
- Whether the OneRoster 1.1 endpoint signs in through the same `/token`.
- That a given district's build exposes every picked endpoint.
- Skyward Qmlativ, a separate product with its own API (Google's guide says Qmlativ offers OAuth 2.0 integration access).

## Free test access

There is no self-serve sandbox. Skyward's demo server publishes the Swagger documentation at https://esdemo1.skyward.com/api/swagger/ui/index, but a key and secret come only from a district (or from Skyward through its Partner Portal, per the Quick Start Guide).

## Host support needed

Uses the host's OAuth `password` grant (key and secret as username and password, form-encoded, no client header) with a token address under the API URL (`tokenUrl: "./token"`).

## Vendor documents the tools were cut from

- https://esdemo1.skyward.com/api/swagger/docs/1 (version 1)
