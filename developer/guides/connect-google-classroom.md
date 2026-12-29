# How to connect Google Classroom to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/google-classroom.md`](https://github.com/iblai/ontology/blob/main/docs/systems/google-classroom.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/google-classroom.svg" alt="Google Classroom logo" width="56" height="56">

ibl.ai/ontology serves Google Classroom as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Google Classroom with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Google Classroom tile picked under Systems, beside the HTTP API form it fills: name `google-classroom`, base URL `https://classroom.googleapis.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/google-classroom.png)

![The steps behind the form's question mark for Google Classroom, opened beside the sign-in fields](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/google-classroom-setup.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_courses` | `GET /v1/courses` | Lists the courses this account may see, newest first: a teacher or student sees their own, a domain administrator every course in the domain. teacherId or studentId (a user id, an email or me, never both) narrows it; courseStates takes one of ACTIVE, ARCHIVED, PROVISIONED, DECLINED, SUSPENDED. |
| `get_course` | `GET /v1/courses/{id}` | Returns one course: name, section, courseState, ownerId and alternateLink; id is the course’s id or an alias. |
| `list_students` | `GET /v1/courses/{courseId}/students` | Lists a course’s students, each with a userId and a profile holding their name; a profile’s email comes back only if the refresh token was granted the classroom.profile.emails scope. |
| `list_teachers` | `GET /v1/courses/{courseId}/teachers` | Lists a course’s teachers, each with a userId and a profile holding their name; a profile’s email comes back only if the refresh token was granted the classroom.profile.emails scope. |
| `list_coursework` | `GET /v1/courses/{courseId}/courseWork` | Lists a course’s coursework, last updated first; only PUBLISHED items unless courseWorkStates is DRAFT or DELETED. orderBy takes updateTime or dueDate, each with asc or desc, e.g. dueDate asc. |
| `get_coursework` | `GET /v1/courses/{courseId}/courseWork/{id}` | Returns one piece of coursework: title, description, workType, state, dueDate and dueTime in UTC, and maxPoints. associatedWithDeveloper is true when it belongs to this OAuth client’s Cloud project, the only project Google lets edit it or grade and return its submissions. |
| `list_submissions` | `GET /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions` | Lists the submissions to one piece of coursework, or to all of a course’s coursework when courseWorkId is -, each with its state, late flag and grades. userId (a user id, an email or me) narrows it to one student; states takes one of NEW, CREATED, TURNED_IN, RETURNED, RECLAIMED_BY_STUDENT; late takes LATE_ONLY or NOT_LATE_ONLY. |
| `get_submission` | `GET /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions/{id}` | Returns one student submission: state, late, draftGrade and assignedGrade; draftGrade is seen only by the course’s teachers. |
| `list_announcements` | `GET /v1/courses/{courseId}/announcements` | Lists a course’s announcements, last updated first; only PUBLISHED ones unless announcementStates is DRAFT or DELETED. |
| `list_topics` | `GET /v1/courses/{courseId}/topics` | Lists a course’s topics, each a topicId and a name; coursework and materials name their topic by topicId. |
| `list_coursework_materials` | `GET /v1/courses/{courseId}/courseWorkMaterials` | Lists a course’s material posts, each with a title, a description and attached links, Drive files, videos or forms, last updated first; only PUBLISHED ones unless courseWorkMaterialStates is DRAFT or DELETED. |
| `list_guardians` | `GET /v1/userProfiles/{studentId}/guardians` | Lists a student’s guardians; studentId is a user id, an email or me. Guardians must be enabled for the domain, whoever asks; then a teacher reads the guardians of students in their own classes and a domain administrator any student’s, and studentId - (every student’s) is for administrators only. |
| `create_coursework` | `POST /v1/courses/{courseId}/courseWork` | Creates coursework, a draft unless state is PUBLISHED; title and workType are required, dueDate and dueTime are in UTC, and only this OAuth client’s Cloud project may later edit it or grade and return its submissions. Body: {"title", "workType": "ASSIGNMENT", "description", "state": "PUBLISHED", "maxPoints", "dueDate": {"year", "month", "day"}, "dueTime": {"hours", "minutes"}, "topicId", "materials": [{"link": {"url"}}]}. |
| `create_announcement` | `POST /v1/courses/{courseId}/announcements` | Posts an announcement in a course, a draft unless state is PUBLISHED. Body: {"text", "state": "PUBLISHED", "materials": [{"link": {"url"}}]}. |
| `grade_submission` | `PATCH /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions/{id}` | Grades a submission as a teacher of the course, only on coursework this OAuth client’s Cloud project created (associatedWithDeveloper true). updateMask is draftGrade (seen only by teachers) or assignedGrade,draftGrade (the grade returned to the student), never assignedGrade alone. Body: {"draftGrade": 90, "assignedGrade": 90}. |
| `return_submission` | `POST /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions/{id}:return` | Returns a turned-in submission to its student, as a teacher of the course and only on coursework this OAuth client’s Cloud project created (associatedWithDeveloper true). It does not copy draftGrade into assignedGrade, so set assignedGrade first. Body: {}. |

