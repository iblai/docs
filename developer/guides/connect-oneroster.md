# How to connect OneRoster 1.2 to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/oneroster.md`](https://github.com/iblai/ontology/blob/main/docs/systems/oneroster.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/oneroster.svg" alt="OneRoster 1.2 logo" width="56" height="56">

ibl.ai/ontology serves OneRoster 1.2 as 21 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read OneRoster 1.2 with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The OneRoster 1.2 tile picked under Systems, beside the HTTP API form it fills: name `oneroster`, a base URL of the shape `https://sis.school.edu/ims/oneroster`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/oneroster.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_orgs` | `GET /rostering/v1p2/orgs` | Lists the districts, schools and departments. |
| `list_schools` | `GET /rostering/v1p2/schools` | Lists schools. |
| `get_school` | `GET /rostering/v1p2/schools/{sourcedId}` | Returns one school. |
| `list_school_classes` | `GET /rostering/v1p2/schools/{schoolSourcedId}/classes` | Lists a school’s classes. |
| `list_school_students` | `GET /rostering/v1p2/schools/{schoolSourcedId}/students` | Lists a school’s students. |
| `list_users` | `GET /rostering/v1p2/users` | Lists users of every role; filter narrows them, e.g. familyName='Lovelace'. |
| `get_user` | `GET /rostering/v1p2/users/{sourcedId}` | Returns one user. |
| `list_students` | `GET /rostering/v1p2/students` | Lists students. |
| `list_teachers` | `GET /rostering/v1p2/teachers` | Lists teachers. |
| `list_classes` | `GET /rostering/v1p2/classes` | Lists classes. |
| `get_class` | `GET /rostering/v1p2/classes/{sourcedId}` | Returns one class. |
| `list_class_students` | `GET /rostering/v1p2/classes/{classSourcedId}/students` | Lists a class’s students. |
| `list_class_teachers` | `GET /rostering/v1p2/classes/{classSourcedId}/teachers` | Lists a class’s teachers. |
| `list_enrollments` | `GET /rostering/v1p2/enrollments` | Lists enrollments: who is in which class, in which role. |
| `list_academic_sessions` | `GET /rostering/v1p2/academicSessions` | Lists terms, semesters, grading periods and school years. |
| `list_courses` | `GET /rostering/v1p2/courses` | Lists courses. |
| `list_class_line_items` | `GET /gradebook/v1p2/classes/{classSourcedId}/lineItems` | Lists a class’s line items: its assignments and other graded work. |
| `list_class_results` | `GET /gradebook/v1p2/classes/{classSourcedId}/results` | Lists every result (score) in a class. |
| `list_student_results` | `GET /gradebook/v1p2/classes/{classSourcedId}/students/{studentSourcedId}/results` | Lists one student’s results in a class. |
| `put_line_item` | `PUT /gradebook/v1p2/lineItems/{sourcedId}` | Creates or replaces a line item; needs the gradebook.createput scope. Body: {"lineItem": {"title", "class": {"sourcedId"}, "dueDate", "resultValueMin", "resultValueMax"}}. |
| `put_result` | `PUT /gradebook/v1p2/results/{sourcedId}` | Creates or replaces a student’s result; needs the gradebook.createput scope. Body: {"result": {"lineItem": {"sourcedId"}, "student": {"sourcedId"}, "score", "scoreStatus", "scoreDate"}}. |

In a deployment each tool's name starts with the system's, e.g. `oneroster_list_orgs`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `oneroster_list_orgs`

`GET /rostering/v1p2/orgs` · reads

Lists the districts, schools and departments.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_schools`

`GET /rostering/v1p2/schools` · reads

Lists schools.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_get_school`

`GET /rostering/v1p2/schools/{sourcedId}` · reads

Returns one school.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, for this school. |

### `oneroster_list_school_classes`

`GET /rostering/v1p2/schools/{schoolSourcedId}/classes` · reads

Lists a school’s classes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schoolSourcedId` | path | yes | The unique identifier, GUID, for the specific school. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_school_students`

`GET /rostering/v1p2/schools/{schoolSourcedId}/students` · reads

Lists a school’s students.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schoolSourcedId` | path | yes | The unique identifier, GUID, for the specific school. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_users`

`GET /rostering/v1p2/users` · reads

Lists users of every role; filter narrows them, e.g. familyName='Lovelace'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_get_user`

`GET /rostering/v1p2/users/{sourcedId}` · reads

Returns one user.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, for this user. |

### `oneroster_list_students`

`GET /rostering/v1p2/students` · reads

Lists students.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_teachers`

`GET /rostering/v1p2/teachers` · reads

Lists teachers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_classes`

`GET /rostering/v1p2/classes` · reads

Lists classes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_get_class`

`GET /rostering/v1p2/classes/{sourcedId}` · reads

Returns one class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, for this class. |

### `oneroster_list_class_students`

`GET /rostering/v1p2/classes/{classSourcedId}/students` · reads

Lists a class’s students.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `classSourcedId` | path | yes | The unique identifier, GUID, for the class. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_class_teachers`

`GET /rostering/v1p2/classes/{classSourcedId}/teachers` · reads

