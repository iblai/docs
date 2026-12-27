# How to connect PagerDuty to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/pagerduty.md`](https://github.com/iblai/ontology/blob/main/docs/systems/pagerduty.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/pagerduty.png" alt="PagerDuty logo" width="56" height="56">

ibl.ai/ontology serves PagerDuty as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read PagerDuty with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The PagerDuty tile picked under Systems, beside the HTTP API form it fills: name `pagerduty`, base URL `https://api.pagerduty.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/pagerduty.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_incidents` | `GET /incidents` | Lists incidents created in a window: the last month by default, since and until for another (six months at most), date_range=all for every incident; incident_key finds one by its de-duplication key; sort_by e.g. created_at:desc. |
| `get_incident` | `GET /incidents/{id}` | Returns one incident: title, status, urgency, priority, service, escalation policy, assignees and when it was triggered, acknowledged or resolved. |
| `list_incident_alerts` | `GET /incidents/{id}/alerts` | Lists the alerts grouped into an incident, each with its status, severity and the event details that raised it. |
| `list_incident_log_entries` | `GET /incidents/{id}/log_entries` | Lists an incident's timeline: triggers, notifications, acknowledgements, escalations, reassignments, notes and resolution, each with who and when. |
| `list_incident_notes` | `GET /incidents/{id}/notes` | Lists the notes responders have added to an incident, with who wrote each and when. |
| `get_related_incidents` | `GET /incidents/{id}/related_incidents` | Returns the 20 most recent incidents related to this one that affect other responders and services (Event Intelligence package or Digital Operations plan only). |
| `get_past_incidents` | `GET /incidents/{id}/past_incidents` | Returns incidents of the past six months on the same service with similar metadata, five by default, each with a similarity score (Event Intelligence package or Digital Operations plan only). |
| `list_services` | `GET /services` | Lists services with their status, escalation policy and teams; query matches names. |
| `get_service` | `GET /services/{id}` | Returns one service: status, escalation policy, urgency rules, integrations and the time of its last incident. |
| `list_oncalls` | `GET /oncalls` | Lists the on-call entries overlapping since to until (now by default), each a user on an escalation policy level; earliest=true keeps only the earliest per policy, level and user, i.e. who is on call next. |
| `list_schedules` | `GET /schedules` | Lists on-call schedules; query matches names. |
| `get_schedule` | `GET /schedules/{id}` | Returns one schedule with its time zone, layers and users, and each layer's entries between since and until. |
| `list_schedule_users` | `GET /schedules/{id}/users` | Lists the users on call in a schedule between since and until. |
| `list_escalation_policies` | `GET /escalation_policies` | Lists escalation policies with their rules, targets and the services they cover; query matches names. |
| `list_users` | `GET /users` | Lists users with their role, email, time zone and teams; query matches names and emails. |
| `list_teams` | `GET /teams` | Lists teams; query matches names. |

In a deployment each tool's name starts with the system's, e.g. `pagerduty_list_incidents`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `pagerduty_list_incidents`

`GET /incidents` · reads

Lists incidents created in a window: the last month by default, since and until for another (six months at most), date_range=all for every incident; incident_key finds one by its de-duplication key; sort_by e.g. created_at:desc.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `since` | query | no | The start of the date range over which you want to search. Maximum range is 6 months and default is 1 month. |
| `until` | query | no | The end of the date range over which you want to search. Maximum range is 6 months and default is 1 month. |
| `date_range` | query | no | When set to all, the since and until parameters and defaults are ignored. |
| `incident_key` | query | no | Incident de-duplication key. Incidents with child alerts do not have an incident key; querying by incident key will return incidents whose alerts have alert_key matching the given incident key. |
| `sort_by` | query | no | Used to specify both the field you wish to sort the results on (incident_number/created_at/resolved_at/urgency), as well as the direction (asc/desc) of the results. The sort_by field and direction should be separated by a colon. A maximum of two fields can be included, separated by a comma. Sort dir |
| `time_zone` | query | no | Time zone used to render timestamps and to interpret `since/until` values before filtering. Rendering defaults to UTC if omitted. `since/until` default to the account's time zone if omitted. |
| `limit` | query | no | The number of results per page. Maximum of 100. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_get_incident`

`GET /incidents/{id}` · reads

Returns one incident: title, status, urgency, priority, service, escalation policy, assignees and when it was triggered, acknowledged or resolved.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the resource. |

### `pagerduty_list_incident_alerts`

`GET /incidents/{id}/alerts` · reads

Lists the alerts grouped into an incident, each with its status, severity and the event details that raised it.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the resource. |
| `alert_key` | query | no | Alert de-duplication key. |
| `sort_by` | query | no | Used to specify both the field you wish to sort the results on (created_at/resolved_at), as well as the direction (asc/desc) of the results. The sort_by field and direction should be separated by a colon. A maximum of two fields can be included, separated by a comma. Sort direction defaults to ascen |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_list_incident_log_entries`

