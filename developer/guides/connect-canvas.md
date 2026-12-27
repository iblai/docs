# How to connect Canvas LMS to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/canvas.md`](https://github.com/iblai/ontology/blob/main/docs/systems/canvas.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/canvas.svg" alt="Canvas LMS logo" width="56" height="56">

ibl.ai/ontology serves Canvas LMS as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Canvas LMS with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Canvas LMS tile picked under Systems, beside the HTTP API form it fills: name `canvas`, a base URL of the shape `https://school.instructure.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/canvas.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_courses` | `GET /api/v1/courses` | Lists the courses the token’s user is enrolled in. |
| `get_course` | `GET /api/v1/courses/{id}` | Returns one course. |
| `list_course_users` | `GET /api/v1/courses/{course_id}/users` | Lists the people in a course: students, teachers, TAs and observers. |
| `list_enrollments` | `GET /api/v1/courses/{course_id}/enrollments` | Lists a course’s enrollments, with each one’s grades. |
| `list_assignments` | `GET /api/v1/courses/{course_id}/assignments` | Lists a course’s assignments with due dates and points. |
| `get_assignment` | `GET /api/v1/courses/{course_id}/assignments/{id}` | Returns one assignment. |
| `list_submissions` | `GET /api/v1/courses/{course_id}/assignments/{assignment_id}/submissions` | Lists the submissions to one assignment, with scores and grades. |
| `list_student_submissions` | `GET /api/v1/courses/{course_id}/students/submissions` | Lists submissions across assignments, for chosen students or all of them. |
| `list_missing_submissions` | `GET /api/v1/users/{user_id}/missing_submissions` | Lists the past-due assignments a student has not submitted. |
| `list_conversations` | `GET /api/v1/conversations` | Lists the inbox conversations of the token’s user, newest first. |
| `get_user_profile` | `GET /api/v1/users/{user_id}/profile` | Returns a user’s profile. |
| `create_assignment` | `POST /api/v1/courses/{course_id}/assignments` | Creates an assignment. Body: {"assignment": {"name", "points_possible", "due_at", "submission_types", "published"}}. |
| `update_assignment` | `PUT /api/v1/courses/{course_id}/assignments/{id}` | Edits an assignment. Body: {"assignment": {the fields to change}}. |
| `grade_submission` | `PUT /api/v1/courses/{course_id}/assignments/{assignment_id}/submissions/{user_id}` | Grades or comments on a student’s submission; the student sees both. Body: {"submission": {"posted_grade"}, "comment": {"text_comment"}}. |
| `enroll_user` | `POST /api/v1/courses/{course_id}/enrollments` | Enrolls a user in a course. Body: {"enrollment": {"user_id", "type": "StudentEnrollment", "enrollment_state": "active"}}. |
| `send_message` | `POST /api/v1/conversations` | Sends an inbox message. Body: {"recipients": [user ids], "subject", "body"}. |

In a deployment each tool's name starts with the system's, e.g. `canvas_list_courses`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `canvas_list_courses`

`GET /api/v1/courses` · reads

Lists the courses the token’s user is enrolled in.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `enrollment_type` | query | no | When set, only return courses where the user is enrolled as this type. For example, set to "teacher" to return only courses where the user is enrolled as a Teacher. This argument is ignored if enrollment_role is given. |
| `enrollment_state` | query | no | When set, only return courses where the user has an enrollment with the given state. This will respect section/course/term date overrides. |
| `state` | query | no | If set, only return courses that are in the given state(s). By default, "available" is returned for students and observers, and anything except "deleted", for all other enrollment types |
| `include` | query | no | - "needs_grading_count": Optional information to include with each Course. When needs_grading_count is given, and the current user has grading rights, the total number of submissions needing grading for all assignments is returned. - "syllabus_body": Optional information to include with each Course. |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_get_course`

`GET /api/v1/courses/{id}` · reads

Returns one course.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | Scope response to id |
| `include` | query | no | - "all_courses": Also search recently deleted courses. - "permissions": Include permissions the current user has for the course. - "observed_users": Include observed users in the enrollments - "course_image": Include course image url if a course image has been set - "banner_image": Include course ba |

### `canvas_list_course_users`

`GET /api/v1/courses/{course_id}/users` · reads

Lists the people in a course: students, teachers, TAs and observers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `search_term` | query | no | The partial name or full ID of the users to match and return in the results list. |
| `enrollment_type` | query | no | When set, only return users where the user is enrolled as this type. "student_view" implies include[]=test_student. This argument is ignored if enrollment_role is given. |
| `include` | query | no | - "enrollments": Optionally include with each Course the user's current and invited enrollments. If the user is enrolled as a student, and the account has permission to manage or view all grades, each enrollment will include a 'grades' key with 'current_score', 'final_score', 'current_grade' and 'fi |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_list_enrollments`

