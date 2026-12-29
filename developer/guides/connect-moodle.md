# How to connect Moodle to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/moodle.md`](https://github.com/iblai/ontology/blob/main/docs/systems/moodle.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/moodle.png" alt="Moodle logo" width="56" height="56">

ibl.ai/ontology serves Moodle as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Moodle with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The Moodle tile picked under Systems, beside the HTTP API form it fills: name `moodle`, a base URL of the shape `https://moodle.school.edu`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/moodle.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_site_info` | `GET /webservice/rest/server.php?wsfunction=core_webservice_get_site_info&moodlewsrestformat=json` | Returns the site's name and version, the token's user and the functions the token may call (core function core_webservice_get_site_info). |
| `search_users` | `GET /webservice/rest/server.php?wsfunction=core_user_search_identity&moodlewsrestformat=json` | Finds users by name or another identity field such as email; needs moodle/user:viewalldetails (core function core_user_search_identity). |
| `get_courses` | `GET /webservice/rest/server.php?wsfunction=core_course_get_courses_by_field&moodlewsrestformat=json` | Returns courses by one field; with no field, every course (core function core_course_get_courses_by_field). |
| `search_courses` | `GET /webservice/rest/server.php?wsfunction=core_course_search_courses&moodlewsrestformat=json` | Searches courses by text or tag, a page at a time (core function core_course_search_courses). |
| `get_course_contents` | `GET /webservice/rest/server.php?wsfunction=core_course_get_contents&moodlewsrestformat=json` | Returns a course's sections and the activities in each, assignments and quizzes among them (core function core_course_get_contents). |
| `get_course_module` | `GET /webservice/rest/server.php?wsfunction=core_course_get_course_module&moodlewsrestformat=json` | Returns one activity (course module): its type, instance ID, course and section (core function core_course_get_course_module). |
| `list_user_courses` | `GET /webservice/rest/server.php?wsfunction=core_enrol_get_users_courses&moodlewsrestformat=json` | Lists the courses a user is enrolled in, with progress and dates (core function core_enrol_get_users_courses). |
| `list_enrolled_users` | `GET /webservice/rest/server.php?wsfunction=core_enrol_get_enrolled_users&moodlewsrestformat=json` | Lists the users enrolled in a course, with their roles and groups (core function core_enrol_get_enrolled_users). |
| `list_course_groups` | `GET /webservice/rest/server.php?wsfunction=core_group_get_course_groups&moodlewsrestformat=json` | Lists a course's groups (core function core_group_get_course_groups). |
| `list_grade_items` | `GET /webservice/rest/server.php?wsfunction=gradereport_user_get_grade_items&moodlewsrestformat=json` | Returns every grade item in a course with each user's grade and feedback, from the user grade report (core function gradereport_user_get_grade_items). |
| `get_course_grades` | `GET /webservice/rest/server.php?wsfunction=gradereport_overview_get_course_grades&moodlewsrestformat=json` | Returns a user's final grade in each of their courses (core function gradereport_overview_get_course_grades). |
| `get_submission_status` | `GET /webservice/rest/server.php?wsfunction=mod_assign_get_submission_status&moodlewsrestformat=json` | Returns a user's submission and grading status for one assignment (core function mod_assign_get_submission_status). |
| `get_completion_status` | `GET /webservice/rest/server.php?wsfunction=core_completion_get_activities_completion_status&moodlewsrestformat=json` | Returns which activities in a course a user has completed (core function core_completion_get_activities_completion_status). |

In a deployment each tool's name starts with the system's, e.g. `moodle_get_site_info`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `moodle_get_site_info`

`GET /webservice/rest/server.php?wsfunction=core_webservice_get_site_info&moodlewsrestformat=json` · reads

Returns the site's name and version, the token's user and the functions the token may call (core function core_webservice_get_site_info).

It takes no parameters.

### `moodle_search_users`

`GET /webservice/rest/server.php?wsfunction=core_user_search_identity&moodlewsrestformat=json` · reads

Finds users by name or another identity field such as email; needs moodle/user:viewalldetails (core function core_user_search_identity).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Text to find in a user's name or identity fields. |

### `moodle_get_courses`

`GET /webservice/rest/server.php?wsfunction=core_course_get_courses_by_field&moodlewsrestformat=json` · reads

Returns courses by one field; with no field, every course (core function core_course_get_courses_by_field).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `field` | query | no | id, ids (comma-separated), shortname, idnumber, category or sectionid; leave out for all courses. |
| `value` | query | no | The value to match, e.g. 42 or 12,15 for ids. |

### `moodle_search_courses`

`GET /webservice/rest/server.php?wsfunction=core_course_search_courses&moodlewsrestformat=json` · reads

Searches courses by text or tag, a page at a time (core function core_course_search_courses).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `criterianame` | query | no | search for text, or tagid for a tag. |
| `criteriavalue` | query | no | The text or tag ID. |
| `page` | query | no | The page, from 0. |
| `perpage` | query | no | Courses per page; 0 for all. |
| `limittoenrolled` | query | no | 1 for only courses the token's user is enrolled in. |

### `moodle_get_course_contents`

`GET /webservice/rest/server.php?wsfunction=core_course_get_contents&moodlewsrestformat=json` · reads

Returns a course's sections and the activities in each, assignments and quizzes among them (core function core_course_get_contents).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseid` | query | no | The course's ID. |

