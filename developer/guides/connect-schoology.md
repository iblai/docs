# How to connect Schoology to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/schoology.md`](https://github.com/iblai/ontology/blob/main/docs/systems/schoology.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/schoology.png" alt="Schoology logo" width="56" height="56">

ibl.ai/ontology serves Schoology as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Schoology with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Schoology tile picked under Systems, beside the HTTP API form it fills: name `schoology`, base URL `https://api.schoology.com/v1`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/schoology.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_me` | `GET /users/me` | Returns the user the API key belongs to. |
| `list_users` | `GET /users` | Lists the school's users, a page at a time; school_uids finds people by their student or staff number. |
| `get_user` | `GET /users/{id}` | Returns one user: names, email, role, grad year, and parents where permitted. |
| `list_user_grades` | `GET /users/{user_id}/grades` | Lists a user's grades in their active enrollments, by section and grading period. |
| `list_courses` | `GET /courses` | Lists the school's courses, a page at a time. |
| `get_course` | `GET /courses/{id}` | Returns one course: title, code, department and grade range. |
| `list_course_sections` | `GET /courses/{course_id}/sections` | Lists a course's sections, a page at a time. |
| `get_section` | `GET /sections/{section_id}` | Returns one course section: title, codes, grading periods and whether it is active. |
| `list_section_enrollments` | `GET /sections/{section_id}/enrollments` | Lists a section's enrollments: its students and admins (teachers), a page at a time. |
| `list_section_assignments` | `GET /sections/{section_id}/assignments` | Lists a section's assignments, ordered by type and due date. |
| `get_section_assignment` | `GET /sections/{section_id}/assignments/{id}` | Returns one assignment: title, description, due date and maximum points. |
| `list_section_grade_items` | `GET /sections/{section_id}/grade_items` | Lists everything in a section that can be graded, assignments and discussions alike. |
| `list_section_grades` | `GET /sections/{section_id}/grades` | Lists a section's grades, a page at a time; narrows to one assignment or one enrollment. |
| `list_section_attendance` | `GET /sections/{section_id}/attendance` | Lists a section's attendance records other than present; a day with records means everyone else was present. |
| `list_grading_periods` | `GET /gradingperiods` | Lists the school's grading periods. |

In a deployment each tool's name starts with the system's, e.g. `schoology_get_me`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `schoology_get_me`

`GET /users/me` · reads

Returns the user the API key belongs to.

It takes no parameters.

### `schoology_list_users`

`GET /users` · reads

Lists the school's users, a page at a time; school_uids finds people by their student or staff number.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `building_id` | query | no | Only users of this building. |
| `role_ids` | query | no | A comma-separated list of role IDs; only users holding one. |
| `school_uids` | query | no | A comma-separated list of up to 50 unique IDs (student or SIS IDs). |
| `start` | query | no | The number of results to skip; with limit, pages through the list (start=0&limit=20, start=20&limit=20). |
| `limit` | query | no | How many results to return; Schoology documents up to 50 for courses. |

### `schoology_get_user`

`GET /users/{id}` · reads

Returns one user: names, email, role, grad year, and parents where permitted.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The user's Schoology ID (uid). |

### `schoology_list_user_grades`

`GET /users/{user_id}/grades` · reads

Lists a user's grades in their active enrollments, by section and grading period.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `user_id` | path | yes | The user's Schoology ID (uid). |
| `section_id` | query | no | Only grades in this course section; one page of Schoology's docs says it is required (a 403 without it), another says it is optional. |
| `grading_period_ids` | query | no | A comma-separated list of grading period IDs; 'final' for final grades, 'other' for the Other period. |
| `timestamp` | query | no | Only grades changed since this Unix time. |
| `include_all_enrollments` | query | no | 1 to include inactive enrollments. |

### `schoology_list_courses`

`GET /courses` · reads

Lists the school's courses, a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `building_id` | query | no | Only courses of this building. |
| `start` | query | no | The number of results to skip; with limit, pages through the list (start=0&limit=20, start=20&limit=20). |
| `limit` | query | no | How many results to return; Schoology documents up to 50 for courses. |
| `start_id` | query | no | The last course ID received, instead of start, for the next page. |

### `schoology_get_course`

`GET /courses/{id}` · reads

Returns one course: title, code, department and grade range.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The course's Schoology ID. |

### `schoology_list_course_sections`

`GET /courses/{course_id}/sections` · reads

Lists a course's sections, a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | The course's Schoology ID. |
| `include_past` | query | no | 1 to include sections from past grading periods. |
| `start` | query | no | The number of results to skip; with limit, pages through the list (start=0&limit=20, start=20&limit=20). |
| `limit` | query | no | How many results to return; Schoology documents up to 50 for courses. |

### `schoology_get_section`

`GET /sections/{section_id}` · reads

Returns one course section: title, codes, grading periods and whether it is active.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `section_id` | path | yes | The course section's Schoology ID. |

### `schoology_list_section_enrollments`

`GET /sections/{section_id}/enrollments` · reads

Lists a section's enrollments: its students and admins (teachers), a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `section_id` | path | yes | The course section's Schoology ID. |
| `uid` | query | no | Only this user's enrollment. |
| `enrollment_status` | query | no | Only this status: 1 active, 2 expired, 3 invite pending, 4 request pending, 5 archived. |
| `type` | query | no | admin or member. |
| `start` | query | no | The number of results to skip; with limit, pages through the list (start=0&limit=20, start=20&limit=20). |
| `limit` | query | no | How many results to return; Schoology documents up to 50 for courses. |

### `schoology_list_section_assignments`

`GET /sections/{section_id}/assignments` · reads

Lists a section's assignments, ordered by type and due date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `section_id` | path | yes | The course section's Schoology ID. |
| `with_attachments` | query | no | 1 to include the attachments. |
| `start` | query | no | The number of results to skip; with limit, pages through the list (start=0&limit=20, start=20&limit=20). |
| `limit` | query | no | How many results to return; Schoology documents up to 50 for courses. |

### `schoology_get_section_assignment`

`GET /sections/{section_id}/assignments/{id}` · reads

Returns one assignment: title, description, due date and maximum points.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `section_id` | path | yes | The course section's Schoology ID. |
| `id` | path | yes | The assignment's Schoology ID. |

### `schoology_list_section_grade_items`

`GET /sections/{section_id}/grade_items` · reads

Lists everything in a section that can be graded, assignments and discussions alike.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `section_id` | path | yes | The course section's Schoology ID. |
| `with_attachments` | query | no | 1 to include the attachments. |

### `schoology_list_section_grades`

`GET /sections/{section_id}/grades` · reads

Lists a section's grades, a page at a time; narrows to one assignment or one enrollment.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `section_id` | path | yes | The course section's Schoology ID. |
| `assignment_id` | query | no | Only grades for this assignment. |
| `enrollment_id` | query | no | Only grades for this enrollment. |
| `timestamp` | query | no | Only grades changed since this Unix time. |
| `start` | query | no | The number of results to skip; with limit, pages through the list (start=0&limit=20, start=20&limit=20). |
| `limit` | query | no | How many results to return; Schoology documents up to 50 for courses. |

### `schoology_list_section_attendance`

`GET /sections/{section_id}/attendance` · reads

Lists a section's attendance records other than present; a day with records means everyone else was present.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `section_id` | path | yes | The course section's Schoology ID. |
| `start` | query | no | The first date, YYYY-MM-DD; here start is a date, not a paging offset. |
| `end` | query | no | The last date, YYYY-MM-DD. |
| `enrollment_id` | query | no | Only this enrollment. |

### `schoology_list_grading_periods`

`GET /gradingperiods` · reads

Lists the school's grading periods.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `title` | query | no | An exact title to find. |
| `startswith` | query | no | 1 to match the titles that begin with title. |

## How does the server sign in?

Two-legged OAuth 1.0a with the PLAINTEXT signature: the server signs every call itself from the consumer key and secret, with a fresh nonce and timestamp, and asks for no token; an agent never sees the key or the secret.

What to have ready: A consumer key and secret from an administrator's Integration page (the role needs the Access Schoology API permission); the host signs every request with two-legged OAuth 1.0a (PLAINTEXT), a fresh nonce and timestamp each time.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **OAuth 1.0a, signed per call**.
- **Consumer Key**: kept in the definition; it is not a secret.
- **Consumer Secret**: it goes to the platform's env file on the server (mode 0600) as `SCHOOLOGY_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `schoology_get_me` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/schoology/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"schoology_get_me","arguments":{}}}'
```

The server makes `GET /users/me` on Schoology with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Schoology's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Schoology's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

A consumer key and consumer secret for two-legged OAuth. Schoology's authentication page says: "Consumer keys for two-legged OAuth can be obtained by clicking on the Integration menu item on the left after logging in as an administrator", and only users whose role has the "Access Schoology API" permission can get one (https://developers.schoology.com/api-documentation/authentication/). The Design & Architecture page also points to https://www.schoology.com/api for generating credentials while signed in (https://developers.schoology.com/api-documentation/design-architecture/).

Use a key issued to a school administrator (or a dedicated API user with an administrator role), not a teacher's personal key: since 25 June 2025 a personal API key can no longer read other users' data and gets a 401, and an app that reads another school's data must be approved by Schoology (https://developers.schoology.com/api-documentation/important-api-authentication-update/). What the key can read follows that user's role permissions, for example "View user parents" for the `parents` field.

## How sign-in works

There is no token exchange. Every request carries an OAuth 1.0a `Authorization` header with a fresh nonce and timestamp. With the PLAINTEXT method Schoology recommends for two-legged calls over HTTPS, the signature is the consumer secret followed by `%26`, and `oauth_token` is an empty string:

```
GET https://api.schoology.com/v1/users/me
Accept: application/json
Authorization: OAuth realm="Schoology API",
  oauth_consumer_key="<key>",
  oauth_token="",
  oauth_nonce="<random, unique for this timestamp>",
  oauth_timestamp="<unix seconds now>",
  oauth_signature_method="PLAINTEXT",
  oauth_version="1.0",
  oauth_signature="<secret>%26"
