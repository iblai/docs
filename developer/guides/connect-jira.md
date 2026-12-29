# How to connect Jira Cloud to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/jira.md`](https://github.com/iblai/ontology/blob/main/docs/systems/jira.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/jira.png" alt="Jira Cloud logo" width="56" height="56">

ibl.ai/ontology serves Jira Cloud as 18 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Jira Cloud with the credentials you gave the server, which stay on it.

**How it was checked:** Live, partly: some tools were called against a live system and answered; the others stand on the vendor's documents. Details under [What was verified and how](#what-was-verified-and-how).

![The Jira Cloud tile picked under Systems, beside the HTTP API form it fills: name `jira`, a base URL of the shape `https://acme.atlassian.net`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/jira.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_issues` | `GET /rest/api/3/search/jql` | Searches issues with JQL, e.g. project = OPS AND status != Done ORDER BY updated DESC. Only the issue IDs come back unless fields names more, e.g. summary,status,assignee,priority,updated; page with nextPageToken. |
| `get_issue` | `GET /rest/api/3/issue/{issueIdOrKey}` | Returns one issue by its key (OPS-123) or ID, with its fields. |
| `list_comments` | `GET /rest/api/3/issue/{issueIdOrKey}/comment` | Lists an issue’s comments, oldest first unless orderBy is -created. |
| `get_changelog` | `GET /rest/api/3/issue/{issueIdOrKey}/changelog` | Lists an issue’s change history: who changed which field, when, from what to what. |
| `list_transitions` | `GET /rest/api/3/issue/{issueIdOrKey}/transitions` | Lists the workflow transitions an issue can take now, with each one’s ID, for transition_issue. |
| `list_worklogs` | `GET /rest/api/3/issue/{issueIdOrKey}/worklog` | Lists the time logged against an issue. |
| `search_projects` | `GET /rest/api/3/project/search` | Lists the projects the account can see, filtered by a word in the name or key. |
| `get_project` | `GET /rest/api/3/project/{projectIdOrKey}` | Returns one project, with its lead and issue types. |
| `list_project_statuses` | `GET /rest/api/3/project/{projectIdOrKey}/statuses` | Lists a project’s statuses, grouped by issue type. |
| `list_issue_types` | `GET /rest/api/3/issue/createmeta/{projectIdOrKey}/issuetypes` | Lists the issue types that can be created in a project, with each one’s ID. |
| `get_create_fields` | `GET /rest/api/3/issue/createmeta/{projectIdOrKey}/issuetypes/{issueTypeId}` | Lists the fields an issue of one type takes when it is created in a project, required ones marked. |
| `find_users` | `GET /rest/api/3/user/search` | Finds users by name or email; each one’s accountId is what assignee and mentions take. |
| `get_myself` | `GET /rest/api/3/myself` | Returns the user this token acts as. |
| `create_issue` | `POST /rest/api/3/issue` | Creates an issue. Body: {"fields": {"project": {"key"}, "issuetype": {"id"}, "summary", "description" (Atlassian Document Format), "assignee": {"accountId"}, "priority": {"name"}}}. |
| `edit_issue` | `PUT /rest/api/3/issue/{issueIdOrKey}` | Changes an issue’s fields. Body: {"fields": {"summary", "priority": {"name"}, …}}; returns nothing on success. |
| `add_comment` | `POST /rest/api/3/issue/{issueIdOrKey}/comment` | Adds a comment. Body: {"body": {"type": "doc", "version": 1, "content": [{"type": "paragraph", "content": [{"type": "text", "text": "…"}]}]}}. |
| `transition_issue` | `POST /rest/api/3/issue/{issueIdOrKey}/transitions` | Moves an issue through its workflow, e.g. to Done. Body: {"transition": {"id"}}, the ID from list_transitions. |
| `assign_issue` | `PUT /rest/api/3/issue/{issueIdOrKey}/assignee` | Assigns an issue. Body: {"accountId"}; null unassigns it. |

In a deployment each tool's name starts with the system's, e.g. `jira_search_issues`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `jira_search_issues`

`GET /rest/api/3/search/jql` · reads

Searches issues with JQL, e.g. project = OPS AND status != Done ORDER BY updated DESC. Only the issue IDs come back unless fields names more, e.g. summary,status,assignee,priority,updated; page with nextPageToken.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `jql` | query | no | A [JQL](https://confluence.atlassian.com/x/egORLQ) expression. For performance reasons, this parameter requires a bounded query. A bounded query is a query with a search restriction. * Example of an unbounded query: `order by key desc`. * Example of a bounded query: `assignee = currentUser() order b |
| `fields` | query | no | A list of fields to return for each issue, use it to retrieve a subset of fields. This parameter accepts a comma-separated list. Expand options include: * `*all` Returns all fields. * `*navigable` Returns navigable fields. * `id` Returns only issue IDs. * Any issue field, prefixed with a minus to ex |
| `maxResults` | query | no | The maximum number of items to return per page. To manage page size, API may return fewer items per page where a large number of fields or properties are requested. The greatest number of items returned per page is achieved when requesting `id` or `key` only. It returns max 5000 issues. |
| `nextPageToken` | query | no | The token for a page to fetch that is not the first page. The first page has a `nextPageToken` of `null`. Use the `nextPageToken` to fetch the next page of issues. Note: The `nextPageToken` field is **not included** in the response for the last page, indicating there is no next page. |
| `expand` | query | no | Use expand to include additional information about issues in the response. Note that, unlike the majority of instances where `expand` is specified, `expand` is defined as a comma-delimited string of values. The expand options are: * `renderedFields` Returns field values rendered in HTM |

### `jira_get_issue`

`GET /rest/api/3/issue/{issueIdOrKey}` · reads

Returns one issue by its key (OPS-123) or ID, with its fields.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |
| `fields` | query | no | A list of fields to return for the issue. This parameter accepts a comma-separated list. Use it to retrieve a subset of fields. Allowed values: * `*all` Returns all fields. * `*navigable` Returns navigable fields. * Any issue field, prefixed with a minus to exclude. Examples: * `summary,comment` Ret |
| `expand` | query | no | Use expand to include additional information about the issues in the response. This parameter accepts a comma-separated list. Expand options include: * `renderedFields` Returns field values rendered in HTML format. * `names` Returns the display name of each field. * `schema` Returns th |

### `jira_list_comments`

`GET /rest/api/3/issue/{issueIdOrKey}/comment` · reads

Lists an issue’s comments, oldest first unless orderBy is -created.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |
| `startAt` | query | no | The index of the first item to return in a page of results (page offset). |
| `maxResults` | query | no | The maximum number of items to return per page. |
| `orderBy` | query | no | Order the results by a field. Accepts *created* to sort comments by their created date. |

### `jira_get_changelog`

`GET /rest/api/3/issue/{issueIdOrKey}/changelog` · reads

Lists an issue’s change history: who changed which field, when, from what to what.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |
| `startAt` | query | no | The index of the first item to return in a page of results (page offset). |
| `maxResults` | query | no | The maximum number of items to return per page. |

### `jira_list_transitions`

`GET /rest/api/3/issue/{issueIdOrKey}/transitions` · reads

Lists the workflow transitions an issue can take now, with each one’s ID, for transition_issue.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |

### `jira_list_worklogs`

`GET /rest/api/3/issue/{issueIdOrKey}/worklog` · reads

Lists the time logged against an issue.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |
| `startAt` | query | no | The index of the first item to return in a page of results (page offset). |
| `maxResults` | query | no | The maximum number of items to return per page. |
| `startedAfter` | query | no | The worklog start date and time, as a UNIX timestamp in milliseconds, after which worklogs are returned. |
| `startedBefore` | query | no | The worklog start date and time, as a UNIX timestamp in milliseconds, before which worklogs are returned. |

### `jira_search_projects`

`GET /rest/api/3/project/search` · reads

Lists the projects the account can see, filtered by a word in the name or key.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Filter the results using a literal string. Projects with a matching `key` or `name` are returned (case insensitive). |
| `keys` | query | no | The project keys to filter the results by. To include multiple keys, provide an ampersand-separated list. For example, `keys=PA&keys=PB`. Up to 50 project keys can be provided. |
| `startAt` | query | no | The index of the first item to return in a page of results (page offset). |
| `maxResults` | query | no | The maximum number of items to return per page. Must be less than or equal to 100. If a value greater than 100 is provided, the `maxResults` parameter will default to 100. |
| `orderBy` | query | no | Order the results by a field. * `category` Sorts by project category. A complete list of category IDs is found using Get all project categories. * `issueCount` Sorts by the total number of issues in each project. * `key` Sorts by project key. * `la |

### `jira_get_project`

`GET /rest/api/3/project/{projectIdOrKey}` · reads

Returns one project, with its lead and issue types.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectIdOrKey` | path | yes | The project ID or project key (case sensitive). |
| `expand` | query | no | Use expand to include additional information in the response. This parameter accepts a comma-separated list. Note that the project description, issue types, and project lead are included in all responses by default. Expand options include: * `description` The project description. * `is |

### `jira_list_project_statuses`

`GET /rest/api/3/project/{projectIdOrKey}/statuses` · reads

Lists a project’s statuses, grouped by issue type.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectIdOrKey` | path | yes | The project ID or project key (case sensitive). |

### `jira_list_issue_types`

`GET /rest/api/3/issue/createmeta/{projectIdOrKey}/issuetypes` · reads

Lists the issue types that can be created in a project, with each one’s ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectIdOrKey` | path | yes | The ID or key of the project. |
| `startAt` | query | no | The index of the first item to return in a page of results (page offset). |
| `maxResults` | query | no | The maximum number of items to return per page. |

### `jira_get_create_fields`

`GET /rest/api/3/issue/createmeta/{projectIdOrKey}/issuetypes/{issueTypeId}` · reads

Lists the fields an issue of one type takes when it is created in a project, required ones marked.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `projectIdOrKey` | path | yes | The ID or key of the project. |
| `issueTypeId` | path | yes | The issuetype ID. |
| `startAt` | query | no | The index of the first item to return in a page of results (page offset). |
| `maxResults` | query | no | The maximum number of items to return per page. |

### `jira_find_users`

`GET /rest/api/3/user/search` · reads

Finds users by name or email; each one’s accountId is what assignee and mentions take.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | A query string that is matched against user attributes ( `displayName`, and `emailAddress`) to find relevant users. The string can match the prefix of the attribute's value. For example, *query=john* matches a user with a `displayName` of *John Smith* and a user with an `emailAddress` of *johnson@ex |
| `accountId` | query | no | A query string that is matched exactly against a user `accountId`. Required, unless `query` or `property` is specified. |
| `startAt` | query | no | The index of the first item to return in a page of filtered results (page offset). |
| `maxResults` | query | no | The maximum number of items to return per page. |

### `jira_get_myself`

`GET /rest/api/3/myself` · reads

Returns the user this token acts as.

It takes no parameters.

### `jira_create_issue`

`POST /rest/api/3/issue` · writes: left unticked when the tile fills the form

Creates an issue. Body: {"fields": {"project": {"key"}, "issuetype": {"id"}, "summary", "description" (Atlassian Document Format), "assignee": {"accountId"}, "priority": {"name"}}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `jira_edit_issue`

`PUT /rest/api/3/issue/{issueIdOrKey}` · writes: left unticked when the tile fills the form

Changes an issue’s fields. Body: {"fields": {"summary", "priority": {"name"}, …}}; returns nothing on success.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |
| `notifyUsers` | query | no | Whether a notification email about the issue update is sent to all watchers. To disable the notification, administer Jira or administer project permissions are required. If the user doesn't have the necessary permission the request is ignored. |
| `body` | body | yes | The JSON body to send, as one object. |

### `jira_add_comment`

`POST /rest/api/3/issue/{issueIdOrKey}/comment` · writes: left unticked when the tile fills the form

Adds a comment. Body: {"body": {"type": "doc", "version": 1, "content": [{"type": "paragraph", "content": [{"type": "text", "text": "…"}]}]}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |
| `body` | body | yes | The JSON body to send, as one object. |

### `jira_transition_issue`

`POST /rest/api/3/issue/{issueIdOrKey}/transitions` · writes: left unticked when the tile fills the form

Moves an issue through its workflow, e.g. to Done. Body: {"transition": {"id"}}, the ID from list_transitions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue. |
| `body` | body | yes | The JSON body to send, as one object. |

### `jira_assign_issue`

`PUT /rest/api/3/issue/{issueIdOrKey}/assignee` · writes: left unticked when the tile fills the form

Assigns an issue. Body: {"accountId"}; null unassigns it.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `issueIdOrKey` | path | yes | The ID or key of the issue to be assigned. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: Your site’s address and an API token from id.atlassian.com (Security, Create and manage API tokens) for an integration account, given as the Base64 of email:token.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `JIRA_API_KEY`; the stored definition keeps only `Authorization: Basic ${JIRA_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `jira_search_issues` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/jira/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"jira_search_issues","arguments":{}}}'
```

The server makes `GET /rest/api/3/search/jql` on Jira Cloud with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Jira Cloud's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Jira Cloud's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The site address**, e.g. `https://acme.atlassian.net`.
- **An API token for an integration account**, made like this:
  1. Sign in as the account the agent will act as, at https://id.atlassian.com/manage-profile/security/api-tokens.
  2. Click "Create API token" (unscoped). Name it and pick an expiry date: 1 to 365 days, one year at most.
  3. Click "Create" and copy the token at once: Atlassian does not show it again.
  - Source: https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/