### `moodle_get_course_module`

`GET /webservice/rest/server.php?wsfunction=core_course_get_course_module&moodlewsrestformat=json` · reads

Returns one activity (course module): its type, instance ID, course and section (core function core_course_get_course_module).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `cmid` | query | no | The course module ID, as get_course_contents gives it in modules[].id. |

### `moodle_list_user_courses`

`GET /webservice/rest/server.php?wsfunction=core_enrol_get_users_courses&moodlewsrestformat=json` · reads

Lists the courses a user is enrolled in, with progress and dates (core function core_enrol_get_users_courses).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userid` | query | no | The user's ID. |
| `returnusercount` | query | no | 1 to include each course's enrolled-user count. |

### `moodle_list_enrolled_users`

`GET /webservice/rest/server.php?wsfunction=core_enrol_get_enrolled_users&moodlewsrestformat=json` · reads

Lists the users enrolled in a course, with their roles and groups (core function core_enrol_get_enrolled_users).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseid` | query | no | The course's ID. |

### `moodle_list_course_groups`

`GET /webservice/rest/server.php?wsfunction=core_group_get_course_groups&moodlewsrestformat=json` · reads

Lists a course's groups (core function core_group_get_course_groups).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseid` | query | no | The course's ID. |

### `moodle_list_grade_items`

`GET /webservice/rest/server.php?wsfunction=gradereport_user_get_grade_items&moodlewsrestformat=json` · reads

Returns every grade item in a course with each user's grade and feedback, from the user grade report (core function gradereport_user_get_grade_items).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseid` | query | no | The course's ID. |
| `userid` | query | no | Only this user; 0 or left out for every user. |
| `groupid` | query | no | Only users of this group; 0 for all. |

### `moodle_get_course_grades`

`GET /webservice/rest/server.php?wsfunction=gradereport_overview_get_course_grades&moodlewsrestformat=json` · reads

Returns a user's final grade in each of their courses (core function gradereport_overview_get_course_grades).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userid` | query | no | The user's ID; 0 for the token's own user. |

### `moodle_get_submission_status`

`GET /webservice/rest/server.php?wsfunction=mod_assign_get_submission_status&moodlewsrestformat=json` · reads

Returns a user's submission and grading status for one assignment (core function mod_assign_get_submission_status).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `assignid` | query | no | The assignment's instance ID, as get_course_contents gives it in modules[].instance (not the module ID). |
| `userid` | query | no | The user's ID; 0 for the token's own user. |

### `moodle_get_completion_status`

`GET /webservice/rest/server.php?wsfunction=core_completion_get_activities_completion_status&moodlewsrestformat=json` · reads

Returns which activities in a course a user has completed (core function core_completion_get_activities_completion_status).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseid` | query | no | The course's ID. |
| `userid` | query | no | The user's ID. |

## How does the server sign in?

The key as a query parameter on every call: `wstoken=<key>`. The server adds it from its own secrets; it is never a tool parameter, so an agent never sees it.

What to have ready: A web-service token for a dedicated web-services user, from Site administration > Server > Web services > Manage tokens, on an external service that holds these functions; the host sends it as the wstoken query parameter on every call, never to the agent.

What the form asks for once the tile is picked:

- **Upstream Auth**, set to **Query** and filled with `wstoken=`: add the key after the `=`. On save the key goes to the platform's env file on the server (mode 0600) as `MOODLE_API_KEY`; the stored definition keeps only `wstoken=${MOODLE_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `moodle_get_site_info` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/moodle/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"moodle_get_site_info","arguments":{}}}'
```

The server makes `GET /webservice/rest/server.php` on Moodle with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Moodle's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Moodle's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

The address of their Moodle site (for example `https://moodle.school.edu`) and a web-service token. A site administrator issues the token. Moodle walks through the steps on Site administration > Server > Web services > Overview ("Allow an external system to control Moodle"):