In a deployment each tool's name starts with the system's, e.g. `google_classroom_list_courses`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `google_classroom_list_courses`

`GET /v1/courses` · reads

Lists the courses this account may see, newest first: a teacher or student sees their own, a domain administrator every course in the domain. teacherId or studentId (a user id, an email or me, never both) narrows it; courseStates takes one of ACTIVE, ARCHIVED, PROVISIONED, DECLINED, SUSPENDED.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `teacherId` | query | no | Restricts returned courses to those having a teacher with the specified identifier. The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal `"me"`, indicating the requesting user If specified, `student_id` must be empty. |
| `studentId` | query | no | Restricts returned courses to those having a student with the specified identifier. The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal `"me"`, indicating the requesting user If specified, `teacher_id` must be empty. |
| `courseStates` | query | no | Restricts returned courses to those in one of the specified states. If unspecified, Courses in any state are returned. |
| `pageSize` | query | no | Maximum number of items to return. Zero or unspecified indicates that the server may assign a maximum. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_get_course`

`GET /v1/courses/{id}` · reads

Returns one course: name, section, courseState, ownerId and alternateLink; id is the course’s id or an alias.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | Identifier of the course to return. This identifier can be either the Classroom-assigned identifier or an alias. |

### `google_classroom_list_students`

`GET /v1/courses/{courseId}/students` · reads

Lists a course’s students, each with a userId and a profile holding their name; a profile’s email comes back only if the refresh token was granted the classroom.profile.emails scope.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `pageSize` | query | no | Maximum number of items to return. The default is 30 if unspecified or `0`. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_list_teachers`

`GET /v1/courses/{courseId}/teachers` · reads

Lists a course’s teachers, each with a userId and a profile holding their name; a profile’s email comes back only if the refresh token was granted the classroom.profile.emails scope.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `pageSize` | query | no | Maximum number of items to return. The default is 30 if unspecified or `0`. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_list_coursework`

`GET /v1/courses/{courseId}/courseWork` · reads

Lists a course’s coursework, last updated first; only PUBLISHED items unless courseWorkStates is DRAFT or DELETED. orderBy takes updateTime or dueDate, each with asc or desc, e.g. dueDate asc.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `courseWorkStates` | query | no | Restriction on the work status to return. Only courseWork that matches is returned. If unspecified, items with a work status of `PUBLISHED` is returned. |
| `orderBy` | query | no | Optional sort ordering for results. A comma-separated list of fields with an optional sort direction keyword. Supported fields are `updateTime` and `dueDate`. Supported direction keywords are `asc` and `desc`. If not specified, `updateTime desc` is the default behavior. Examples: `dueDate asc,update |
| `pageSize` | query | no | Maximum number of items to return. Zero or unspecified indicates that the server may assign a maximum. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_get_coursework`

`GET /v1/courses/{courseId}/courseWork/{id}` · reads

Returns one piece of coursework: title, description, workType, state, dueDate and dueTime in UTC, and maxPoints. associatedWithDeveloper is true when it belongs to this OAuth client’s Cloud project, the only project Google lets edit it or grade and return its submissions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `id` | path | yes | Identifier of the course work. |

### `google_classroom_list_submissions`

`GET /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions` · reads

Lists the submissions to one piece of coursework, or to all of a course’s coursework when courseWorkId is -, each with its state, late flag and grades. userId (a user id, an email or me) narrows it to one student; states takes one of NEW, CREATED, TURNED_IN, RETURNED, RECLAIMED_BY_STUDENT; late takes LATE_ONLY or NOT_LATE_ONLY.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `courseWorkId` | path | yes | Identifier of the student work to request. This may be set to the string literal `"-"` to request student work for all course work in the specified course. |
| `userId` | query | no | Optional argument to restrict returned student work to those owned by the student with the specified identifier. The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal `"me"`, indicating the requesting user |
| `states` | query | no | Requested submission states. If specified, returned student submissions match one of the specified submission states. |
| `late` | query | no | Requested lateness value. If specified, returned student submissions are restricted by the requested value. If unspecified, submissions are returned regardless of `late` value. |
| `pageSize` | query | no | Maximum number of items to return. Zero or unspecified indicates that the server may assign a maximum. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_get_submission`