`GET /api/v1/courses/{course_id}/enrollments` · reads

Lists a course’s enrollments, with each one’s grades.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `type` | query | no | A list of enrollment types to return. Accepted values are 'StudentEnrollment', 'TeacherEnrollment', 'TaEnrollment', 'DesignerEnrollment', and 'ObserverEnrollment.' If omitted, all enrollment types are returned. This argument is ignored if `role` is given. |
| `state` | query | no | Filter by enrollment state. If omitted, 'active' and 'invited' enrollments are returned. The following synthetic states are supported only when querying a user's enrollments (either via user_id argument or via user enrollments endpoint): +current_and_invited+, +current_and_future+, +current_future_a |
| `user_id` | query | no | Filter by user_id (only valid for course or section enrollment queries). If set to the current user's id, this is a way to determine if the user has any enrollments in the course or section, independent of whether the user has permission to view other people on the roster. |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_list_assignments`

`GET /api/v1/courses/{course_id}/assignments` · reads

Lists a course’s assignments with due dates and points.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `search_term` | query | no | The partial title of the assignments to match and return. |
| `bucket` | query | no | If included, only return certain assignments depending on due date and submission status. |
| `order_by` | query | no | Determines the order of the assignments. Defaults to "position". |
| `include` | query | no | Optional information to include with each assignment: submission:: The current user's current +Submission+ assignment_visibility:: An array of ids of students who can see the assignment all_dates:: An array of +AssignmentDate+ structures, one for each override, and also a +base+ if the assignment ha |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_get_assignment`

`GET /api/v1/courses/{course_id}/assignments/{id}` · reads

Returns one assignment.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `id` | path | yes | Scope response to id |
| `include` | query | no | Associations to include with the assignment. The "assignment_visibility" option requires that the Differentiated Assignments course feature be turned on. If "observed_users" is passed, submissions for observed users will also be included. For "score_statistics" to be included, the "submission" optio |

### `canvas_list_submissions`

`GET /api/v1/courses/{course_id}/assignments/{assignment_id}/submissions` · reads

Lists the submissions to one assignment, with scores and grades.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `assignment_id` | path | yes | Scope response to assignment_id |
| `include` | query | no | Associations to include with the group. "group" will add group_id and group_name. |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_list_student_submissions`

`GET /api/v1/courses/{course_id}/students/submissions` · reads

Lists submissions across assignments, for chosen students or all of them.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `student_ids` | query | no | List of student ids to return submissions for. If this argument is omitted, return submissions for the calling user. Students may only list their own submissions. Observers may only list those of associated students. The special id "all" will return submissions for all students in the course/section |
| `assignment_ids` | query | no | List of assignments to return submissions for. If none are given, submissions for all assignments are returned. |
| `workflow_state` | query | no | The current status of the submission |
| `graded_since` | query | no | If this argument is set, the response will only include submissions that were graded after the specified date_time. This will exclude submissions that have not been graded. The value must be formatted as ISO 8601 YYYY-MM-DDTHH:MM:SSZ. |
| `include` | query | no | Associations to include with the group. `total_scores` requires the `grouped` argument. |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_list_missing_submissions`

`GET /api/v1/users/{user_id}/missing_submissions` · reads

