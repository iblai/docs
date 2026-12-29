# How to connect Ellucian Colleague to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/ellucian-colleague.md`](https://github.com/iblai/ontology/blob/main/docs/systems/ellucian-colleague.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/ellucian-colleague.png" alt="Ellucian Colleague logo" width="56" height="56">

ibl.ai/ontology serves Ellucian Colleague as 18 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Ellucian Colleague with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Ellucian Colleague tile picked under Systems, beside the HTTP API form it fills: name `ellucian-colleague`, base URL `https://integrate.elluciancloud.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/ellucian-colleague.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_persons` | `GET /api/persons` | Lists people; criteria finds one by a credential or a name. |
| `get_person` | `GET /api/persons/{id}` | Returns one person: names, credentials, emails, phones and addresses. |
| `list_students` | `GET /api/students` | Lists students with their type, residency and level. |
| `get_student` | `GET /api/students/{id}` | Returns one student record. |
| `list_academic_periods` | `GET /api/academic-periods` | Lists terms and other academic periods with their dates. |
| `list_subjects` | `GET /api/subjects` | Lists subjects, such as MATH or ENGL. |
| `list_courses` | `GET /api/courses` | Lists catalog courses; criteria narrows by subject or number. |
| `get_course` | `GET /api/courses/{id}` | Returns one catalog course. |
| `list_sections` | `GET /api/sections` | Lists course sections; criteria narrows by academic period or course. |
| `get_section` | `GET /api/sections/{id}` | Returns one section: its course, period, dates, credits and status. |
| `list_section_registrations` | `GET /api/section-registrations` | Lists registrations; criteria narrows to one student or one section. |
| `list_academic_programs` | `GET /api/academic-programs` | Lists the programs of study the institution offers. |
| `list_student_programs` | `GET /api/student-academic-programs` | Lists students' programs of study; criteria narrows to one student. |
| `list_student_gpas` | `GET /api/student-grade-point-averages` | Lists grade point averages; criteria narrows to one student. |
| `list_transcript_grades` | `GET /api/student-transcript-grades` | Lists final grades on transcripts; criteria narrows to one student. |
| `list_instructors` | `GET /api/instructors` | Lists instructors; criteria narrows to one person. |
| `list_admission_applications` | `GET /api/admission-applications` | Lists admission applications; criteria narrows to one applicant. |
| `list_sites` | `GET /api/sites` | Lists campuses and other sites. |

In a deployment each tool's name starts with the system's, e.g. `ellucian_colleague_list_persons`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `ellucian_colleague_list_persons`

`GET /api/persons` · reads

Lists people; criteria finds one by a credential or a name.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"credentials":[{"type":"colleaguePersonId","value":"0012345"}]} or {"names":[{"lastName":"Rivera"}]}. |

### `ellucian_colleague_get_person`

`GET /api/persons/{id}` · reads

Returns one person: names, credentials, emails, phones and addresses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record's GUID, as a list returns it in id. |

### `ellucian_colleague_list_students`

`GET /api/students` · reads

Lists students with their type, residency and level.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"person":{"id":"<person GUID>"}}. |

### `ellucian_colleague_get_student`

`GET /api/students/{id}` · reads

Returns one student record.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record's GUID, as a list returns it in id. |

### `ellucian_colleague_list_academic_periods`

`GET /api/academic-periods` · reads

Lists terms and other academic periods with their dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"code":"2027FA"}. |

### `ellucian_colleague_list_subjects`

`GET /api/subjects` · reads

Lists subjects, such as MATH or ENGL.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter on the resource's fields; leave out to list all. |

### `ellucian_colleague_list_courses`

`GET /api/courses` · reads

Lists catalog courses; criteria narrows by subject or number.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"subject":{"id":"<subject GUID>"},"number":"101"}. |

### `ellucian_colleague_get_course`

`GET /api/courses/{id}` · reads

Returns one catalog course.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record's GUID, as a list returns it in id. |

### `ellucian_colleague_list_sections`

`GET /api/sections` · reads

Lists course sections; criteria narrows by academic period or course.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"academicPeriod":{"id":"<period GUID>"}} or {"course":{"id":"<course GUID>"}}. |

### `ellucian_colleague_get_section`

`GET /api/sections/{id}` · reads

Returns one section: its course, period, dates, credits and status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The record's GUID, as a list returns it in id. |

### `ellucian_colleague_list_section_registrations`

`GET /api/section-registrations` · reads