`GET /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions/{id}` · reads

Returns one student submission: state, late, draftGrade and assignedGrade; draftGrade is seen only by the course’s teachers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `courseWorkId` | path | yes | Identifier of the course work. |
| `id` | path | yes | Identifier of the student submission. |

### `google_classroom_list_announcements`

`GET /v1/courses/{courseId}/announcements` · reads

Lists a course’s announcements, last updated first; only PUBLISHED ones unless announcementStates is DRAFT or DELETED.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `announcementStates` | query | no | Restriction on the `state` of announcements returned. If this argument is left unspecified, the default value is `PUBLISHED`. |
| `pageSize` | query | no | Maximum number of items to return. Zero or unspecified indicates that the server may assign a maximum. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_list_topics`

`GET /v1/courses/{courseId}/topics` · reads

Lists a course’s topics, each a topicId and a name; coursework and materials name their topic by topicId.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `pageSize` | query | no | Maximum number of items to return. Zero or unspecified indicates that the server may assign a maximum. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_list_coursework_materials`

`GET /v1/courses/{courseId}/courseWorkMaterials` · reads

Lists a course’s material posts, each with a title, a description and attached links, Drive files, videos or forms, last updated first; only PUBLISHED ones unless courseWorkMaterialStates is DRAFT or DELETED.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `courseWorkMaterialStates` | query | no | Restriction on the work status to return. Only course work material that matches is returned. If unspecified, items with a work status of `PUBLISHED` is returned. |
| `pageSize` | query | no | Maximum number of items to return. Zero or unspecified indicates that the server may assign a maximum. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_list_guardians`

`GET /v1/userProfiles/{studentId}/guardians` · reads

Lists a student’s guardians; studentId is a user id, an email or me. Guardians must be enabled for the domain, whoever asks; then a teacher reads the guardians of students in their own classes and a domain administrator any student’s, and studentId - (every student’s) is for administrators only.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `studentId` | path | yes | Filter results by the student who the guardian is linked to. The identifier can be one of the following: * the numeric identifier for the user * the email address of the user * the string literal `"me"`, indicating the requesting user * the string literal `"-"`, indicating that results should be ret |
| `pageSize` | query | no | Maximum number of items to return. Zero or unspecified indicates that the server may assign a maximum. The server may return fewer than the specified number of results. |
| `pageToken` | query | no | nextPageToken value returned from a previous list call, indicating that the subsequent page of results should be returned. The list request must be otherwise identical to the one that resulted in this token. |

### `google_classroom_create_coursework`

`POST /v1/courses/{courseId}/courseWork` · writes: left unticked when the tile fills the form

Creates coursework, a draft unless state is PUBLISHED; title and workType are required, dueDate and dueTime are in UTC, and only this OAuth client’s Cloud project may later edit it or grade and return its submissions. Body: {"title", "workType": "ASSIGNMENT", "description", "state": "PUBLISHED", "maxPoints", "dueDate": {"year", "month", "day"}, "dueTime": {"hours", "minutes"}, "topicId", "materials": [{"link": {"url"}}]}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `body` | body | yes | The JSON body to send, as one object. |

### `google_classroom_create_announcement`

`POST /v1/courses/{courseId}/announcements` · writes: left unticked when the tile fills the form

Posts an announcement in a course, a draft unless state is PUBLISHED. Body: {"text", "state": "PUBLISHED", "materials": [{"link": {"url"}}]}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `body` | body | yes | The JSON body to send, as one object. |

### `google_classroom_grade_submission`

`PATCH /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions/{id}` · writes: left unticked when the tile fills the form

Grades a submission as a teacher of the course, only on coursework this OAuth client’s Cloud project created (associatedWithDeveloper true). updateMask is draftGrade (seen only by teachers) or assignedGrade,draftGrade (the grade returned to the student), never assignedGrade alone. Body: {"draftGrade": 90, "assignedGrade": 90}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `courseWorkId` | path | yes | Identifier of the course work. |
| `id` | path | yes | Identifier of the student submission. |
| `updateMask` | query | no | Mask that identifies which fields on the student submission to update. This field is required to do an update. The update fails if invalid fields are specified. The following fields may be specified by teachers: * `draft_grade` * `assigned_grade` |
| `body` | body | yes | The JSON body to send, as one object. |

### `google_classroom_return_submission`

`POST /v1/courses/{courseId}/courseWork/{courseWorkId}/studentSubmissions/{id}:return` · writes: left unticked when the tile fills the form

Returns a turned-in submission to its student, as a teacher of the course and only on coursework this OAuth client’s Cloud project created (associatedWithDeveloper true). It does not copy draftGrade into assignedGrade, so set assignedGrade first. Body: {}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `courseId` | path | yes | Identifier of the course. This identifier can be either the Classroom-assigned identifier or an alias. |
| `courseWorkId` | path | yes | Identifier of the course work. |
| `id` | path | yes | Identifier of the student submission. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `https://oauth2.googleapis.com/token`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: A web OAuth client in your Google Cloud project with the Google Classroom API enabled, and a teacher’s or a Workspace for Education admin’s refresh token for these scopes under https://www.googleapis.com/auth/: classroom.courses.readonly, classroom.rosters.readonly, classroom.coursework.students, classroom.announcements, classroom.topics.readonly, classroom.courseworkmaterials.readonly, classroom.guardianlinks.students.readonly, classroom.profile.emails, for example from the OAuth 2.0 Playground; an External app left in Testing gets tokens that end after 7 days.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `https://oauth2.googleapis.com/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `GOOGLE_CLASSROOM_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `GOOGLE_CLASSROOM_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `google_classroom_list_courses` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/google-classroom/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"google_classroom_list_courses","arguments":{}}}'
```

The server makes `GET /v1/courses` on Google Classroom with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Google Classroom's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Google Classroom's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A Google Cloud project** with the Google Classroom API enabled, and an OAuth client of type "Web application".
- **A refresh token** from a teacher, or from a Workspace for Education admin, consented for the scopes the pick file's hint lists, e.g. with the OAuth 2.0 Playground set to use that client. The scopes sit under `https://www.googleapis.com/auth/`:
  - `classroom.courses.readonly`, `classroom.rosters.readonly`;
  - `classroom.coursework.students`, `classroom.announcements`;
  - `classroom.topics.readonly`, `classroom.courseworkmaterials.readonly`;
  - `classroom.guardianlinks.students.readonly`, `classroom.profile.emails`.