1. Site administration > General > Advanced features: turn on "Enable web services".
2. Site administration > Server > Web services > Manage protocols: enable REST, and only REST.
3. Create a dedicated web-services user, and give it a system role that allows `webservice/rest:use` plus the read capabilities the functions need (for example `moodle/user:viewalldetails` for `core_user_search_identity`, `gradereport/user:view` for the grade report, `moodle/course:view` or an enrolment in the courses to be read).
4. Site administration > Server > Web services > External services: add a service, mark it "Authorised users only", and add the 13 functions listed below.
5. Add the web-services user as an authorised user of that service.
6. Site administration > Server > Web services > Manage tokens: create a token for that user on that service.

Moodle's user guide for this is https://docs.moodle.org/en/Using_web_services (docs.moodle.org refused automated fetches with a 403, so the steps above were taken from Moodle's own source: the setup strings in `public/lang/en/webservice.php` and the menu in `public/admin/settings/server.php`, see below).

Functions to add to the service: `core_webservice_get_site_info`, `core_user_search_identity`, `core_course_get_courses_by_field`, `core_course_search_courses`, `core_course_get_contents`, `core_course_get_course_module`, `core_enrol_get_users_courses`, `core_enrol_get_enrolled_users`, `core_group_get_course_groups`, `gradereport_user_get_grade_items`, `gradereport_overview_get_course_grades`, `mod_assign_get_submission_status`, `core_completion_get_activities_completion_status`.

## How sign-in works

There is no sign-in exchange. Every call goes to one address and carries the token and the function's name as parameters:

```
GET https://moodle.school.edu/webservice/rest/server.php?wstoken=<token>&wsfunction=core_course_get_contents&moodlewsrestformat=json&courseid=42
```

The REST server reads `wstoken`, `wsfunction` and `moodlewsrestformat` from the merged GET and POST parameters (`array_merge($_GET, $_POST)` in `webservice_rest_server::parse_request`). It reads no header, so a token cannot be sent as `Authorization: Bearer`.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Moodle** tile.
2. Enter the address, of the shape `https://moodle.school.edu` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "moodle",
    "baseUrl": "https://moodle.school.edu",
    "key": "${MOODLE_KEY}"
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

## Connect Moodle to Claude, ChatGPT, Gemini, Copilot and Grok

Once Moodle's tools are in a deployed server (here named `moodle`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/moodle/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `moodle_get_site_info` and so on, only those in the toolsets the key reaches.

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

### How to connect Moodle to Claude

#### Claude Code