Lists registrations; criteria narrows to one student or one section.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"registrant":{"id":"<person GUID>"}} or {"section":{"id":"<section GUID>"}}. |

### `ellucian_colleague_list_academic_programs`

`GET /api/academic-programs` · reads

Lists the programs of study the institution offers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter on the resource's fields; leave out to list all. |

### `ellucian_colleague_list_student_programs`

`GET /api/student-academic-programs` · reads

Lists students' programs of study; criteria narrows to one student.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"student":{"id":"<person GUID>"}}. |

### `ellucian_colleague_list_student_gpas`

`GET /api/student-grade-point-averages` · reads

Lists grade point averages; criteria narrows to one student.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"student":{"id":"<person GUID>"}}. |

### `ellucian_colleague_list_transcript_grades`

`GET /api/student-transcript-grades` · reads

Lists final grades on transcripts; criteria narrows to one student.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"student":{"id":"<person GUID>"}}. |

### `ellucian_colleague_list_instructors`

`GET /api/instructors` · reads

Lists instructors; criteria narrows to one person.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"instructor":{"id":"<person GUID>"}}. |

### `ellucian_colleague_list_admission_applications`

`GET /api/admission-applications` · reads

Lists admission applications; criteria narrows to one applicant.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter, e.g. {"applicant":{"id":"<person GUID>"}}. |

### `ellucian_colleague_list_sites`

`GET /api/sites` · reads

Lists campuses and other sites.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `offset` | query | no | The number of records to skip; with limit, pages through the list. |
| `limit` | query | no | How many records to return; the x-max-page-size response header gives the most allowed. |
| `criteria` | query | no | A JSON filter on the resource's fields; leave out to list all. |

## How does the server sign in?

an API key traded for a short-lived token; token address `/auth`; the key as a bearer to the token address. The server signs in itself and renews the token; an agent never sees it.

What to have ready: The API key of an Ethos Integration application that may read these resources from Colleague; Ethos trades it for a five-minute token. Outside the US, end the address in .ca, .ie or .com.au.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **API key traded for a token**.
- **Token URL**, filled with `/auth`.
- **API Key**: the key the vendor issued; it goes to the platform's env file on the server (mode 0600) as `ELLUCIAN_COLLEAGUE_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `ellucian_colleague_list_persons` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/ellucian-colleague/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"ellucian_colleague_list_persons","arguments":{}}}'
```

The server makes `GET /api/persons` on Ellucian Colleague with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Ellucian Colleague's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Ellucian Colleague's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An API key** from an Ethos Integration application. That application must be allowed to read these resources from Colleague:
  - persons, students, academic-periods, subjects, courses, sections, section-registrations;
  - academic-programs, student-academic-programs, student-grade-point-averages, student-transcript-grades;
  - instructors, admission-applications, sites.
  - Ellucian's SDK says only that you need "an API key from an Ethos Integration application" and points to Ellucian's documentation for creating one. Source: https://www.github.com/ellucian-developer/integration-sdk-java
- **Where the key is made.** Ellucian's admin-UI steps are in its login-only documentation (Ellucian Customer Center / Ethos Integration). The app is created there, granted access to the resources, and its key copied. I could not read a public vendor page with the exact menu path: see "Not verified".
- **The region.** US tenants use `https://integrate.elluciancloud.com`; Canada `.ca`, Europe `.ie`, Australia `.com.au`. Source: https://raw.githubusercontent.com/ellucian-developer/integration-sdk-java/main/src/main/java/com/ellucian/ethos/integration/EthosIntegrationUrls.java

## How sign-in works

- **Trading the key for a token:**
  - POST `/auth` with `Authorization: Bearer <API key>` and an empty body.
  - The answer is the token as raw text, a JWT.
  - The host does this with its `api_key` grant and sends the token as a bearer on each call.
- **Token lifetime:**
  - "The JWT Access token expires after 5 minutes." Source: https://github.com/ellucianEthos/postman-ethos-integration
  - Ellucian's SDK source shows `/auth` also accepts `expirationMinutes` from 1 to 120. Source: https://raw.githubusercontent.com/ellucian-developer/integration-sdk-java/main/src/main/java/com/ellucian/ethos/integration/client/EthosClient.java
  - The host calls `/auth` without it and renews around the 5-minute default.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Ellucian Colleague** tile.