Lists a class’s teachers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `classSourcedId` | path | yes | The unique identifier, GUID, for the class. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_enrollments`

`GET /rostering/v1p2/enrollments` · reads

Lists enrollments: who is in which class, in which role.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_academic_sessions`

`GET /rostering/v1p2/academicSessions` · reads

Lists terms, semesters, grading periods and school years.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_courses`

`GET /rostering/v1p2/courses` · reads

Lists courses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. The sort order should follow the [UNICODE, 16] standard. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_class_line_items`

`GET /gradebook/v1p2/classes/{classSourcedId}/lineItems` · reads

Lists a class’s line items: its assignments and other graded work.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `classSourcedId` | path | yes | The unique identifier, GUID, for the class. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_class_results`

`GET /gradebook/v1p2/classes/{classSourcedId}/results` · reads

Lists every result (score) in a class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `classSourcedId` | path | yes | The unique identifier, GUID, for the class. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_list_student_results`

`GET /gradebook/v1p2/classes/{classSourcedId}/students/{studentSourcedId}/results` · reads

Lists one student’s results in a class.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `classSourcedId` | path | yes | The unique identifier, GUID, for the class. |
| `studentSourcedId` | path | yes | The unique identifier, GUID, for the student. |
| `limit` | query | no | To define the download segmentation value i.e. the maximum number of records to be contained in the response. |
| `offset` | query | no | The number of the first record to be supplied in the segmented response message. |
| `filter` | query | no | The filtering rules to be applied when identifying the records to be supplied in the response message. |
| `sort` | query | no | Identifies the sort criteria to be used for the records in the response message. Use with the orderBy parameter. The sort order should follow the [UNICODE, 16] standard. |
| `orderBy` | query | no | The form of ordering for response to the sorted request i.e. ascending (asc) or descending (desc). The sort order should follow the [UNICODE, 16] standard. |

### `oneroster_put_line_item`

`PUT /gradebook/v1p2/lineItems/{sourcedId}` · writes: left unticked when the tile fills the form