- **The credential the host stores** is the Base64 of `email:token`, e.g. `printf 'bot@acme.com:TOKEN' | base64`. The host sends it after `Authorization: Basic `.
- **Which account matters.** The token carries that user's Jira permissions. A dedicated integration user with browse rights on the projects the agent needs, and create/comment/transition rights where it writes, is the intended case. It uses a Jira licence seat.
- **Scoped tokens** ("Create API token with scopes") are Atlassian's recommendation, but they are only accepted on the gateway `https://api.atlassian.com/ex/jira/{cloudId}`, not on the site address. To use one, the base URL becomes that gateway address (same paths after it). Same source.

## How sign-in works

- **A fixed header:** `Authorization: Basic base64(email:api_token)`. Source: https://developer.atlassian.com/cloud/jira/platform/basic-auth-for-rest-apis/
- **No refresh.** The token lasts until its expiry date (one year at most) or until it is revoked; plan a renewal.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Jira Cloud** tile.
2. Enter the address, of the shape `https://acme.atlassian.net` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "jira",
    "baseUrl": "https://acme.atlassian.net",
    "key": "${JIRA_KEY}"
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

## Connect Jira Cloud to Claude, ChatGPT, Gemini, Copilot and Grok

Once Jira Cloud's tools are in a deployed server (here named `jira`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/jira/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `jira_search_issues` and so on, only those in the toolsets the key reaches.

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