2. Enter the address (`https://integrate.elluciancloud.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "ellucian-colleague",
    "clientSecret": "${ELLUCIAN_COLLEAGUE_SECRET}"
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

## Connect Ellucian Colleague to Claude, ChatGPT, Gemini, Copilot and Grok

Once Ellucian Colleague's tools are in a deployed server (here named `ellucian-colleague`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/ellucian-colleague/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `ellucian_colleague_list_persons` and so on, only those in the toolsets the key reaches.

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

### How to connect Ellucian Colleague to Claude

#### Claude Code

```bash
claude mcp add --transport http ellucian-colleague https://ontology.school.edu/<platform>/ellucian-colleague/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"ellucian-colleague": {"type": "http", "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Ellucian Colleague` and the URL `https://ontology.school.edu/<platform>/ellucian-colleague/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "ellucian-colleague": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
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
      "content": "Which tools do you have from Ellucian Colleague?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
      "name": "ellucian-colleague",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "ellucian-colleague"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Ellucian Colleague to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Ellucian Colleague today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Ellucian Colleague?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "ellucian_colleague",
      "server_url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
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
[mcp_servers.ellucian_colleague]
url = "https://ontology.school.edu/<platform>/ellucian-colleague/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Ellucian Colleague to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ellucian-colleague": {
      "httpUrl": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" ellucian-colleague https://ontology.school.edu/<platform>/ellucian-colleague/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Ellucian Colleague?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "ellucian_colleague",
      "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Ellucian Colleague that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Ellucian Colleague to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "ellucian-colleague": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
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
copilot mcp add --transport http ellucian-colleague https://ontology.school.edu/<platform>/ellucian-colleague/mcp \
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
    "ellucian-colleague": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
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
    "ellucian-colleague": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Ellucian Colleague`, a description and the URL `https://ontology.school.edu/<platform>/ellucian-colleague/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Ellucian Colleague to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Ellucian Colleague?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
      "server_label": "ellucian_colleague",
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
    server_url="https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
    server_label="ellucian_colleague",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http ellucian-colleague https://ontology.school.edu/<platform>/ellucian-colleague/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.ellucian_colleague]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Ellucian Colleague that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Ellucian Colleague to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "ellucian-colleague": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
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
    "ellucian-colleague": {
      "url": "https://ontology.school.edu/<platform>/ellucian-colleague/mcp",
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

- **Resource paths:** `/api/<resource>`.
- **Versions** are chosen by the `Accept` header, e.g. `application/vnd.hedtech.integration.v16.1.0+json`. Ellucian's SDK sends plain `application/json` when no version is asked for. Sources:
  - https://www.github.com/ellucian-developer/integration-sdk-java
  - https://raw.githubusercontent.com/ellucian-developer/integration-sdk-java/main/src/main/java/com/ellucian/ethos/integration/client/proxy/EthosProxyClient.java
- **Paging and headers:**
  - Pages are set by `offset` and `limit`.
  - Responses carry `x-total-count`, `x-max-page-size`, `x-media-type` and `x-content-restricted`.
  - The SDK assumes 500 when `x-max-page-size` is missing.
  - Source: the EthosProxyClient source above.
- **Filters:** use `criteria`, a JSON object whose shape depends on the resource, e.g. `{"names":[{"lastName":"Rivera"}]}`.
- **Large reads time out.** Fetching every page in one call can time out (SDK README above).
- **IDs are GUIDs.** Colleague's own IDs, such as `colleaguePersonId`, are found through `credentials` criteria on `persons`.

## What was verified and how

- **Sources matched:** sign-in, the `/api/` prefix, all 14 resource names and every suggested criteria field. Sign-in means POST https://integrate.elluciancloud.com/auth with a Bearer API key, an empty body and a raw-text token. They were matched against:
  - Ellucian's public GitHub: ellucian-developer/integration-postman, integration-sdk-java-objects and integration-sdk-java-examples.
  - Unauthenticated probes of the live server.
- **No successful read** was made.

## Not verified

- **No real data.** No call returned data, so response shapes, and which resource versions this Colleague tenant serves, are unchecked.
- **Unversioned requests.** Which version the server returns when `Accept` names none.
- **Rate limits.** Not found on a public page.
- **The admin-UI path** to create the application and key, because Ellucian's docs require a login.

## Free test access

- **No public sandbox.** Test access is a customer's own test tenant or Ellucian's partner programme. In the Partner Network "Build" track, environment provisioning is one step of a signed, fee-bearing agreement. Source: https://www.ellucian.com/assets/en/ellucian-partner-network-faq.pdf