Creates or replaces a line item; needs the gradebook.createput scope. Body: {"lineItem": {"title", "class": {"sourcedId"}, "dueDate", "resultValueMin", "resultValueMax"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, to be allocated to this new lineItem. |
| `body` | body | yes | The JSON body to send, as one object. |

### `oneroster_put_result`

`PUT /gradebook/v1p2/results/{sourcedId}` · writes: left unticked when the tile fills the form

Creates or replaces a student’s result; needs the gradebook.createput scope. Body: {"result": {"lineItem": {"sourcedId"}, "student": {"sourcedId"}, "score", "scoreStatus", "scoreDate"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `sourcedId` | path | yes | The unique identifier, GUID, to be allocated to this new result. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: A client ID, secret and token address from your SIS or rostering hub, such as Infinite Campus, PowerSchool, ClassLink or Skyward.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://sis.school.edu/oauth2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `ONEROSTER_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `https://purl.imsglobal.org/spec/or/v1p2/scope/roster.readonly https://purl.imsglobal.org/spec/or/v1p2/scope/gradebook.readonly`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `oneroster_list_orgs` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/oneroster/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"oneroster_list_orgs","arguments":{}}}'
```

The server makes `GET /rostering/v1p2/orgs` on OneRoster 1.2 with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<OneRoster 1.2's JSON answer, as text>"
      }
    ]
  }
}
```

The text is OneRoster 1.2's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **What to ask the SIS or rostering hub for** (Infinite Campus, PowerSchool, ClassLink, Skyward and others):
  - a client ID and secret;
  - the token address;
  - the OneRoster base address.
- **What the spec requires.** OneRoster 1.2 requires OAuth 2.0 client credentials over TLS 1.2 or 1.3; 1.1's OAuth 1.0a signing was removed. Source: https://www.imsglobal.org/sites/default/files/spec/oneroster/v1p2/rostering-restbinding/OneRosterv1p2RosteringService_RESTBindv1p0.html
- **A vendor example, Infinite Campus:**
  - The admin creates a OneRoster connection in Digital Learning Applications Configuration, choosing the spec version and OAuth 2.0.
  - They share its "Information to Share" fields.
  - OAuth 1.0 connections can no longer be created.
  - Source: https://kb.infinitecampus.com/help/configuring-oneroster-connections

## How sign-in works

- **The token request:** POST to the provider's token address with `Authorization: Basic <key:secret>`, `grant_type=client_credentials` and the scopes.
- **Scopes:**
  - The pick file asks for `https://purl.imsglobal.org/spec/or/v1p2/scope/roster.readonly` and `.../gradebook.readonly`.
  - Narrower scopes exist: `roster-core.readonly` and `roster-demographics.readonly`.
  - Sources: the rostering binding above and https://www.imsglobal.org/sites/default/files/spec/oneroster/v1p2/gradebook-restbinding/OneRosterv1p2GradebookService_RESTBindv1p0.html
- **Lifetime:** the answer carries `expires_in`, with 3,600 seconds recommended. There is no refresh token; the host asks again.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **OneRoster 1.2** tile.
2. Enter the address, of the shape `https://sis.school.edu/ims/oneroster` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "oneroster",
    "baseUrl": "https://sis.school.edu/ims/oneroster",
    "tokenUrl": "https://sis.school.edu/oauth2/token",
    "clientId": "…",
    "clientSecret": "${ONEROSTER_SECRET}"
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

## Connect OneRoster 1.2 to Claude, ChatGPT, Gemini, Copilot and Grok

Once OneRoster 1.2's tools are in a deployed server (here named `oneroster`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/oneroster/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `oneroster_list_orgs` and so on, only those in the toolsets the key reaches.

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

### How to connect OneRoster 1.2 to Claude

#### Claude Code

```bash
claude mcp add --transport http oneroster https://ontology.school.edu/<platform>/oneroster/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"oneroster": {"type": "http", "url": "https://ontology.school.edu/<platform>/oneroster/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `OneRoster 1.2` and the URL `https://ontology.school.edu/<platform>/oneroster/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "oneroster": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/oneroster/mcp",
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
      "content": "Which tools do you have from OneRoster 1.2?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/oneroster/mcp",
      "name": "oneroster",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "oneroster"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect OneRoster 1.2 to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect OneRoster 1.2 today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from OneRoster 1.2?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "oneroster",
      "server_url": "https://ontology.school.edu/<platform>/oneroster/mcp",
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
[mcp_servers.oneroster]
url = "https://ontology.school.edu/<platform>/oneroster/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect OneRoster 1.2 to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "oneroster": {
      "httpUrl": "https://ontology.school.edu/<platform>/oneroster/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" oneroster https://ontology.school.edu/<platform>/oneroster/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from OneRoster 1.2?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "oneroster",
      "url": "https://ontology.school.edu/<platform>/oneroster/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting OneRoster 1.2 that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect OneRoster 1.2 to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "oneroster": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oneroster/mcp",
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
copilot mcp add --transport http oneroster https://ontology.school.edu/<platform>/oneroster/mcp \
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
    "oneroster": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oneroster/mcp",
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
    "oneroster": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oneroster/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `OneRoster 1.2`, a description and the URL `https://ontology.school.edu/<platform>/oneroster/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect OneRoster 1.2 to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from OneRoster 1.2?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/oneroster/mcp",
      "server_label": "oneroster",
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
    server_url="https://ontology.school.edu/<platform>/oneroster/mcp",
    server_label="oneroster",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http oneroster https://ontology.school.edu/<platform>/oneroster/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.oneroster]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting OneRoster 1.2 that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect OneRoster 1.2 to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "oneroster": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/oneroster/mcp",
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
    "oneroster": {
      "url": "https://ontology.school.edu/<platform>/oneroster/mcp",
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

- **The base path varies by vendor.**
  - The spec's paths are `/ims/oneroster/rostering/v1p2` and `/ims/oneroster/gradebook/v1p2`. The pick file adds `/rostering/v1p2` and `/gradebook/v1p2` to the base the customer enters, which usually ends in `/ims/oneroster`.
  - Infinite Campus, for example, puts `/api/oneroster/v1p2/{appName}` before `/ims/oneroster`. Source: https://kb.infinitecampus.com/help/oneroster-api-documentation-oauth-2
- **Paging:**
  - `limit` defaults to 100 and `offset` to 0.
  - A total, when given, is in `X-Total-Count`; a `Link` header (next, prev, first, last) is recommended.
  - Source: the rostering binding.
- **Filters, sorting and fields:**
  - `filter=<field><predicate>'<value>'`, with predicates `= != > >= < <= ~` and at most one `AND` or `OR`.
  - `sort` with `orderBy`, and `fields`, are also supported (same source).
- **The pick file also writes.** It holds two tools that change data: `put_line_item` and `put_result`. They need a gradebook write scope the pick file does not ask for, so they fail with the read-only scopes.

## What was verified and how

- **Built from 1EdTech's published OpenAPI documents**, the sources the pick file names:
  - https://purl.imsglobal.org/spec/or/v1p2/schema/openapi/onerosterv1p2rostersservice_openapi3_v1p0.json
  - https://purl.imsglobal.org/spec/or/v1p2/schema/openapi/onerosterv1p2gradebookservice_openapi3_v1p0.json
- **Scope names.** The rostering document's scope names match the pick file's `roster.readonly` URI. I checked this by reading the document on 2026-12-26.
- **No live read was made this round.**

## Not verified

- **No live call.** Not checked against any vendor's OneRoster server.
- **Vendor variation.** Which filters, sorts and page sizes a given vendor supports.

## Free test access

- **No public sandbox.** 1EdTech's conformance testing is for members: https://www.1edtech.org/standards/oneroster
- **No public reference server** was found. A customer's or vendor's test tenant is the path.

## Vendor documents the tools were cut from

- https://purl.imsglobal.org/spec/or/v1p2/schema/openapi/onerosterv1p2rostersservice_openapi3_v1p0.json (version 1.2)
- https://purl.imsglobal.org/spec/or/v1p2/schema/openapi/onerosterv1p2gradebookservice_openapi3_v1p0.json (version 1.2)