Lists the past-due assignments a student has not submitted.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `user_id` | path | yes | the student's ID |
| `course_ids` | query | no | Optionally restricts the list of past-due assignments to only those associated with the specified course IDs. Required if observed_user_id is passed. |
| `include` | query | no | "planner_overrides":: Optionally include the assignment's associated planner override, if it exists, for the current user. These will be returned under a +planner_override+ key "course":: Optionally include the assignments' courses |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_list_conversations`

`GET /api/v1/conversations` · reads

Lists the inbox conversations of the token’s user, newest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `scope` | query | no | When set, only return conversations of the specified type. For example, set to "unread" to return only conversations that haven't been read. The default behavior is to return all non-archived conversations (i.e. read and unread). |
| `filter` | query | no | When set, only return conversations for the specified courses, groups or users. The id should be prefixed with its type, e.g. "user_123", |
| `per_page` | query | no | The number of items to return per page. Defaults to 10. Maximum is 100. |
| `page` | query | no | The page number to return. Defaults to 1. |

### `canvas_get_user_profile`

`GET /api/v1/users/{user_id}/profile` · reads

Returns a user’s profile.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `user_id` | path | yes | Scope response to user_id |

### `canvas_create_assignment`

`POST /api/v1/courses/{course_id}/assignments` · writes: left unticked when the tile fills the form

Creates an assignment. Body: {"assignment": {"name", "points_possible", "due_at", "submission_types", "published"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `body` | body | yes | The JSON body to send, as one object. |

### `canvas_update_assignment`

`PUT /api/v1/courses/{course_id}/assignments/{id}` · writes: left unticked when the tile fills the form

Edits an assignment. Body: {"assignment": {the fields to change}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `id` | path | yes | Scope response to id |
| `body` | body | yes | The JSON body to send, as one object. |

### `canvas_grade_submission`

`PUT /api/v1/courses/{course_id}/assignments/{assignment_id}/submissions/{user_id}` · writes: left unticked when the tile fills the form

Grades or comments on a student’s submission; the student sees both. Body: {"submission": {"posted_grade"}, "comment": {"text_comment"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `assignment_id` | path | yes | Scope response to assignment_id |
| `user_id` | path | yes | Scope response to user_id |
| `body` | body | yes | The JSON body to send, as one object. |

### `canvas_enroll_user`

`POST /api/v1/courses/{course_id}/enrollments` · writes: left unticked when the tile fills the form

Enrolls a user in a course. Body: {"enrollment": {"user_id", "type": "StudentEnrollment", "enrollment_state": "active"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `course_id` | path | yes | Scope response to course_id |
| `body` | body | yes | The JSON body to send, as one object. |

### `canvas_send_message`

`POST /api/v1/conversations` · writes: left unticked when the tile fills the form

Sends an inbox message. Body: {"recipients": [user ids], "subject", "body"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: An access token from your Canvas profile: Account, Settings, New access token.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `CANVAS_API_KEY`; the stored definition keeps only `Authorization: Bearer ${CANVAS_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `canvas_list_courses` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/canvas/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"canvas_list_courses","arguments":{}}}'
```

The server makes `GET /api/v1/courses` on Canvas LMS with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Canvas LMS's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Canvas LMS's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The school's Canvas address**, e.g. `https://school.instructure.com`.
- **A personal access token**, made like this:
  1. In Canvas, go to Account > Settings.
  2. Under "Approved Integrations", click "+ New Access Token".
  3. Give it a purpose and an expiry, then generate it.
  4. Copy the token at once: Canvas shows it a single time.
  - Instructure calls these tokens "password equivalent". Source: https://canvas.instructure.com/doc/api/file.oauth.html
- **Which account makes it matters.** The token carries the access of the user who made it. An account with an admin role, or one dedicated to the integration, sees the whole sub-account; a teacher's token sees only their own courses.
- **Canvas policy limits this setup.** Canvas's API policy says an app used by many people must use OAuth, not ask each user to paste a token (same page). One integration account holding one token is the case this setup covers.

## How sign-in works