`GET /incidents/{id}/log_entries` · reads

Lists an incident's timeline: triggers, notifications, acknowledgements, escalations, reassignments, notes and resolution, each with who and when.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the resource. |
| `since` | query | no | The start of the date range over which you want to search. |
| `until` | query | no | The end of the date range over which you want to search. |
| `is_overview` | query | no | If `true`, will return a subset of log entries that show only the most important changes to the incident. |
| `time_zone` | query | no | Time zone in which results will be rendered. This will default to the account time zone. |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_list_incident_notes`

`GET /incidents/{id}/notes` · reads

Lists the notes responders have added to an incident, with who wrote each and when.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the resource. |

### `pagerduty_get_related_incidents`

`GET /incidents/{id}/related_incidents` · reads

Returns the 20 most recent incidents related to this one that affect other responders and services (Event Intelligence package or Digital Operations plan only).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the resource. |

### `pagerduty_get_past_incidents`

`GET /incidents/{id}/past_incidents` · reads

Returns incidents of the past six months on the same service with similar metadata, five by default, each with a similarity score (Event Intelligence package or Digital Operations plan only).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the resource. |
| `limit` | query | no | The number of results to be returned in the response. |
| `total` | query | no | By default the `total` field in the response body is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated with the total number of Past Incidents. |

### `pagerduty_list_services`

`GET /services` · reads

Lists services with their status, escalation policy and teams; query matches names.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Filters the result, showing only the records whose name matches the query. |
| `name` | query | no | Filters the results, showing only services with the specified name. |
| `sort_by` | query | no | Used to specify the field you wish to sort the results on. |
| `time_zone` | query | no | Time zone in which results will be rendered. This will default to the account time zone. |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_get_service`

`GET /services/{id}` · reads

Returns one service: status, escalation policy, urgency rules, integrations and the time of its last incident.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the resource. |

### `pagerduty_list_oncalls`

`GET /oncalls` · reads

Lists the on-call entries overlapping since to until (now by default), each a user on an escalation policy level; earliest=true keeps only the earliest per policy, level and user, i.e. who is on call next.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `since` | query | no | The start of the time range over which you want to search. If an on-call period overlaps with the range, it will be included in the result. Defaults to current time. On-call shifts are limited to 90 days in the future. |
| `until` | query | no | The end of the time range over which you want to search. If an on-call period overlaps with the range, it will be included in the result. Defaults to current time. On-call shifts are limited to 90 days in the future, and the `until` time cannot be before the `since` time. |
| `earliest` | query | no | This will filter on-calls such that only the earliest on-call for each combination of escalation policy, escalation level, and user is returned. This is useful for determining when the "next" on-calls are for a given set of filters. |
| `time_zone` | query | no | Time zone in which results will be rendered. This will default to the account time zone. |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_list_schedules`

`GET /schedules` · reads

Lists on-call schedules; query matches names.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Filters the result, showing only the records whose name matches the query. |
| `time_zone` | query | no | Time zone in which results will be rendered. This will default to the current user's time zone and then the account's time zone. |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_get_schedule`

`GET /schedules/{id}` · reads

Returns one schedule with its time zone, layers and users, and each layer's entries between since and until.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the schedule. |
| `since` | query | no | The start of the date range over which you want to show schedule entries. Defaults to 2 weeks before until if an until is given. Optional parameter. When provided with include[] for schedule types, populates the rendered_schedule_entries fields in the response. |
| `until` | query | no | The end of the date range over which you want to show schedule entries. Defaults to 2 weeks after since if a since is given. Optional parameter. When provided with include[] for schedule types, populates the rendered_schedule_entries fields in the response. |
| `time_zone` | query | no | Time zone in which results will be rendered. This will default to the schedule's time zone. |

