# How to connect ClassLink Roster Server to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/classlink.md`](https://github.com/iblai/ontology/blob/main/docs/systems/classlink.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/classlink.png" alt="ClassLink Roster Server logo" width="56" height="56">

ibl.ai/ontology serves ClassLink Roster Server as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read ClassLink Roster Server with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The ClassLink Roster Server tile picked under Systems, beside the HTTP API form it fills: name `classlink`, a base URL of the shape `https://oneroster-proxy.classlink.io/YOUR_APP_ID/ims/oneroster/v1p1`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/classlink.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_schools` | `GET /schools` | Lists the district's schools. |
| `get_school` | `GET /schools/{id}` | Returns one school. |
| `list_school_classes` | `GET /schools/{id}/classes` | Lists the classes taught at a school. |
| `list_users` | `GET /users` | Lists users of every role; filter narrows them, e.g. role='teacher' or email='a@school.org'. |
| `get_user` | `GET /users/{id}` | Returns one user: name, role, email, identifiers and the orgs they belong to. |
| `list_user_classes` | `GET /users/{id}/classes` | Lists the classes a user attends or teaches. |
| `list_students` | `GET /students` | Lists students. |
| `list_student_classes` | `GET /students/{id}/classes` | Lists the classes a student is taking. |
| `list_classes` | `GET /classes` | Lists classes (sections). |
| `get_class` | `GET /classes/{id}` | Returns one class: title, course, school, terms and periods. |
| `list_class_students` | `GET /classes/{id}/students` | Lists the students in a class. |
| `list_class_teachers` | `GET /classes/{id}/teachers` | Lists the teachers of a class. |
| `list_enrollments` | `GET /enrollments` | Lists enrollments: who is in which class, in which role; filter narrows them, e.g. role='student'. |
| `list_academic_sessions` | `GET /academicSessions` | Lists terms, semesters, grading periods and school years with their dates. |
| `list_courses` | `GET /courses` | Lists courses. |

In a deployment each tool's name starts with the system's, e.g. `classlink_list_schools`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `classlink_list_schools`

`GET /schools` · reads

Lists the district's schools.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_get_school`

`GET /schools/{id}` · reads

Returns one school.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The school's sourcedId. |

### `classlink_list_school_classes`

`GET /schools/{id}/classes` · reads

Lists the classes taught at a school.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The school's sourcedId. |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_users`

`GET /users` · reads

Lists users of every role; filter narrows them, e.g. role='teacher' or email='a@school.org'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_get_user`

`GET /users/{id}` · reads

Returns one user: name, role, email, identifiers and the orgs they belong to.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The user's sourcedId. |

### `classlink_list_user_classes`

`GET /users/{id}/classes` · reads

Lists the classes a user attends or teaches.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The user's sourcedId. |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_students`

`GET /students` · reads

Lists students.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_student_classes`

`GET /students/{id}/classes` · reads

Lists the classes a student is taking.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The student's sourcedId. |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_classes`

`GET /classes` · reads

Lists classes (sections).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_get_class`

`GET /classes/{id}` · reads

Returns one class: title, course, school, terms and periods.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The class's sourcedId. |

### `classlink_list_class_students`

`GET /classes/{id}/students` · reads

Lists the students in a class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The class's sourcedId. |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_class_teachers`

`GET /classes/{id}/teachers` · reads

Lists the teachers of a class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The class's sourcedId. |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_enrollments`

`GET /enrollments` · reads

Lists enrollments: who is in which class, in which role; filter narrows them, e.g. role='student'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_academic_sessions`

`GET /academicSessions` · reads

Lists terms, semesters, grading periods and school years with their dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

### `classlink_list_courses`

`GET /courses` · reads

Lists courses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | How many records to return; the OneRoster default is 100. |
| `offset` | query | no | The index of the first record to return, from 0; with limit, pages through the list. |
| `filter` | query | no | A OneRoster filter, e.g. familyName='Rivera' or role='student'; join two with AND or OR. |
| `sort` | query | no | A field to sort on, e.g. familyName. |
| `orderBy` | query | no | asc or desc, with sort. |
| `fields` | query | no | A comma-separated list of the fields to return, e.g. givenName,familyName. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: The access token and application ID from the OneRoster module of the ClassLink Developer Console, once the district has granted your application access to its Roster Server.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `CLASSLINK_API_KEY`; the stored definition keeps only `Authorization: Bearer ${CLASSLINK_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `classlink_list_schools` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/classlink/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"classlink_list_schools","arguments":{}}}'
```

The server makes `GET /schools` on ClassLink Roster Server with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<ClassLink Roster Server's JSON answer, as text>"
      }
    ]
  }
}
```

