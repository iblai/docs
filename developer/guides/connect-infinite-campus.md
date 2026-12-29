# How to connect Infinite Campus to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/infinite-campus.md`](https://github.com/iblai/ontology/blob/main/docs/systems/infinite-campus.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/infinite-campus.png" alt="Infinite Campus logo" width="56" height="56">

ibl.ai/ontology serves Infinite Campus as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Infinite Campus with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Infinite Campus tile picked under Systems, beside the HTTP API form it fills: name `infinite-campus`, a base URL of the shape `https://district.infinitecampus.org/campus/api/oneroster/v1p2/district/ims/oneroster`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/infinite-campus.png)

The pick file reads Infinite Campus through its **OneRoster 1.2 rostering API (OAuth 2)**. This is the route Infinite Campus documents for third-party systems; it has no other public REST API. The paths and parameters come from the official 1EdTech OneRoster 1.2 rostering OpenAPI document, and Infinite Campus's documentation confirms them (below). The pick file covers rostering only, not gradebook (see Quirks).

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_schools` | `GET /rostering/v1p2/schools` | Lists the district's schools; filter finds one by name, e.g. name~'Plainview'. |
| `get_school` | `GET /rostering/v1p2/schools/{sourcedId}` | Returns one school; its sourcedId is the Campus School GUID. |
| `list_school_classes` | `GET /rostering/v1p2/schools/{schoolSourcedId}/classes` | Lists a school's classes (Campus sections). |
| `list_school_students` | `GET /rostering/v1p2/schools/{schoolSourcedId}/students` | Lists a school's students. |
| `list_students` | `GET /rostering/v1p2/students` | Lists students; filter finds one, e.g. familyName~'Smi' or email='a@school.org'. |
| `get_student` | `GET /rostering/v1p2/students/{sourcedId}` | Returns one student; in 1.2 the sourcedId is the Campus Person GUID. |
| `list_teachers` | `GET /rostering/v1p2/teachers` | Lists teachers; filter finds one by name, email or username. |
| `get_teacher` | `GET /rostering/v1p2/teachers/{sourcedId}` | Returns one teacher by Person GUID. |
| `list_users` | `GET /rostering/v1p2/users` | Lists users of every role (students, teachers, staff, guardians, relatives); filter narrows them. |
| `list_classes` | `GET /rostering/v1p2/classes` | Lists classes; filter finds one by course and section number, e.g. title~'1001 3a'. |
| `get_class` | `GET /rostering/v1p2/classes/{sourcedId}` | Returns one class; its sourcedId is the Campus Section ID. |
| `list_class_students` | `GET /rostering/v1p2/classes/{classSourcedId}/students` | Lists the students in a class. |
| `list_class_teachers` | `GET /rostering/v1p2/classes/{classSourcedId}/teachers` | Lists the teachers of a class. |
| `list_enrollments` | `GET /rostering/v1p2/enrollments` | Lists who is in which class and in which role; filter e.g. userSourcedId='<Person GUID>' AND role='student' gives a student's schedule. |
| `list_terms` | `GET /rostering/v1p2/terms` | Lists terms with their dates; filter finds one by name, e.g. title~'Q1'. |

In a deployment each tool's name starts with the system's, e.g. `infinite_campus_list_schools`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `infinite_campus_list_schools`

`GET /rostering/v1p2/schools` · reads

Lists the district's schools; filter finds one by name, e.g. name~'Plainview'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_get_school`

`GET /rostering/v1p2/schools/{sourcedId}` · reads

Returns one school; its sourcedId is the Campus School GUID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, for this school. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_school_classes`

`GET /rostering/v1p2/schools/{schoolSourcedId}/classes` · reads

Lists a school's classes (Campus sections).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schoolSourcedId` | path | yes | The unique identifier, GUID, for the specific school. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_school_students`

`GET /rostering/v1p2/schools/{schoolSourcedId}/students` · reads

Lists a school's students.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schoolSourcedId` | path | yes | The unique identifier, GUID, for the specific school. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_students`

`GET /rostering/v1p2/students` · reads

Lists students; filter finds one, e.g. familyName~'Smi' or email='a@school.org'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_get_student`

`GET /rostering/v1p2/students/{sourcedId}` · reads

Returns one student; in 1.2 the sourcedId is the Campus Person GUID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, for this student. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_teachers`

`GET /rostering/v1p2/teachers` · reads

Lists teachers; filter finds one by name, email or username.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_get_teacher`

`GET /rostering/v1p2/teachers/{sourcedId}` · reads

Returns one teacher by Person GUID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, for this teacher. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_users`

`GET /rostering/v1p2/users` · reads

Lists users of every role (students, teachers, staff, guardians, relatives); filter narrows them.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_classes`

`GET /rostering/v1p2/classes` · reads

Lists classes; filter finds one by course and section number, e.g. title~'1001 3a'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_get_class`

`GET /rostering/v1p2/classes/{sourcedId}` · reads

Returns one class; its sourcedId is the Campus Section ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, for this class. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_class_students`