```

The page states that "this header cannot be used more than once" and that timestamps must stay in sequence, so a fixed header saved once cannot work. HMAC-SHA1 is also accepted.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Schoology** tile.
2. Enter the address (`https://api.schoology.com/v1` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "schoology",
    "clientId": "…",
    "clientSecret": "${SCHOOLOGY_SECRET}"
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

## Connect Schoology to Claude, ChatGPT, Gemini, Copilot and Grok

Once Schoology's tools are in a deployed server (here named `schoology`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/schoology/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `schoology_get_me` and so on, only those in the toolsets the key reaches.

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

### How to connect Schoology to Claude

#### Claude Code

```bash
claude mcp add --transport http schoology https://ontology.school.edu/<platform>/schoology/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"schoology": {"type": "http", "url": "https://ontology.school.edu/<platform>/schoology/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Schoology` and the URL `https://ontology.school.edu/<platform>/schoology/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "schoology": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/schoology/mcp",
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
      "content": "Which tools do you have from Schoology?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/schoology/mcp",
      "name": "schoology",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "schoology"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Schoology to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Schoology today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Schoology?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "schoology",
      "server_url": "https://ontology.school.edu/<platform>/schoology/mcp",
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
[mcp_servers.schoology]
url = "https://ontology.school.edu/<platform>/schoology/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Schoology to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "schoology": {
      "httpUrl": "https://ontology.school.edu/<platform>/schoology/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" schoology https://ontology.school.edu/<platform>/schoology/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Schoology?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "schoology",
      "url": "https://ontology.school.edu/<platform>/schoology/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Schoology that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Schoology to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "schoology": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/schoology/mcp",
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
copilot mcp add --transport http schoology https://ontology.school.edu/<platform>/schoology/mcp \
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
    "schoology": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/schoology/mcp",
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
    "schoology": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/schoology/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Schoology`, a description and the URL `https://ontology.school.edu/<platform>/schoology/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Schoology to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Schoology?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/schoology/mcp",
      "server_label": "schoology",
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
    server_url="https://ontology.school.edu/<platform>/schoology/mcp",
    server_label="schoology",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http schoology https://ontology.school.edu/<platform>/schoology/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.schoology]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Schoology that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Schoology to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "schoology": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/schoology/mcp",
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
    "schoology": {
      "url": "https://ontology.school.edu/<platform>/schoology/mcp",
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

- Paging: lists are paged with `start` and `limit` (the Assignments page calls them "the standard 'start' and 'limit' key pairs"; responses carry `links.self` and `links.next` with them). The Courses page documents `limit` up to 50 and `start_id` as a faster alternative to large `start` values.
- Assignments apply `start`/`limit` separately to non-final and final assignments, so `limit=2` returns up to 4.
- Attendance uses `start` and `end` as dates (YYYY-MM-DD), not paging, and omits PRESENT records: a day with any record means everyone else was present.
- `GET /users/{user_id}/grades`: the Grades page says `section_id` is required and a request without it returns 403; the User Grades page lists it as optional. Pass it when you can.
- The format of the answer follows the `Accept` header (Design & Architecture page). Whether the host's gateway sends `Accept: application/json` was not checked; if it sends none, Schoology may answer in XML. The OAuth 1 change above could set it in the same place.
- Schoology's documentation names no request rate limit.
- OAuth 1 access tokens for three-legged apps now expire after 90 days; two-legged consumer keys are not described as expiring.

## What was verified and how

All paths and parameters were read from Schoology's own REST API v1 reference pages, fetched on 2026-12-26:

- `GET /users`, `/users/{id}`, `/users/me` (building_id, role_ids, school_uids): https://developers.schoology.com/api-documentation/rest-api-v1/user/
- `GET /courses`, `/courses/{id}` (building_id, limit, start, start_id): https://developers.schoology.com/api-documentation/rest-api-v1/course/
- `GET /courses/{course_id}/sections` (include_past), `/sections/{id}`: https://developers.schoology.com/api-documentation/rest-api-v1/course-section/
- `GET /sections/{id}/enrollments` (uid, enrollment_status, type): https://developers.schoology.com/api-documentation/rest-api-v1/enrollment/ (realm `sections/{id}`)
- `GET /sections/{section_id}/assignments`, `/assignments/{id}`, `/grade_items` (with_attachments, limit): https://developers.schoology.com/api-documentation/rest-api-v1/assignment/
- `GET /sections/{section_id}/grades` (assignment_id, enrollment_id, timestamp): https://developers.schoology.com/api-documentation/rest-api-v1/grade/
- `GET /users/{user_id}/grades` (section_id, grading_period_ids, timestamp, include_all_enrollments): https://developers.schoology.com/api-documentation/rest-api-v1/user-grades/
- `GET /sections/{section_id}/attendance` (start, end, enrollment_id): https://developers.schoology.com/api-documentation/rest-api-v1/attendance/
- `GET /gradingperiods` (title, startswith): https://developers.schoology.com/api-documentation/rest-api-v1/grading-period/
- Base URL `https://api.schoology.com/v1`: every path on those pages is written in full with that host.
- An unauthenticated `GET https://api.schoology.com/v1/users/me` answered 401, which confirms the host and that a signature is required. No signed, live read was made.

