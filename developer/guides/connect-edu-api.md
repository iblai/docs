# How to connect 1EdTech Edu-API to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/edu-api.md`](https://github.com/iblai/ontology/blob/main/docs/systems/edu-api.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/edu-api.png" alt="1EdTech Edu-API logo" width="56" height="56">

ibl.ai/ontology serves 1EdTech Edu-API as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read 1EdTech Edu-API with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The 1EdTech Edu-API tile picked under Systems, beside the HTTP API form it fills: name `edu-api`, a base URL of the shape `https://sis.school.edu/1edtech/eduapi/base/v1p0`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/edu-api.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_persons` | `GET /persons` | Lists people; filter finds one by a name or an identifier. |
| `get_person` | `GET /persons/{id}` | Returns one person. |
| `list_students` | `GET /students` | Lists students. |
| `list_staff` | `GET /staff` | Lists staff. |
| `list_academic_sessions` | `GET /academicSessions` | Lists terms and other academic sessions with their dates. |
| `list_session_course_offerings` | `GET /academicSessions/{id}/courseOfferings` | Lists the course offerings of one academic session. |
| `list_course_templates` | `GET /courseTemplates` | Lists catalog courses. |
| `list_course_offerings` | `GET /courseOfferings` | Lists course offerings: the sections taught in a session. |
| `get_course_offering` | `GET /courseOfferings/{id}` | Returns one course offering. |
| `list_course_offering_students` | `GET /courseOfferings/{id}/students` | Lists the students of one course offering. |
| `list_course_offering_staff` | `GET /courseOfferings/{id}/staff` | Lists the staff who teach one course offering. |
| `list_course_offering_enrollments` | `GET /courseOfferings/{id}/enrollments` | Lists the enrollments in one course offering. |
| `list_enrollments` | `GET /enrollments` | Lists enrollments; filter narrows to one person. |
| `list_organizations` | `GET /organizations` | Lists the institution's colleges, schools and departments. |
| `list_affiliations` | `GET /affiliations` | Lists people's affiliations with organizations. |

In a deployment each tool's name starts with the system's, e.g. `edu_api_list_persons`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `edu_api_list_persons`

`GET /persons` · reads

Lists people; filter finds one by a name or an identifier.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_get_person`

`GET /persons/{id}` · reads

Returns one person.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The sourcedId of the Person |

### `edu_api_list_students`

`GET /students` · reads

Lists students.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_staff`

`GET /staff` · reads

Lists staff.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_academic_sessions`

`GET /academicSessions` · reads

Lists terms and other academic sessions with their dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_session_course_offerings`

`GET /academicSessions/{id}/courseOfferings` · reads

Lists the course offerings of one academic session.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The sourcedId of the AcademicSession |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_course_templates`

`GET /courseTemplates` · reads

Lists catalog courses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_course_offerings`

`GET /courseOfferings` · reads

Lists course offerings: the sections taught in a session.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_get_course_offering`

`GET /courseOfferings/{id}` · reads

Returns one course offering.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The sourcedId of the CourseOffering |

### `edu_api_list_course_offering_students`

`GET /courseOfferings/{id}/students` · reads

Lists the students of one course offering.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The sourcedId of the CourseOffering |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_course_offering_staff`

`GET /courseOfferings/{id}/staff` · reads

Lists the staff who teach one course offering.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The sourcedId of the CourseOffering |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_course_offering_enrollments`

`GET /courseOfferings/{id}/enrollments` · reads

Lists the enrollments in one course offering.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The sourcedId of the CourseOffering |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_enrollments`

`GET /enrollments` · reads

Lists enrollments; filter narrows to one person.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_organizations`

`GET /organizations` · reads

Lists the institution's colleges, schools and departments.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

### `edu_api_list_affiliations`

`GET /affiliations` · reads

Lists people's affiliations with organizations.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | Specifices the download segmentation value i.e. the maximum number of records to be contained in the response. Default: 100. |
| `offset` | query | no | Specifices the number of the first record to be supplied in the segmented response message. Default: 0. |
| `filter` | query | no | Specifies that the returned collection should be filtered using the supplied criteria. |
| `sort` | query | no | Specifies that the collection should be sorted on the given data field value. The form of ordering is implementation dependent if the 'orderBy' attribute is not used. |
| `orderBy` | query | no | Specifies whether the collection should be ordered ascending (asc) or descending (desc). |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: A client ID, secret and token address from a student system that serves Edu-API 1.0, such as PeopleSoft Campus Solutions.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://sis.school.edu/oauth2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `EDU_API_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `http://purl.1edtech.org/spec/eduapi/v1p0/scope/core.readonly`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `edu_api_list_persons` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/edu-api/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"edu_api_list_persons","arguments":{}}}'
```

The server makes `GET /persons` on 1EdTech Edu-API with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<1EdTech Edu-API's JSON answer, as text>"
      }
    ]
  }
}
```

The text is 1EdTech Edu-API's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **What to ask the student system for:**
  - a client ID and secret;
  - the token address;
  - the Edu-API base address.
- **The spec requires client credentials.** All REST implementations MUST support OAuth 2.0 client credentials; the provider hosts the token endpoint. Source: https://standards.1edtech.org/edu-api/specifications/standards/v1p0
- **A certified provider: PeopleSoft.**
  - Oracle PeopleSoft Campus Solutions v9.2.35 is certified as an Edu-API v1.0 Education Service Provider (REST). Source: https://site.imsglobal.org/certifications/oracle-corporation/oracle-peoplesoft-campus-solutions
  - Its setup is in `peoplesoft-campus-solutions.md` in this folder.