### `pagerduty_list_schedule_users`

`GET /schedules/{id}/users` · reads

Lists the users on call in a schedule between since and until.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the schedule. |
| `since` | query | no | The start of the date range over which you want to search. |
| `until` | query | no | The end of the date range over which you want to search. |

### `pagerduty_list_escalation_policies`

`GET /escalation_policies` · reads

Lists escalation policies with their rules, targets and the services they cover; query matches names.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Filters the result, showing only the records whose name matches the query. |
| `sort_by` | query | no | Used to specify the field you wish to sort the results on. |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_list_users`

`GET /users` · reads

Lists users with their role, email, time zone and teams; query matches names and emails.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Filters the result, showing only the records whose name matches the query. |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

### `pagerduty_list_teams`

`GET /teams` · reads

Lists teams; query matches names.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Filters the result, showing only the records whose name matches the query. |
| `limit` | query | no | The number of results per page. |
| `offset` | query | no | Offset to start pagination search results. |
| `total` | query | no | By default the `total` field in pagination responses is set to `null` to provide the fastest possible response times. Set `total` to `true` for this field to be populated. See our [Pagination Docs](https://developer.pagerduty.com/docs/rest-api-v2/pagination/) for more information. |

## How does the server sign in?

One fixed header on every call: `Authorization: Token token=<key>`.

What to have ready: A read-only general access REST API key, made by an account admin under Integrations > Developer Tools > API Access Keys with Read-only API Key ticked.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Token token=`: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `PAGERDUTY_API_KEY`; the stored definition keeps only `Authorization: Token token=${PAGERDUTY_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `pagerduty_list_incidents` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/pagerduty/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"pagerduty_list_incidents","arguments":{}}}'
```

The server makes `GET /incidents` on PagerDuty with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<PagerDuty's JSON answer, as text>"
      }
    ]
  }
}
```

The text is PagerDuty's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

A **read-only general access REST API key**. An account admin or the account owner goes to **Integrations > Developer Tools > API Access Keys**, clicks **Create New API Key**, enters a description, ticks **Read-only API Key** (which limits the key to GET calls), clicks **Create Key** and copies it at once: it is shown in full only once. Source: https://docs.pagerduty.com/account-admin/api-access-keys

A user API token (User Icon > My Profile > User Settings > API Access > Create API User Token) also works; it can do what that user can, with Advanced Permissions limiting it to the user's own permissions (same page).

## How sign-in works

One fixed header, which the host supports: `Authorization: Token token=<key>`. PagerDuty says the format must be followed exactly or the call answers 401. Source: https://docs.pagerduty.com/developer/authentication . Unauthenticated calls to `/incidents` and `/oncalls` answered 401 during testing.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **PagerDuty** tile.
2. Enter the address (`https://api.pagerduty.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "pagerduty",
    "key": "${PAGERDUTY_KEY}"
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

## Connect PagerDuty to Claude, ChatGPT, Gemini, Copilot and Grok

Once PagerDuty's tools are in a deployed server (here named `pagerduty`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/pagerduty/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `pagerduty_list_incidents` and so on, only those in the toolsets the key reaches.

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

### How to connect PagerDuty to Claude

#### Claude Code