## Not verified

- No call was signed, so the response shapes were taken from the documented examples only. The header the host makes is checked by unit tests only; it carries no `realm` (optional in RFC 5849, shown in Schoology's example) and the host sends no `Accept` header, and whether Schoology takes the header without `realm` was not tried.
- `start` and `limit` on `/users`, `/sections/{id}/enrollments`, `/courses/{id}/sections` and `/sections/{id}/grades` are inferred from those pages saying "paged" and from the `start=0&limit=20` links in their example responses, not from a parameter list on each page.
- The maximum `limit` outside courses (50) was not found.
- The "user sections" page (https://developers.schoology.com/api-documentation/rest-api-v1/user-info-sections/) has no path written on it, so a "sections a user is in" tool was left out.

## Free test access

Schoology's "Testing Your App" page says a developer gets "your own Schoology installation where you can create roles, users, courses, or groups like a regular Schoology administrator" (https://developers.schoology.com/app-platform/testing-your-app/); the page does not say how to request it. A free individual account can be registered at https://app.schoology.com/register.php, but since June 2025 a personal API key from such an account can read only its own data.

## Host support needed

Uses the host's two-legged OAuth 1.0a grant (`oauth1`, PLAINTEXT): the gateway makes the `Authorization` header on every call, with a fresh nonce and timestamp, from the consumer key and the secret in the server's env file.