## How sign-in works

- **The token request:** POST to the provider's token address with `grant_type=client_credentials` and the scopes. The pick file sends the client ID and secret in HTTP Basic. The spec defers the details to the 1EdTech Security Framework: https://www.imsglobal.org/spec/security/v1p1
- **Lifetime:** set by provider policy, with 3,600 seconds recommended. There is no refresh token; ask again.
- **Errors:** 401 means a bad or expired token; 403 means a missing scope (spec above).

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **1EdTech Edu-API** tile.
2. Enter the address, of the shape `https://sis.school.edu/1edtech/eduapi/base/v1p0` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "edu-api",
    "baseUrl": "https://sis.school.edu/1edtech/eduapi/base/v1p0",
    "tokenUrl": "https://sis.school.edu/oauth2/token",
    "clientId": "…",
    "clientSecret": "${EDU_API_SECRET}"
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

## Connect 1EdTech Edu-API to Claude, ChatGPT, Gemini, Copilot and Grok

Once 1EdTech Edu-API's tools are in a deployed server (here named `edu-api`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/edu-api/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `edu_api_list_persons` and so on, only those in the toolsets the key reaches.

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

### How to connect 1EdTech Edu-API to Claude

#### Claude Code

```bash
claude mcp add --transport http edu-api https://ontology.school.edu/<platform>/edu-api/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"edu-api": {"type": "http", "url": "https://ontology.school.edu/<platform>/edu-api/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `1EdTech Edu-API` and the URL `https://ontology.school.edu/<platform>/edu-api/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "edu-api": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/edu-api/mcp",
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
      "content": "Which tools do you have from 1EdTech Edu-API?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/edu-api/mcp",
      "name": "edu-api",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "edu-api"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect 1EdTech Edu-API to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect 1EdTech Edu-API today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from 1EdTech Edu-API?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "edu_api",
      "server_url": "https://ontology.school.edu/<platform>/edu-api/mcp",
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
[mcp_servers.edu_api]
url = "https://ontology.school.edu/<platform>/edu-api/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect 1EdTech Edu-API to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "edu-api": {
      "httpUrl": "https://ontology.school.edu/<platform>/edu-api/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" edu-api https://ontology.school.edu/<platform>/edu-api/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from 1EdTech Edu-API?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "edu_api",
      "url": "https://ontology.school.edu/<platform>/edu-api/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting 1EdTech Edu-API that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect 1EdTech Edu-API to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "edu-api": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/edu-api/mcp",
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
copilot mcp add --transport http edu-api https://ontology.school.edu/<platform>/edu-api/mcp \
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
    "edu-api": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/edu-api/mcp",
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
    "edu-api": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/edu-api/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `1EdTech Edu-API`, a description and the URL `https://ontology.school.edu/<platform>/edu-api/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect 1EdTech Edu-API to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from 1EdTech Edu-API?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/edu-api/mcp",
      "server_label": "edu_api",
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
    server_url="https://ontology.school.edu/<platform>/edu-api/mcp",
    server_label="edu_api",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http edu-api https://ontology.school.edu/<platform>/edu-api/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.edu_api]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting 1EdTech Edu-API that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect 1EdTech Edu-API to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "edu-api": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/edu-api/mcp",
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
    "edu-api": {
      "url": "https://ontology.school.edu/<platform>/edu-api/mcp",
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

- **The spec's base path.** The spec says all paths MUST include `/1edtech/eduapi/base/v1p0`, and the OpenAPI document's server is `https://example.org/1edtech/eduapi/base/v1p0`. The pick file's example base, `https://sis.school.edu/ims/eduapi/v1p0`, does not follow that; the customer enters their provider's real base.
- **Scope URI mismatch.**
  - The OpenAPI document's scope is `http://purl.1edtech.org/spec/eduapi/v1p0/scope/core.readonly`.
  - The pick file asks for `https://purl.imsglobal.org/spec/eduapi/v1p0/scope/core.readonly`, a different string.
  - A strict provider would refuse the pick file's scope. I checked this by reading the document on 2026-12-26; the pick file was not changed (out of scope for this task).
- **Person operations and scope.** The document's scope text says `core.readonly` covers all GETs "except those in PersonManagement". Yet the document's own per-operation security lists `core.readonly` on `/persons`, `/students` and `/staff`. Providers may differ on this.
- **Paging:**
  - `limit` and `offset`.
  - The spec text gives `limit` a default of 100, while the example schema says 50, maximum 50.
  - There is no count header; a short or empty page ends the list.
- **Filters:** use OneRoster's predicates. Providers may support only some, declared through `x-imssf-supported-expressions`.
- Source for paging and filters: the spec page above.

## What was verified and how

- **15 endpoints pass the builder's check** against the public 1EdTech document, https://purl.imsglobal.org/spec/eduapi/v1p0/schema/openapi/eduapi_v1p0_openapi3.json.

## Not verified

- **No live call.** Not checked against any provider.
- **Scope and base.** Whether a provider such as PeopleSoft accepts the pick file's scope URI, and what base path it serves.

## Free test access

- **No public sandbox.** 1EdTech's Edu-API page lists no public reference implementation; it points members to 1EdTech support: https://www.1edtech.org/standards/edu-api
- **Conformance testing** is for members.

## Vendor documents the tools were cut from

- https://purl.imsglobal.org/spec/eduapi/v1p0/schema/openapi/eduapi_v1p0_openapi3.json (version 1.0)