`GET /rostering/v1p2/classes/{classSourcedId}/students` · reads

Lists the students in a class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `classSourcedId` | path | yes | The unique identifier, GUID, for the class. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_class_teachers`

`GET /rostering/v1p2/classes/{classSourcedId}/teachers` · reads

Lists the teachers of a class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `classSourcedId` | path | yes | The unique identifier, GUID, for the class. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_enrollments`

`GET /rostering/v1p2/enrollments` · reads

Lists who is in which class and in which role; filter e.g. userSourcedId='<Person GUID>' AND role='student' gives a student's schedule.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

### `infinite_campus_list_terms`

`GET /rostering/v1p2/terms` · reads

Lists terms with their dates; filter finds one by name, e.g. title~'Q1'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |
| `fields` | query | no | To identify the range of fields that should be supplied in the response message. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: The Client ID, Client Secret, Token URL and Base URL from a OneRoster 1.2 (OAuth 2) connection's Information to Share, in Campus's Digital Learning Applications Configuration tool.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://district.infinitecampus.org/campus/oauth2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `INFINITE_CAMPUS_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `https://purl.imsglobal.org/spec/or/v1p2/scope/roster.readonly`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `infinite_campus_list_schools` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/infinite-campus/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"infinite_campus_list_schools","arguments":{}}}'
```

The server makes `GET /rostering/v1p2/schools` on Infinite Campus with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Infinite Campus's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Infinite Campus's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

A district administrator with rights to **Digital Learning Applications Configuration** (formerly Learning Interoperability) does the following:

1. Open Digital Learning Applications Configuration. Choose the application, or click **Add Application**, then click **Generate New OneRoster Connection** (or **Add OneRoster Connection**).
2. In the pop-up, choose **OneRoster 1.2 with OAuth 2**. OAuth 1 connections can no longer be created.
3. Leave Grade Book off; this tool only reads rosters. Mark Demographics only if the district intends to share it.
4. Optional: limit the connection to some schools with **Use School Scoping**.
5. Copy every field in **Information to Share**: the **Client ID**, **Client Secret**, **Token URL** and **Base URL**.

Infinite Campus supports connections only for its Digital Learning Partners. A non-partner may still receive a **roster-sync-only** connection, which is all this tool needs, but Campus Support will not troubleshoot it.

Sources: "Configuring OneRoster Connections" https://kb.infinitecampus.com/help/configuring-oneroster-connections and "OneRoster API" https://kb.infinitecampus.com/help/oneroster-api

## How sign-in works

The connection uses the OAuth 2.0 client-credentials grant. The district's Token URL has the form `https://<district host>/campus/oauth2/token` (Infinite Campus, "Verifying OneRoster Assessments Connections", which gives `Oauth2 Endpoint: https://{{EXTERNAL_URL_LINK}}.infinitecampus.com/campus/oauth2/token` and points to the 1EdTech security framework). The request the host sends is:

```
POST <Token URL>
Authorization: Basic base64(<Client ID>:<Client Secret>)
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=https://purl.imsglobal.org/spec/or/v1p2/scope/roster.readonly
```

Calls then carry `Authorization: Bearer <access_token>` and go to `<Base URL>/rostering/v1p2/...`. Infinite Campus writes every OneRoster endpoint as beginning with `/api/oneroster/v1p2/{appName}/ims/oneroster`, followed by `rostering` or `gradebook`, then `v1p2`, then the endpoint. The pick file's example base URL puts that path behind the district's host and `/campus`. **Use the Base URL from Information to Share exactly as Campus shows it.**

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Infinite Campus** tile.
2. Enter the address, of the shape `https://district.infinitecampus.org/campus/api/oneroster/v1p2/district/ims/oneroster` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "infinite-campus",
    "baseUrl": "https://district.infinitecampus.org/campus/api/oneroster/v1p2/district/ims/oneroster",
    "tokenUrl": "https://district.infinitecampus.org/campus/oauth2/token",
    "clientId": "…",
    "clientSecret": "${INFINITE_CAMPUS_SECRET}"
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

## Connect Infinite Campus to Claude, ChatGPT, Gemini, Copilot and Grok

Once Infinite Campus's tools are in a deployed server (here named `infinite-campus`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/infinite-campus/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `infinite_campus_list_schools` and so on, only those in the toolsets the key reaches.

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

### How to connect Infinite Campus to Claude

#### Claude Code