- **A fixed header:** `Authorization: Bearer <token>`.
- **No refresh.** The token lasts until it expires or is deleted.
- **Expiry rules are tightening.** Instructure's community notes say a purpose is now required, instructor tokens default to 90 days, student tokens must expire, and existing user tokens for non-admin roles expired on 2026-07-18. These notes come from search summaries of https://community.instructure.com/en/en/kb/articles/662901-how-do-i-manage-api-access-tokens-in-my-user-account; the page did not render for me.
- **User tokens are being phased out.** Instructure plans to "move beyond user-generated access tokens" toward API keys in Canvas Apps, with early 2027 targeted: https://community.instructure.com/en/instructure/discussion/667667/security-first-api-access-our-plans-to-move-beyond-user-generated-access-tokens
- **Plan for renewal.** Expect to renew the token, and watch for the change to Canvas Apps keys.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Canvas LMS** tile.
2. Enter the address, of the shape `https://school.instructure.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "canvas",
    "baseUrl": "https://school.instructure.com",
    "key": "${CANVAS_KEY}"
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

## Connect Canvas LMS to Claude, ChatGPT, Gemini, Copilot and Grok

Once Canvas LMS's tools are in a deployed server (here named `canvas`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/canvas/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `canvas_list_courses` and so on, only those in the toolsets the key reaches.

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

### How to connect Canvas LMS to Claude

#### Claude Code

```bash
claude mcp add --transport http canvas https://ontology.school.edu/<platform>/canvas/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"canvas": {"type": "http", "url": "https://ontology.school.edu/<platform>/canvas/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Canvas LMS` and the URL `https://ontology.school.edu/<platform>/canvas/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "canvas": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/canvas/mcp",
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
      "content": "Which tools do you have from Canvas LMS?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/canvas/mcp",
      "name": "canvas",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "canvas"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Canvas LMS to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Canvas LMS today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Canvas LMS?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "canvas",
      "server_url": "https://ontology.school.edu/<platform>/canvas/mcp",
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
[mcp_servers.canvas]
url = "https://ontology.school.edu/<platform>/canvas/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Canvas LMS to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "canvas": {
      "httpUrl": "https://ontology.school.edu/<platform>/canvas/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" canvas https://ontology.school.edu/<platform>/canvas/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Canvas LMS?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "canvas",
      "url": "https://ontology.school.edu/<platform>/canvas/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Canvas LMS that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Canvas LMS to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "canvas": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/canvas/mcp",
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
copilot mcp add --transport http canvas https://ontology.school.edu/<platform>/canvas/mcp \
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
    "canvas": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/canvas/mcp",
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
    "canvas": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/canvas/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Canvas LMS`, a description and the URL `https://ontology.school.edu/<platform>/canvas/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Canvas LMS to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Canvas LMS?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/canvas/mcp",
      "server_label": "canvas",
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
    server_url="https://ontology.school.edu/<platform>/canvas/mcp",
    server_label="canvas",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http canvas https://ontology.school.edu/<platform>/canvas/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.canvas]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Canvas LMS that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Canvas LMS to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "canvas": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/canvas/mcp",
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
    "canvas": {
      "url": "https://ontology.school.edu/<platform>/canvas/mcp",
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

- **Pagination:**
  - Default page size is 10; raise it with `per_page`.
  - The maximum is unspecified.
  - Always follow the `Link` header (`next`, `prev`, `first`, `last`) as opaque URLs; `last` may be absent.
  - Source: https://canvas.instructure.com/doc/api/file.pagination.html
- **Throttling:**
  - Each response carries `X-Request-Cost`.
  - `X-Rate-Limit-Remaining` appears when throttling applies, and a throttled request gets 429.
  - The quota is per token, and parallel requests pay a pre-flight penalty.
  - Source: https://canvas.instructure.com/doc/api/file.throttling.html
- **The pick file also writes.** It holds five tools that change data: `create_assignment`, `update_assignment`, `grade_submission`, `enroll_user` and `send_message`. A token from an account without those permissions makes them fail; the read tools still work.

## What was verified and how

- **Built from Instructure's own OpenAPI document**, the source the pick file names: https://instructure.instructure.com/doc/openapi/canvas.openapi.yaml.
- **No live read was made this round.**

## Not verified

- **No live call.** Response shapes and permissions were not checked against a real Canvas instance.
- **Token rules.** The current default and maximum token lifetimes come from community search summaries, not a page I could read.

## Free test access

- **Canvas Lite:** a free sign-up at https://www.instructure.com/try-canvas (it replaced Free-for-Teacher), logged in at canvaslite.instructure.com. A teacher account can make a token for its own courses.
- **Self-hosted:** open-source Canvas, AGPLv3: https://github.com/instructure/canvas-lms

## Vendor documents the tools were cut from

- https://instructure.instructure.com/doc/openapi/canvas.openapi.yaml (version 1.0.0)