- **Account type.** Personal Gmail accounts can use Classroom. Behaviour specific to Workspace for Education needs an Education domain. Source: https://developers.google.com/workspace/classroom/guides/onboarding/prerequisites
- **Consent screen.**
  - Classroom scopes are Sensitive, so a consent screen used beyond testers needs Google's verification. Source: https://developers.google.com/workspace/classroom/add-ons/developer-guides/project-configuration
  - An internal app (Workspace users only) avoids that.

## How sign-in works

- **The token request:** OAuth 2.0 refresh-token grant at `https://oauth2.googleapis.com/token`, client ID and secret in the form body.
- **Getting a refresh token:** it is issued only with `access_type=offline`, and `prompt=consent` re-issues one. Access tokens last about an hour; read `expires_in`. Source: https://developers.google.com/identity/protocols/oauth2/web-server
- **Refresh-token limits:** Source: https://developers.google.com/identity/protocols/oauth2
  - **An External app left in Testing gets refresh tokens that end after 7 days.**
  - Each account keeps at most 100 refresh tokens per client.
  - A token dies after 6 months unused.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Google Classroom** tile.
2. Enter the address (`https://classroom.googleapis.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "google-classroom",
    "clientId": "…",
    "clientSecret": "${GOOGLE_CLASSROOM_SECRET}",
    "refreshToken": "${GOOGLE_CLASSROOM_REFRESH_TOKEN}"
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

## Connect Google Classroom to Claude, ChatGPT, Gemini, Copilot and Grok

Once Google Classroom's tools are in a deployed server (here named `google-classroom`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/google-classroom/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `google_classroom_list_courses` and so on, only those in the toolsets the key reaches.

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

### How to connect Google Classroom to Claude

#### Claude Code

```bash
claude mcp add --transport http google-classroom https://ontology.school.edu/<platform>/google-classroom/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"google-classroom": {"type": "http", "url": "https://ontology.school.edu/<platform>/google-classroom/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Google Classroom` and the URL `https://ontology.school.edu/<platform>/google-classroom/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "google-classroom": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/google-classroom/mcp",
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
      "content": "Which tools do you have from Google Classroom?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
      "name": "google-classroom",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "google-classroom"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Google Classroom to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Google Classroom today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Google Classroom?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "google_classroom",
      "server_url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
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
[mcp_servers.google_classroom]
url = "https://ontology.school.edu/<platform>/google-classroom/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Google Classroom to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "google-classroom": {
      "httpUrl": "https://ontology.school.edu/<platform>/google-classroom/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" google-classroom https://ontology.school.edu/<platform>/google-classroom/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Google Classroom?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "google_classroom",
      "url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Google Classroom that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Google Classroom to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "google-classroom": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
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
copilot mcp add --transport http google-classroom https://ontology.school.edu/<platform>/google-classroom/mcp \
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
    "google-classroom": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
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
    "google-classroom": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Google Classroom`, a description and the URL `https://ontology.school.edu/<platform>/google-classroom/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Google Classroom to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Google Classroom?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
      "server_label": "google_classroom",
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
    server_url="https://ontology.school.edu/<platform>/google-classroom/mcp",
    server_label="google_classroom",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http google-classroom https://ontology.school.edu/<platform>/google-classroom/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.google_classroom]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Google Classroom that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Google Classroom to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "google-classroom": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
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
    "google-classroom": {
      "url": "https://ontology.school.edu/<platform>/google-classroom/mcp",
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

- **Paging:**
  - `pageSize` and `pageToken`; follow `nextPageToken` until it is empty.
  - The server may return fewer items than asked.
  - Source: https://developers.google.com/workspace/classroom/reference/rest/v1/courses/list
- **Quotas:**
  - 4,000,000 queries a day per project, 3,000 a minute per client and 1,200 a minute per user.
  - Over the limit the API returns `RESOURCE_EXHAUSTED`; back off exponentially.
  - Source: https://developers.google.com/workspace/classroom/limits
- **Results are scoped.** Data is what the consenting user can see: a teacher's token sees that teacher's classes.
- **Guardians.** Guardian data needs a Workspace for Education domain with guardian access turned on.
- **The pick file also writes.** It holds four tools that change data: `create_coursework`, `create_announcement`, `grade_submission` and `return_submission`. This is why two of the scopes are not read-only.
- **Premium features** need Plus licences: rubrics, grading periods, student groups. Source: https://developers.google.com/workspace/classroom/guides/manage-student-groups

## What was verified and how

- **Built from Google's Discovery document**, the source the pick file names: https://classroom.googleapis.com/$discovery/rest?version=v1.
- **No live read was made this round.**

## Not verified

- **No live call.** Not tested against a real Classroom account.
- **Refresh tokens:** whether a refresh ever returns a new refresh token for this client.

## Free test access

- **Personal account:** a personal Google account can create classes at classroom.google.com and consent to the scopes. A free Google Cloud project is enough for the client.
- **Education domain:** a Workspace for Education demo domain covers education-only behaviour, as a trial (prerequisites page above).

## Vendor documents the tools were cut from

- https://classroom.googleapis.com/$discovery/rest?version=v1 (version 20261122)