The text is ClassLink Roster Server's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

The definition reads a district's OneRoster 1.1 data through the ClassLink OneRoster proxy, which takes a plain bearer token. Two things are needed, both from the ClassLink Developer Console:

1. A OneRoster application. ClassLink's guide: "Create the application from Manage Applications in the developer console." The district then provisions access to that application in its Roster Server and chooses the REST API (not CSV) as the delivery method.
2. In the console's OneRoster module, the application ID and the access token. ClassLink: "You can get your application id from the developer console under OneRoster. This has an access token which is used in the API request as a bearer token." The token does not expire; it can be refreshed from the console.

The base URL is `https://oneroster-proxy.classlink.io/<application id>/ims/oneroster/v1p1`. `GET https://oneroster-proxy.classlink.io/applications`, with the same bearer token, lists the districts that have provisioned the application and their `oneroster_application_id`.

Sources: ClassLink's former developer reference, "Accessing Data" and "Obtaining a List of Applications" and "Getting Started with OneRoster", as archived on 2023-12-11: https://web.archive.org/web/20231211002448/https://developer.classlink.com/reference/accessing-data, https://web.archive.org/web/20231211002448/https://developer.classlink.com/reference/obtaining-list-of-districts-and-servers, https://web.archive.org/web/20231211002448/https://developer.classlink.com/reference/getting-started-with-oneroster-1. The live addresses now redirect to ClassLink's partner help site (https://help.classlink.com/s/classlink-partners-home), which renders only with JavaScript and could not be read.

## How sign-in works

A fixed header on every request; no token exchange:

```
GET https://oneroster-proxy.classlink.io/<application id>/ims/oneroster/v1p1/classes?limit=100&offset=0
Authorization: Bearer <access token from the console>
```

The proxy routes the call to the district's own Roster Server and signs it there with OAuth 1. The alternative, calling the district's Roster Server directly, uses the server URL, client ID and secret shown under the key icon in the console and needs an OAuth 1.0a signature on every request; the host cannot make those (see Quirks), which is why the proxy was chosen.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **ClassLink Roster Server** tile.
2. Enter the address, of the shape `https://oneroster-proxy.classlink.io/YOUR_APP_ID/ims/oneroster/v1p1` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "classlink",
    "baseUrl": "https://oneroster-proxy.classlink.io/YOUR_APP_ID/ims/oneroster/v1p1",
    "key": "${CLASSLINK_KEY}"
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

## Connect ClassLink Roster Server to Claude, ChatGPT, Gemini, Copilot and Grok

Once ClassLink Roster Server's tools are in a deployed server (here named `classlink`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/classlink/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `classlink_list_schools` and so on, only those in the toolsets the key reaches.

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

### How to connect ClassLink Roster Server to Claude

#### Claude Code

```bash
claude mcp add --transport http classlink https://ontology.school.edu/<platform>/classlink/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"classlink": {"type": "http", "url": "https://ontology.school.edu/<platform>/classlink/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `ClassLink Roster Server` and the URL `https://ontology.school.edu/<platform>/classlink/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "classlink": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/classlink/mcp",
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
      "content": "Which tools do you have from ClassLink Roster Server?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/classlink/mcp",
      "name": "classlink",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "classlink"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect ClassLink Roster Server to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect ClassLink Roster Server today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ClassLink Roster Server?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "classlink",
      "server_url": "https://ontology.school.edu/<platform>/classlink/mcp",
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
[mcp_servers.classlink]
url = "https://ontology.school.edu/<platform>/classlink/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect ClassLink Roster Server to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "classlink": {
      "httpUrl": "https://ontology.school.edu/<platform>/classlink/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" classlink https://ontology.school.edu/<platform>/classlink/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ClassLink Roster Server?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "classlink",
      "url": "https://ontology.school.edu/<platform>/classlink/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting ClassLink Roster Server that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect ClassLink Roster Server to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "classlink": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/classlink/mcp",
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
copilot mcp add --transport http classlink https://ontology.school.edu/<platform>/classlink/mcp \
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
    "classlink": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/classlink/mcp",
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
    "classlink": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/classlink/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `ClassLink Roster Server`, a description and the URL `https://ontology.school.edu/<platform>/classlink/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect ClassLink Roster Server to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ClassLink Roster Server?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/classlink/mcp",
      "server_label": "classlink",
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
    server_url="https://ontology.school.edu/<platform>/classlink/mcp",
    server_label="classlink",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http classlink https://ontology.school.edu/<platform>/classlink/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.classlink]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting ClassLink Roster Server that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect ClassLink Roster Server to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "classlink": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/classlink/mcp",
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
    "classlink": {
      "url": "https://ontology.school.edu/<platform>/classlink/mcp",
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

- Paging is OneRoster 1.1's: `limit` (default 100) and `offset` (default 0); servers should return the total in `X-Total-Count` and next/prev links in the `Link` header.
- `filter` takes `field<predicate>'value'`, joined by `AND` or `OR`, e.g. `role='student' AND status='active'`; `sort` and `orderBy=asc|desc`; `fields` picks the fields returned.
- Rate limits: ClassLink says Roster Servers limit requests and answer 429 when exceeded, and asks for exponential backoff with jitter on 429 and 5xx (https://web.archive.org/web/20231211002448/https://developer.classlink.com/reference/oneroster-api-request-limits).
- Only OneRoster 1.1 (`v1p1`) is routed by the proxy; `v1p2` answers "No Endpoint registered".
- The proxy does not route the gradebook: `lineItems`, `results` and class line items and results all answered "No Endpoint registered", so no grades tool is included. Grades would need the direct OAuth 1 route, if the district's server serves them.
- An unknown or deprovisioned application ID answers 400 "Tenant Inactive".

## What was verified and how

- Proxy base URL, bearer token from the console, token never expires: ClassLink "Accessing Data" (archived link above).
- `/applications` listing and its response shape: ClassLink "Obtaining a List of Applications" (archived link above).
- 429 behaviour: ClassLink "OneRoster API Request Limits" (archived link above).
- Paths, `limit`/`offset` defaults, `filter`, `sort`, `orderBy`, `fields`: the 1EdTech OneRoster 1.1 specification, https://www.imsglobal.org/oneroster-v11-final-specification (endpoint tables 3.1a and 3.1b; paging, sorting and filtering sections).
- Which paths the proxy routes: on 2026-12-26, unauthenticated GETs to `https://oneroster-proxy.classlink.io/test/ims/oneroster/v1p1/<path>` for every path in the pick file answered 422 with `routeSignature` `GET /:appId/ims/oneroster/v1p1/<path>` (the route exists, the header is missing), while the gradebook paths and `v1p2` answered 404 "No Endpoint registered". One request with a dummy bearer token answered 400 "Tenant Inactive". No authenticated read was made.

## Not verified

- No read with a real token, so the answers' shapes were not seen.
- ClassLink's current documentation could not be read (JavaScript-only help site); the steps above are from the archived developer reference, dated before April 2024. The console labels may have changed.
- Whether the application ID in the proxy URL is the same value as `oneroster_application_id` from `/applications` (that value is shown URL-encoded, e.g. `MoYPlyQWmG0%3D`).
- Whether query parameters (`filter`, `fields`, …) pass through the proxy unchanged; the routes were confirmed, their parameters only from the OneRoster standard.
- ClassLink's OneClick API (`/v2/my/info` and similar) uses per-user OAuth 2.0 authorization-code sign-in at launchpad.classlink.com and was left out: it reads the signed-in person, not the district.
- The tile colour.

## Free test access

ClassLink's guide: "After you create your OneRoster application, click 'Request Sandbox Access' in the OneRoster section of the Dev Console to receive credentials for our developer Sandbox." The Developer Console is reached from https://help.classlink.com/s/classlink-partners-home; a partner account is required and whether it is free was not confirmed.