```bash
claude mcp add --transport http pagerduty https://ontology.school.edu/<platform>/pagerduty/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"pagerduty": {"type": "http", "url": "https://ontology.school.edu/<platform>/pagerduty/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `PagerDuty` and the URL `https://ontology.school.edu/<platform>/pagerduty/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "pagerduty": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/pagerduty/mcp",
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
      "content": "Which tools do you have from PagerDuty?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
      "name": "pagerduty",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "pagerduty"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect PagerDuty to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect PagerDuty today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PagerDuty?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "pagerduty",
      "server_url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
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
[mcp_servers.pagerduty]
url = "https://ontology.school.edu/<platform>/pagerduty/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect PagerDuty to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "pagerduty": {
      "httpUrl": "https://ontology.school.edu/<platform>/pagerduty/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" pagerduty https://ontology.school.edu/<platform>/pagerduty/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PagerDuty?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "pagerduty",
      "url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting PagerDuty that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect PagerDuty to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "pagerduty": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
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
copilot mcp add --transport http pagerduty https://ontology.school.edu/<platform>/pagerduty/mcp \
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
    "pagerduty": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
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
    "pagerduty": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `PagerDuty`, a description and the URL `https://ontology.school.edu/<platform>/pagerduty/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect PagerDuty to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PagerDuty?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
      "server_label": "pagerduty",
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
    server_url="https://ontology.school.edu/<platform>/pagerduty/mcp",
    server_label="pagerduty",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http pagerduty https://ontology.school.edu/<platform>/pagerduty/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.pagerduty]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting PagerDuty that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect PagerDuty to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "pagerduty": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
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
    "pagerduty": {
      "url": "https://ontology.school.edu/<platform>/pagerduty/mcp",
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

- **Read-only by choice.** The definition has no writes. Adding a note (`POST /incidents/{id}/notes`) and acknowledging (`PUT /incidents/{id}`) both require a `From` header holding a PagerDuty user's email, marked required in the vendor's OpenAPI document; the host sends no such header, so those tools were left out (see "Host support needed").
- **Array filters are missing.** PagerDuty's filters by status, service, team, user and urgency are `statuses[]`, `service_ids[]`, `team_ids[]`, `user_ids[]`, `urgencies[]`, and `include[]` adds related objects. The host's parameter-name rule rejects `[]`, so the library's parser drops them and no tool takes them. `list_incidents` therefore cannot ask for only open incidents; it lists a time window (the last month by default, six months at most, `date_range=all` for all) and the agent reads `status` in the results.
- **Accept header.** The OpenAPI document marks `Accept: application/vnd.pagerduty+json;version=2` as required, as the versioning header; the authentication page does not say it is required and only shows it in an example. The host sends no such header; whether calls succeed without it was not tested with a key.
- **Paging.** `limit` and `offset`, with `more` in the answer telling whether records remain; `total` is null unless `total=true` is sent (OpenAPI `Pagination` schema and `total` parameter). Default and maximum page sizes are not stated in the document.
- **Add-ons.** `get_related_incidents` and `get_past_incidents` work only with the Event Intelligence package or Digital Operations plan (vendor OpenAPI descriptions).
- **Rate limits:** PagerDuty publishes them at https://docs.pagerduty.com/developer/rest-api-rate-limits (not read); `/oncalls` has its own operation-specific limits per the OpenAPI description.
- **Region:** the OpenAPI document names one server, https://api.pagerduty.com. EU-hosted accounts were not looked into.

## What was verified and how

- **Source:** all 16 tools are cut from the vendor's own OpenAPI 3 document, https://raw.githubusercontent.com/PagerDuty/api-schema/main/reference/REST/openapiv3.json (info.version 2.0.0). Each `says` was checked against that operation's description and parameter descriptions (e.g. since/until defaults, earliest, sort_by values).
- `node scripts/library.mjs pagerduty --check` passes.
- **Live:** no call with data was possible without a key. `GET https://api.pagerduty.com/incidents` and `/oncalls` answered 401 without credentials, confirming the host and that the paths require the key. 0 of 16 tools returned data.

## Not verified

- Every tool's response with a real key.
- Whether the API answers without the `Accept` versioning header.
- Whether PagerDuty accepts array filters without brackets (e.g. `statuses=triggered`); not tried.

## Free test access

PagerDuty offers a free trial and a free plan from https://www.pagerduty.com/sign-up/ ; their current terms, and whether the free plan includes REST API keys, were not checked.

## Host support needed

1. **Query names ending in `[]`** (`statuses[]`, `service_ids[]`, `team_ids[]`, `user_ids[]`, `urgencies[]`, `include[]`), repeated once per value. Without them incidents cannot be filtered to open ones or to a service.
2. **A second fixed header beside a header key** (today only OAuth carries one): `From: <user email>` for notes and acknowledgements, and optionally `Accept: application/vnd.pagerduty+json;version=2`.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/PagerDuty/api-schema/main/reference/REST/openapiv3.json (version 2.0.0)