```bash
claude mcp add --transport http moodle https://ontology.school.edu/<platform>/moodle/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"moodle": {"type": "http", "url": "https://ontology.school.edu/<platform>/moodle/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Moodle` and the URL `https://ontology.school.edu/<platform>/moodle/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "moodle": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/moodle/mcp",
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
      "content": "Which tools do you have from Moodle?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/moodle/mcp",
      "name": "moodle",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "moodle"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Moodle to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Moodle today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Moodle?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "moodle",
      "server_url": "https://ontology.school.edu/<platform>/moodle/mcp",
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
[mcp_servers.moodle]
url = "https://ontology.school.edu/<platform>/moodle/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Moodle to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "moodle": {
      "httpUrl": "https://ontology.school.edu/<platform>/moodle/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" moodle https://ontology.school.edu/<platform>/moodle/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Moodle?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "moodle",
      "url": "https://ontology.school.edu/<platform>/moodle/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Moodle that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Moodle to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "moodle": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/moodle/mcp",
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
copilot mcp add --transport http moodle https://ontology.school.edu/<platform>/moodle/mcp \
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
    "moodle": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/moodle/mcp",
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
    "moodle": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/moodle/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Moodle`, a description and the URL `https://ontology.school.edu/<platform>/moodle/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Moodle to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Moodle?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/moodle/mcp",
      "server_label": "moodle",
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
    server_url="https://ontology.school.edu/<platform>/moodle/mcp",
    server_label="moodle",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http moodle https://ontology.school.edu/<platform>/moodle/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.moodle]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Moodle that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Moodle to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "moodle": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/moodle/mcp",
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
    "moodle": {
      "url": "https://ontology.school.edu/<platform>/moodle/mcp",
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

- Errors come back as HTTP 200 with a JSON body `{"exception": …, "errorcode": …, "message": …}`, not as an HTTP error status.
- Without `moodlewsrestformat=json` the answer is XML.
- A token only reaches the functions added to its external service; `core_webservice_get_site_info` lists them in `functions`.
- Paging is per function: `core_course_search_courses` has `page` and `perpage`; most others return everything at once.
- `mod_assign_get_submission_status` takes the assignment's instance ID (`modules[].instance` in `core_course_get_contents`), not its course-module ID.
- No rate limit is built into Moodle's web services; a host's web server may add one.
- Since Moodle 5.1 the code lives under `public/` in the repository; paths below point there.

## What was verified and how

- Token, function and format are read only from GET/POST parameters, never a header: `public/webservice/rest/locallib.php`, https://github.com/moodle/moodle/blob/main/public/webservice/rest/locallib.php (lines around `parse_request`).
- Each function's class and method: `public/lib/db/services.php`, https://github.com/moodle/moodle/blob/main/public/lib/db/services.php, plus `public/grade/report/user/db/services.php`, `public/grade/report/overview/db/services.php`, `public/mod/assign/db/services.php`.
- Each parameter's name, type and default, read from the `*_parameters()` method in: `public/course/externallib.php` (get_courses_by_field: field, value; search_courses: criterianame, criteriavalue, page, perpage, limittoenrolled; get_course_contents: courseid; get_course_module: cmid), `public/enrol/externallib.php` (get_users_courses: userid, returnusercount; get_enrolled_users: courseid), `public/group/externallib.php` (get_course_groups: courseid), `public/completion/classes/external.php` (courseid, userid), `public/grade/report/user/classes/external/user.php` (get_grade_items: courseid, userid, groupid), `public/grade/report/overview/classes/external.php` (userid), `public/mod/assign/externallib.php` (get_submission_status: assignid, userid), `public/user/classes/external/search_identity.php` (query).
- Admin menu labels: `public/admin/settings/server.php` and `public/lang/en/webservice.php`, `public/lang/en/admin.php`.
- A live, authenticated read on 2026-12-26 against a local Moodle 4.5.17 (Build 20261207) in Docker, with a read-only web-service token, through the host's own save, runtime config and gateway (`lib/library/moodle.e2e.test.ts`, opt-in with `MOODLE_WS_TOKEN`): all 13 tools answered JSON with no `errorcode`, once `core_completion_get_activities_completion_status` was added to the site's external service, and no tool listed `wstoken`, `wsfunction` or `moodlewsrestformat` as a parameter. The token was found in the env file and in no other file the host wrote.
- One live, unauthenticated request was made to the public demo: `GET https://sandbox.moodledemo.net/webservice/rest/server.php?wsfunction=core_webservice_get_site_info&moodlewsrestformat=json` answered `{"errorcode":"invalidtoken","message":"Invalid token - token not found"}`, which confirms the endpoint and the JSON error shape.

## Not verified

- `core_completion_get_activities_completion_status` was not called on a site whose service holds it; the other twelve answers were seen only on a small test site (course 2, one student, one assignment), so their shapes with real data at scale were not.
- The source read is Moodle's `main` branch (5.3 era). The functions exist from Moodle 3.2 or earlier, except `core_user_search_identity`, which is newer (around 3.11/4.0); an older site may lack it.
- The exact capabilities each function needs beyond those named in `services.php`.

## Free test access

- The public sandbox https://sandbox.moodledemo.net/ (Moodle 5.3 at the time of writing) is a shared demo site whose demo sign-ins are printed on its own login page; they were not used here. How often it is reset was not confirmed.
- Self-host: Moodle's own Docker setup, https://github.com/moodlehq/moodle-docker, runs a full site locally where web services can be enabled and a token issued.

## Host support needed

Uses the host's query-parameter key (`auth: { "query": "wstoken" }`, kept in the server's env file) and per-endpoint fixed query values (`fixed`: `wsfunction` and `moodlewsrestformat=json`); bracketed list names such as `courseids[0]` are still not taken.