### How to connect Jira Cloud to Claude

#### Claude Code

```bash
claude mcp add --transport http jira https://ontology.school.edu/<platform>/jira/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"jira": {"type": "http", "url": "https://ontology.school.edu/<platform>/jira/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Jira Cloud` and the URL `https://ontology.school.edu/<platform>/jira/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "jira": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/jira/mcp",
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
      "content": "Which tools do you have from Jira Cloud?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/jira/mcp",
      "name": "jira",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "jira"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Jira Cloud to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Jira Cloud today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Jira Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "jira",
      "server_url": "https://ontology.school.edu/<platform>/jira/mcp",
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
[mcp_servers.jira]
url = "https://ontology.school.edu/<platform>/jira/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Jira Cloud to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "jira": {
      "httpUrl": "https://ontology.school.edu/<platform>/jira/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" jira https://ontology.school.edu/<platform>/jira/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Jira Cloud?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "jira",
      "url": "https://ontology.school.edu/<platform>/jira/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Jira Cloud that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Jira Cloud to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "jira": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/jira/mcp",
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
copilot mcp add --transport http jira https://ontology.school.edu/<platform>/jira/mcp \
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
    "jira": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/jira/mcp",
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
    "jira": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/jira/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Jira Cloud`, a description and the URL `https://ontology.school.edu/<platform>/jira/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Jira Cloud to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Jira Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/jira/mcp",
      "server_label": "jira",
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
    server_url="https://ontology.school.edu/<platform>/jira/mcp",
    server_label="jira",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http jira https://ontology.school.edu/<platform>/jira/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.jira]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Jira Cloud that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Jira Cloud to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "jira": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/jira/mcp",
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
    "jira": {
      "url": "https://ontology.school.edu/<platform>/jira/mcp",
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

- **Search moved.** `GET /rest/api/3/search` is marked "Currently being removed" in Atlassian's document; the tool uses `GET /rest/api/3/search/jql`. It pages with `nextPageToken` and `isLast`, not `startAt`, and returns only issue IDs unless `fields` is given (confirmed live, below).
- **Rich text is ADF.** Descriptions and comment bodies in API v3 are Atlassian Document Format JSON, not plain text or Markdown; the `add_comment` description shows the smallest valid body.
- **People are accountIds.** Assignee, reporter and mentions take an `accountId` (from `find_users`), never a username or email.
- **Other lists** page with `startAt` and `maxResults`.
- **Rate limits:** Atlassian's points-based hourly quotas (enforced from 2026-03-02) apply to Forge, Connect and OAuth apps; API-token traffic is "not covered" and stays under the burst limits. A limited request gets 429 with `Retry-After`. Source: https://developer.atlassian.com/cloud/jira/platform/rate-limiting/
- **Transitions are per workflow.** `transition_issue` needs an ID from `list_transitions` for that issue; names like "Done" are not accepted.

## What was verified and how

- **Every path and query parameter** comes from Atlassian's own OpenAPI document, https://developer.atlassian.com/cloud/jira/platform/swagger-v3.v3.json, and `node scripts/library.mjs jira --check` passes against it.
- **Live, unauthenticated reads** against a public Jira Cloud site (hibernate.atlassian.net, which allows anonymous browsing), on 2026-12-26:
  - 200 with data: `search_issues` (without `fields` it returned only `{"id"}` per issue plus `nextPageToken`), `get_issue`, `list_comments`, `get_changelog`, `list_transitions` (empty for an anonymous user), `list_worklogs`, `search_projects`, `get_project`, `list_project_statuses`, `find_users` (empty list anonymously).
  - `list_issue_types` answered 404 "You cannot create issues in this project": the path exists, an anonymous user lacks create permission.
  - `get_myself` answered 401 "Client must be authenticated", as expected without a token.
- **Token steps, expiry and the scoped-token gateway rule:** the Atlassian support page above, read on 2026-12-26.

## Not verified

- **No authenticated call** was made, so `get_create_fields` and all five writes (`create_issue`, `edit_issue`, `add_comment`, `transition_issue`, `assign_issue`) were not exercised.
- **Scoped tokens through the gateway** were not tried.

## Free test access

- **Jira Free plan:** up to 10 users, https://www.atlassian.com/software/jira/free
- **Atlassian developer site:** a free cloud instance for building integrations, https://go.atlassian.com/cloud-dev (redirects to the sign-up with `developer=true`).

## Host support needed

- None strictly: the fixed header fits. The customer must Base64-encode `email:token` themselves; a host field that takes email and token separately and builds the Basic header would remove that step.

## Vendor documents the tools were cut from

- https://developer.atlassian.com/cloud/jira/platform/swagger-v3.v3.json (version 1001.0.0-SNAPSHOT-b645a4b125af27868e93be51f0205cb9f3c1026d)
