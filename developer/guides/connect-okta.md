# How to connect Okta to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/okta.md`](https://github.com/iblai/ontology/blob/main/docs/systems/okta.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/okta.png" alt="Okta logo" width="56" height="56">

ibl.ai/ontology serves Okta as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Okta with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Okta tile picked under Systems, beside the HTTP API form it fills: name `okta`, a base URL of the shape `https://acme.okta.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/okta.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_users` | `GET /api/v1/users` | Finds users: q matches the start of a name or email; search takes an expression, e.g. profile.department eq "Finance" and status eq "ACTIVE". Page with the after cursor in the Link header. |
| `get_user` | `GET /api/v1/users/{id}` | Returns one user by ID or login: status, profile, last login and password change dates. |
| `list_user_groups` | `GET /api/v1/users/{id}/groups` | Lists the groups a user belongs to. |
| `list_user_apps` | `GET /api/v1/users/{id}/appLinks` | Lists the apps assigned to a user, as their dashboard shows them. |
| `list_user_factors` | `GET /api/v1/users/{userId}/factors` | Lists the sign-in factors a user has enrolled, e.g. Okta Verify, SMS, WebAuthn. |
| `list_groups` | `GET /api/v1/groups` | Finds groups; q matches the start of a name, search takes an expression, e.g. type eq "OKTA_GROUP". |
| `get_group` | `GET /api/v1/groups/{groupId}` | Returns one group. |
| `list_group_members` | `GET /api/v1/groups/{groupId}/users` | Lists a group’s members. |
| `list_apps` | `GET /api/v1/apps` | Lists the org’s applications; q matches an app’s name or label. |
| `list_app_users` | `GET /api/v1/apps/{appId}/users` | Lists the users assigned to an application. |
| `list_log_events` | `GET /api/v1/logs` | Reads the System Log, e.g. a user’s failed sign-ins: filter takes an expression such as actor.alternateId eq "dana@acme.com" and outcome.result eq "FAILURE"; since and until are ISO times. |
| `unlock_user` | `POST /api/v1/users/{id}/lifecycle/unlock` | Unlocks a user locked out by failed sign-ins, returning them to ACTIVE. |
| `reset_password` | `POST /api/v1/users/{id}/lifecycle/reset_password` | Starts a password reset; with sendEmail true Okta emails the user a reset link, otherwise the link comes back to hand over. |
| `add_user_to_group` | `PUT /api/v1/groups/{groupId}/users/{userId}` | Adds a user to a group, and so to the apps the group grants. |

In a deployment each tool's name starts with the system's, e.g. `okta_list_users`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `okta_list_users`

`GET /api/v1/users` · reads