```bash
claude mcp add --transport http infinite-campus https://ontology.school.edu/<platform>/infinite-campus/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"infinite-campus": {"type": "http", "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Infinite Campus` and the URL `https://ontology.school.edu/<platform>/infinite-campus/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "infinite-campus": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/infinite-campus/mcp",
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
      "content": "Which tools do you have from Infinite Campus?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
      "name": "infinite-campus",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "infinite-campus"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Infinite Campus to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Infinite Campus today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Infinite Campus?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "infinite_campus",
      "server_url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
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
[mcp_servers.infinite_campus]
url = "https://ontology.school.edu/<platform>/infinite-campus/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Infinite Campus to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "infinite-campus": {
      "httpUrl": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" infinite-campus https://ontology.school.edu/<platform>/infinite-campus/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Infinite Campus?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "infinite_campus",
      "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Infinite Campus that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Infinite Campus to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "infinite-campus": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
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
copilot mcp add --transport http infinite-campus https://ontology.school.edu/<platform>/infinite-campus/mcp \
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
    "infinite-campus": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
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
    "infinite-campus": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Infinite Campus`, a description and the URL `https://ontology.school.edu/<platform>/infinite-campus/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Infinite Campus to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Infinite Campus?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
      "server_label": "infinite_campus",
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
    server_url="https://ontology.school.edu/<platform>/infinite-campus/mcp",
    server_label="infinite_campus",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http infinite-campus https://ontology.school.edu/<platform>/infinite-campus/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.infinite_campus]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Infinite Campus that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Infinite Campus to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "infinite-campus": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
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
    "infinite-campus": {
      "url": "https://ontology.school.edu/<platform>/infinite-campus/mcp",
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

- **Paging.** `limit` defaults to 100, and values of 50,000 or more are refused. `offset` must be a multiple of `limit`, or the call fails with a 422. The response header `x-total-count` gives the total. The Consumer Guidelines recommend a page size of 10,000 for bulk pulls.
- **Filters.** The form is `field='value'`; `~` means contains, and clauses join with `AND`/`OR`. Field names are case-sensitive and values are not. `fields` limits the returned fields.
- **Load rules (Consumer Guidelines).** Serial requests only during peak hours, at most 5 concurrent requests off-peak, and full syncs weekly with nightly `dateLastModified` deltas.
- **IDs.** In 1.2, a user's sourcedId is the **Person GUID**, a class's is the **Section ID**, and a school's is the **School GUID**.
- **Scope of the data.** Only the **active school year** is served. Records marked External LMS Exclude are left out. Data refreshes on a daily cache, so changes may appear the next day.
- **Gradebook is not picked.** Grade-book endpoints require a second header, `x-vendor-authorization: {vendorKey}:{vendorSecret}`, issued only to Digital Learning Partners. Without it they answer 401. The host cannot send an OAuth token and a second secret header together.
- **Infinite Campus-only endpoints** (`/studentEnrollments`, `/teacherEnrollments`, `/guardians`, `/relatives`, `/administrators`) are named in the Consumer Guidelines, but they are not in the 1EdTech document the builder checks against, so they are left out.

## What was verified and how

- **Paths, query parameters and operation names:** the official 1EdTech document https://purl.imsglobal.org/spec/or/v1p2/schema/openapi/onerosterv1p2rostersservice_openapi3_v1p0.json. The builder checks every pick against it.
- **That Campus serves these 1.2 endpoints, the URL prefix, parameter behaviour, defaults, the 50,000 limit, the offset rule, `x-total-count` and the ID meanings:** "OneRoster API Documentation (OAuth 2)" https://kb.infinitecampus.com/help/oneroster-12-api-documentation (Last Modified 11/20/2026).
- **The token endpoint form and client-credentials grant:** "Verifying OneRoster Assessments Connections" (PDF export) https://kb.infinitecampus.com/help/pdfexport/id/627c1cbbaa5981160848bb3c
- **The vendor-authorization header for gradebook:** "Connecting to OneRoster Grade Book Endpoints" https://kb.infinitecampus.com/help/pdfexport/id/5f3ee90f8e121c791e743fcb
- **Load guidance and Campus-specific endpoints:** "OneRoster API Consumer Guidelines" https://kb.infinitecampus.com/help/oneroster-api-consumer-guidelines
- **Credential steps, OAuth 2 only, and non-partner limits:** the two articles under "What the customer provides".
- **No live read was made.**

## Not verified

- Whether the Basic header is the only client-authentication method Campus accepts. Basic is what the OneRoster 1.2 spec recommends, and Campus cites the 1EdTech security framework.
- Whether Campus requires, or rejects, the `roster.readonly` scope in the token request. Campus's Swagger asks the user to "check the scopes", so scopes exist, but their exact names on Campus are not published.
- Whether the Token URL carries an `appName` query.
- That the example base URL (`…/campus/api/oneroster/v1p2/<appName>/ims/oneroster`) matches the exact string Campus prints. It is assembled from two Campus documents, which spell the prefix differently (one omits `oneroster/v1p2/{appName}`).
- Rate limits beyond the concurrency guidance.

## Free test access

There is none. Credentials come only from a district's Campus site. Each connection's **Troubleshooting Documentation** section links a per-district Swagger page (`https://<host>/campus/interactive-documentation/?url=/campus/api/ims/oneroster/rostering/v1p2/openapi.json?appName=<appName>`) where an administrator can try GET requests.

## Vendor documents the tools were cut from

- https://purl.imsglobal.org/spec/or/v1p2/schema/openapi/onerosterv1p2rostersservice_openapi3_v1p0.json (version 1.2)