Finds users: q matches the start of a name or email; search takes an expression, e.g. profile.department eq "Finance" and status eq "ACTIVE". Page with the after cursor in the Link header.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | Finds users who match the specified query. Use the `q` parameter for simple queries, such as a lookup of users by name when creating a people picker. The value of `q` is matched against `firstName`, `lastName`, or `email`. This performs a `startsWith` match, but this is an implementation detail and  |
| `search` | query | no | Searches for users with a supported filtering expression for most properties. Okta recommends this query parameter because it provides the largest range of search options and optimal performance. > **Note:** Using an overly complex or long search query can result in an error. This operation supports |
| `filter` | query | no | Filters users with a supported expression for a subset of properties. > **Note:** Returned users include those with the `DEPROVISIONED` status. This requires [URL encoding](https://developer.mozilla.org/en-US/docs/Glossary/Percent-encoding). For example, `filter=lastUpdated gt "2013-06-01T00:00:00.0 |
| `limit` | query | no | Specifies the number of results returned. Defaults to 10 if `q` is provided. You can use `limit` with `after` to define the cursor location in the data set and manage the user records per page. |
| `after` | query | no | The cursor to use for pagination. It is an opaque string that specifies your current location in the list and is obtained from the `Link` response header. See [Pagination](https://developer.okta.com/docs/api/#pagination) and [Link header](https://developer.okta.com/docs/api/#link-header). |
| `sortBy` | query | no | Specifies the field to sort by (for search queries only). This can be any single property, for example `sortBy=profile.lastName`. Users with the same value for the `sortBy` property are ordered by `id`. Use with `sortOrder` to control the order of results. |
| `sortOrder` | query | no | Specifies sort order: `asc` or `desc` (for search queries only). This parameter is ignored if `sortBy` isn't present. |

### `okta_get_user`

`GET /api/v1/users/{id}` · reads

Returns one user by ID or login: status, profile, last login and password change dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | An ID, login, or login shortname (as long as the shortname is unambiguous) of an existing Okta user |

### `okta_list_user_groups`

`GET /api/v1/users/{id}/groups` · reads

Lists the groups a user belongs to.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | An ID, login, or login shortname (as long as the shortname is unambiguous) of an existing Okta user |

### `okta_list_user_apps`

`GET /api/v1/users/{id}/appLinks` · reads

Lists the apps assigned to a user, as their dashboard shows them.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | An ID, login, or login shortname (as long as the shortname is unambiguous) of an existing Okta user |

### `okta_list_user_factors`

`GET /api/v1/users/{userId}/factors` · reads

Lists the sign-in factors a user has enrolled, e.g. Okta Verify, SMS, WebAuthn.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of an existing Okta user |

### `okta_list_groups`

`GET /api/v1/groups` · reads

Finds groups; q matches the start of a name, search takes an expression, e.g. type eq "OKTA_GROUP".

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | Finds a group that matches the `name` property. > **Note:** Paging and searching are currently mutually exclusive. You can't page a query. The default limit for a query is 300 results. Query is intended for an auto-complete picker use case where users refine their search string to constrain the resu |
| `search` | query | no | Searches for groups with a supported [filtering](https://developer.okta.com/docs/api/#filter) expression for all properties except for `_embedded`, `_links`, and `objectClass`. Okta recommends this query parameter because it provides the largest range of search options and optimal performance. This  |
| `limit` | query | no | Specifies the number of group results in a page. Okta recommends using a specific value other than the default or maximum. If your request times out, retry your request with a smaller `limit` and [page the results](https://developer.okta.com/docs/api/#pagination). The Okta default `Everyone` group i |
| `after` | query | no | Specifies the pagination cursor for the next page of groups. The `after` cursor should be treated as an opaque value and obtained through the next link relation. See [Pagination](https://developer.okta.com/docs/api/#pagination). |

### `okta_get_group`

`GET /api/v1/groups/{groupId}` · reads

Returns one group.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `groupId` | path | yes | The `id` of the group |

### `okta_list_group_members`

`GET /api/v1/groups/{groupId}/users` · reads

Lists a group’s members.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `groupId` | path | yes | The `id` of the group |
| `limit` | query | no | Specifies the number of user results in a page |
| `after` | query | no | The cursor to use for pagination. It is an opaque string that specifies your current location in the list and is obtained from the `Link` response header. See [Pagination](https://developer.okta.com/docs/api/#pagination) and [Link header](https://developer.okta.com/docs/api/#link-header). |

### `okta_list_apps`

`GET /api/v1/apps` · reads

Lists the org’s applications; q matches an app’s name or label.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | Searches for apps with `name` or `label` properties that starts with the `q` value using the `startsWith` operation |
| `filter` | query | no | Filters apps with a supported expression for a subset of properties. Filtering supports the following limited number of properties: `id`, `status`, `credentials.signing.kid`, `settings.slo.enabled`, or `name`. See [Filter](https://developer.okta.com/docs/api/#filter). |
| `limit` | query | no | Specifies the number of results per page |
| `after` | query | no | Specifies the pagination cursor for the next page of results. Treat this as an opaque value obtained through the `next` link relationship. |

### `okta_list_app_users`

`GET /api/v1/apps/{appId}/users` · reads

Lists the users assigned to an application.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `appId` | path | yes | Application ID |
| `q` | query | no | Specifies a filter for the list of application users returned based on their profile attributes. The value of `q` is matched against the beginning of the following profile attributes: `userName`, `firstName`, `lastName`, and `email`. This filter only supports the `startsWith` operation that matches  |
| `limit` | query | no | Specifies the number of objects to return per page. If there are multiple pages of results, the Link header contains a `next` link that you need to use as an opaque value (follow it, don't parse it). See Pagination. |
| `after` | query | no | Specifies the pagination cursor for the next page of results. Treat this as an opaque value obtained through the next link relationship. See Pagination. |

### `okta_list_log_events`

`GET /api/v1/logs` · reads

Reads the System Log, e.g. a user’s failed sign-ins: filter takes an expression such as actor.alternateId eq "dana@acme.com" and outcome.result eq "FAILURE"; since and until are ISO times.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `since` | query | no | Filters the lower time bound of the log events `published` property for bounded queries or persistence time for polling queries |
| `until` | query | no | Filters the upper time bound of the log events `published` property for bounded queries or persistence time for polling queries. |
| `filter` | query | no | Filter expression that filters the results. All operators except [ ] are supported. See [Filter](https://developer.okta.com/docs/api/#filter) and [Operators](https://developer.okta.com/docs/api/#operators). |
| `q` | query | no | Filters log events results by one or more case insensitive keywords. |
| `limit` | query | no | Sets the number of results that are returned in the response |
| `sortOrder` | query | no | The order of the returned events that are sorted by the `published` property |
| `after` | query | no | Retrieves the next page of results. Okta returns a link in the HTTP Header (`rel=next`) that includes the after query parameter |

### `okta_unlock_user`

`POST /api/v1/users/{id}/lifecycle/unlock` · writes: left unticked when the tile fills the form

Unlocks a user locked out by failed sign-ins, returning them to ACTIVE.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | An ID, login, or login shortname (as long as the shortname is unambiguous) of an existing Okta user |
| `body` | body | yes | The JSON body to send, as one object. |

### `okta_reset_password`

`POST /api/v1/users/{id}/lifecycle/reset_password` · writes: left unticked when the tile fills the form

Starts a password reset; with sendEmail true Okta emails the user a reset link, otherwise the link comes back to hand over.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | An ID, login, or login shortname (as long as the shortname is unambiguous) of an existing Okta user |
| `sendEmail` | query | no | — |
| `revokeSessions` | query | no | Revokes all user sessions, except for the current session, if set to `true` |
| `body` | body | yes | The JSON body to send, as one object. |

### `okta_add_user_to_group`

`PUT /api/v1/groups/{groupId}/users/{userId}` · writes: left unticked when the tile fills the form

Adds a user to a group, and so to the apps the group grants.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `groupId` | path | yes | The `id` of the group |
| `userId` | path | yes | ID of an existing Okta user |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: SSWS <key>`.

What to have ready: Your Okta org’s address and an API token from the Admin Console (Security, API, Tokens, Create token), made by an admin whose role covers what the tools read and change.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: SSWS `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `OKTA_API_KEY`; the stored definition keeps only `Authorization: SSWS ${OKTA_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `okta_list_users` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/okta/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"okta_list_users","arguments":{}}}'
```

The server makes `GET /api/v1/users` on Okta with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Okta's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Okta's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The Okta org address**, e.g. `https://acme.okta.com` (or a custom domain on the Okta org).
- **An API token**, made in the Admin Console like this:
  1. Security, API, then the Tokens tab.
  2. Click Create token and name it.
  3. Choose where calls may come from: any IP, or a network zone holding the host's addresses (blocklist zones cannot be used).
  4. Click Create token again and copy the value: it is shown once.
  - Sources: https://help.okta.com/oie/en-us/Content/topics/security/api.htm (read as a search summary) and https://developer.okta.com/docs/guides/create-an-api-token/main/
- **Which admin makes it matters.** The token carries the privileges of the admin who created it, and changes when theirs do; if that admin is deactivated the token is too. Okta suggests a dedicated service account. For these tools that account needs a role that reads users, groups, apps and the System Log (Read-only Administrator covers reads) plus, for the three writes, a role that may unlock users, reset passwords and manage group membership (e.g. Help Desk or Group Membership Administrator, scoped to the right groups).

## How sign-in works

- **A fixed header:** `Authorization: SSWS <token>`. Source: https://developer.okta.com/docs/guides/create-an-api-token/main/
- **No refresh, but it lapses.** A token expires 30 days after its last use; each call resets the clock, so a token unused for 30 days dies. The period cannot be changed. Same source.
- **Okta prefers OAuth.** It "strongly recommends" OAuth 2.0 service apps over SSWS tokens. Those use the client credentials grant with `private_key_jwt` client authentication (a JWT signed with the app's key), which the host does not do today; see the last section.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Okta** tile.
2. Enter the address, of the shape `https://acme.okta.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "okta",
    "baseUrl": "https://acme.okta.com",
    "key": "${OKTA_KEY}"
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

## Connect Okta to Claude, ChatGPT, Gemini, Copilot and Grok

Once Okta's tools are in a deployed server (here named `okta`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/okta/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `okta_list_users` and so on, only those in the toolsets the key reaches.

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

### How to connect Okta to Claude

#### Claude Code

```bash
claude mcp add --transport http okta https://ontology.school.edu/<platform>/okta/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"okta": {"type": "http", "url": "https://ontology.school.edu/<platform>/okta/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Okta` and the URL `https://ontology.school.edu/<platform>/okta/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "okta": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/okta/mcp",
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
      "content": "Which tools do you have from Okta?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/okta/mcp",
      "name": "okta",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "okta"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Okta to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Okta today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Okta?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "okta",
      "server_url": "https://ontology.school.edu/<platform>/okta/mcp",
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
[mcp_servers.okta]
url = "https://ontology.school.edu/<platform>/okta/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Okta to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "okta": {
      "httpUrl": "https://ontology.school.edu/<platform>/okta/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" okta https://ontology.school.edu/<platform>/okta/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Okta?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "okta",
      "url": "https://ontology.school.edu/<platform>/okta/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Okta that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Okta to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "okta": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/okta/mcp",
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
copilot mcp add --transport http okta https://ontology.school.edu/<platform>/okta/mcp \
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
    "okta": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/okta/mcp",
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
    "okta": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/okta/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Okta`, a description and the URL `https://ontology.school.edu/<platform>/okta/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Okta to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Okta?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/okta/mcp",
      "server_label": "okta",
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
    server_url="https://ontology.school.edu/<platform>/okta/mcp",
    server_label="okta",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http okta https://ontology.school.edu/<platform>/okta/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.okta]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Okta that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Okta to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "okta": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/okta/mcp",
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
    "okta": {
      "url": "https://ontology.school.edu/<platform>/okta/mcp",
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

- **Paging:** cursor-based through the `Link` header's `next` URL, whose `after` value the tools take; `limit` sets the page size, with per-endpoint maximums in Okta's document.
- **Two ways to find users.** `q` matches the start of first name, last name or email; `search` takes an expression (`profile.department eq "Finance"`) and is the recommended way. Okta's document describes both parameters.
- **Rate limits** are per endpoint bucket and per org, and tokens created in the Admin Console default to 50 percent of each bucket's limit (help page above). A limited call gets 429. Per-endpoint numbers are on the org's Rate Limit Dashboard; https://developer.okta.com/docs/reference/rl-global-mgmt/ points there and gives no per-endpoint figures.
- **`reset_password`** with `sendEmail=false` returns a one-time reset link in the response; with `true` Okta emails the user. A user on a federated or delegated-authentication password cannot be reset this way.

## What was verified and how

- **Every path and query parameter** comes from Okta's own OpenAPI document, https://raw.githubusercontent.com/okta/okta-management-openapi-spec/master/dist/current/management-minimal.yaml (version 2026.44.0, last changed 2026-11-03); `node scripts/library.mjs okta --check` passes.
- **Live call on 2026-12-26:** `GET https://acme.okta.com/api/v1/users` without a token answered 403 `E0000005 Invalid session`: the path exists and requires a credential. No data was read.
- **Token creation, header, expiry:** the Okta pages above.

## Not verified

- **No authenticated call**, so response shapes and the writes (`unlock_user`, `reset_password`, `add_user_to_group`) were not exercised.
- **Admin role names** for the least-privilege setup were not checked against Okta's role documentation.
- **Rate-limit headers** (`X-Rate-Limit-Limit`, `-Remaining`, `-Reset`) are Okta's usual ones but were not read on a page this round.

## Free test access

- **Okta Integrator Free Plan:** a free developer org, sign-up at https://developer.okta.com/signup/

## Host support needed

- Only for Okta's recommended OAuth service apps: the client credentials grant with `private_key_jwt` client authentication (a signed client assertion instead of a secret) and scopes such as `okta.users.read`, against `https://{org}/oauth2/v1/token`. The SSWS token fits the host's fixed header as it is.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/okta/okta-management-openapi-spec/master/dist/current/management-minimal.yaml (version 2026.44.0)
