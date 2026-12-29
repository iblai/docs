# How to connect Mailchimp to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/mailchimp.md`](https://github.com/iblai/ontology/blob/main/docs/systems/mailchimp.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/mailchimp.png" alt="Mailchimp logo" width="56" height="56">

ibl.ai/ontology serves Mailchimp as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Mailchimp with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Mailchimp tile picked under Systems, beside the HTTP API form it fills: name `mailchimp`, a base URL of the shape `https://us21.api.mailchimp.com/3.0`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/mailchimp.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `ping` | `GET /ping` | Checks that the key and data center work; answers with a health status only. |
| `list_audiences` | `GET /lists` | Lists the account’s audiences (lists) with their member counts and campaign defaults, 10 to a page or up to 1000 by count; offset skips. |
| `get_audience` | `GET /lists/{list_id}` | Returns one audience with its stats: members, unsubscribes, open and click rates. |
| `list_members` | `GET /lists/{list_id}/members` | Lists an audience’s contacts, 10 to a page or up to 1000 by count; status is subscribed, unsubscribed, cleaned, pending, transactional or archived; since_last_changed takes ISO 8601. |
| `get_member` | `GET /lists/{list_id}/members/{subscriber_hash}` | Returns one contact of an audience; subscriber_hash is the MD5 hash of the lowercase email address, the address itself, or the contact_id. |
| `list_member_activity` | `GET /lists/{list_id}/members/{subscriber_hash}/activity-feed` | Lists a contact’s recent activity, newest first: opens, clicks, bounces, sign-ups and more. |
| `list_member_tags` | `GET /lists/{list_id}/members/{subscriber_hash}/tags` | Lists the tags on one contact. |
| `search_members` | `GET /search-members` | Searches contacts by an email address or a first or last name across the account, or in one audience by list_id. |
| `list_segments` | `GET /lists/{list_id}/segments` | Lists an audience’s segments and tags, with their member counts. |
| `list_campaigns` | `GET /campaigns` | Lists campaigns, 10 to a page or up to 1000 by count; status is save, paused, schedule, sending or sent; since_send_time takes ISO 8601. |
| `get_campaign` | `GET /campaigns/{campaign_id}` | Returns one campaign: its audience, settings, send time and summary. |
| `search_campaigns` | `GET /search-campaigns` | Searches campaigns by a text query. |
| `list_reports` | `GET /reports` | Lists the reports of sent campaigns, with opens, clicks, bounces and unsubscribes. |
| `get_report` | `GET /reports/{campaign_id}` | Returns one sent campaign’s report: opens, clicks, bounces, unsubscribes, abuse reports and e-commerce revenue. |
| `list_email_activity` | `GET /reports/{campaign_id}/email-activity` | Lists what each recipient of a campaign did with it: opens, clicks and bounces, with times. |
| `list_automations` | `GET /automations` | Lists the account’s classic automations and their status. |

In a deployment each tool's name starts with the system's, e.g. `mailchimp_ping`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `mailchimp_ping`

`GET /ping` · reads

Checks that the key and data center work; answers with a health status only.

It takes no parameters.

### `mailchimp_list_audiences`

`GET /lists` · reads

Lists the account’s audiences (lists) with their member counts and campaign defaults, 10 to a page or up to 1000 by count; offset skips.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `email` | query | no | Restrict results to lists that include a specific subscriber's email address. |
| `sort_field` | query | no | Returns files sorted by the specified field. |
| `sort_dir` | query | no | Determines the order direction for sorted results. |
| `include_total_contacts` | query | no | Deprecated. Return the total_contacts field in the stats response, which contains an approximate count of subscribed, unsubscribed, and transactional contacts. For a complete audience contact count, use the /audiences endpoint instead. |

### `mailchimp_get_audience`

`GET /lists/{list_id}` · reads

Returns one audience with its stats: members, unsubscribes, open and click rates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `list_id` | path | yes | The unique ID for the list. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `include_total_contacts` | query | no | Deprecated. Return the total_contacts field in the stats response, which contains an approximate count of subscribed, unsubscribed, and transactional contacts. For a complete audience contact count, use the /audiences endpoint instead. |

### `mailchimp_list_members`

`GET /lists/{list_id}/members` · reads

Lists an audience’s contacts, 10 to a page or up to 1000 by count; status is subscribed, unsubscribed, cleaned, pending, transactional or archived; since_last_changed takes ISO 8601.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `list_id` | path | yes | The unique ID for the list. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `status` | query | no | The subscriber's status. |
| `since_last_changed` | query | no | Restrict results to subscribers whose information changed after the set timeframe. Uses ISO 8601 time format: 2015-10-21T15:41:36+00:00. |
| `before_last_changed` | query | no | Restrict results to subscribers whose information changed before the set timeframe. Uses ISO 8601 time format: 2015-10-21T15:41:36+00:00. |
| `vip_only` | query | no | A filter to return only the list's VIP members. Passing `true` will restrict results to VIP list members, passing `false` will return all list members. |
| `sort_field` | query | no | Returns files sorted by the specified field. |
| `sort_dir` | query | no | Determines the order direction for sorted results. |

### `mailchimp_get_member`

`GET /lists/{list_id}/members/{subscriber_hash}` · reads

Returns one contact of an audience; subscriber_hash is the MD5 hash of the lowercase email address, the address itself, or the contact_id.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `list_id` | path | yes | The unique ID for the list. |
| `subscriber_hash` | path | yes | The MD5 hash of the lowercase version of the list member's email address. This endpoint also accepts a list member's email address or contact_id. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |

### `mailchimp_list_member_activity`

`GET /lists/{list_id}/members/{subscriber_hash}/activity-feed` · reads

Lists a contact’s recent activity, newest first: opens, clicks, bounces, sign-ups and more.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `list_id` | path | yes | The unique ID for the list. |
| `subscriber_hash` | path | yes | The MD5 hash of the lowercase version of the list member's email address. This endpoint also accepts a list member's email address or contact_id. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `activity_filters` | query | no | A comma-separated list of activity filters that correspond to a set of activity types, e.g "?activity_filters=open,bounce,click". |

### `mailchimp_list_member_tags`

`GET /lists/{list_id}/members/{subscriber_hash}/tags` · reads

Lists the tags on one contact.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `list_id` | path | yes | The unique ID for the list. |
| `subscriber_hash` | path | yes | The MD5 hash of the lowercase version of the list member's email address. This endpoint also accepts a list member's email address or contact_id. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |

### `mailchimp_search_members`

`GET /search-members` · reads

Searches contacts by an email address or a first or last name across the account, or in one audience by list_id.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | The search query used to filter results. Query should be a valid email, or a string representing a contact's first or last name. |
| `list_id` | query | no | The unique id for the list. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |

### `mailchimp_list_segments`

`GET /lists/{list_id}/segments` · reads

Lists an audience’s segments and tags, with their member counts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `list_id` | path | yes | The unique ID for the list. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `type` | query | no | Limit results based on segment type. |

### `mailchimp_list_campaigns`

`GET /campaigns` · reads

Lists campaigns, 10 to a page or up to 1000 by count; status is save, paused, schedule, sending or sent; since_send_time takes ISO 8601.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `type` | query | no | The campaign type. |
| `status` | query | no | The status of the campaign. |
| `since_send_time` | query | no | Restrict the response to campaigns sent after the set time. Uses ISO 8601 time format: 2015-10-21T15:41:36+00:00. |
| `before_send_time` | query | no | Restrict the response to campaigns sent before the set time. Uses ISO 8601 time format: 2015-10-21T15:41:36+00:00. |
| `list_id` | query | no | The unique id for the list. |
| `sort_field` | query | no | Returns files sorted by the specified field. |
| `sort_dir` | query | no | Determines the order direction for sorted results. |

### `mailchimp_get_campaign`

`GET /campaigns/{campaign_id}` · reads

Returns one campaign: its audience, settings, send time and summary.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `campaign_id` | path | yes | The unique id for the campaign. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |

### `mailchimp_search_campaigns`

`GET /search-campaigns` · reads

Searches campaigns by a text query.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | The search query used to filter results. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |

### `mailchimp_list_reports`

`GET /reports` · reads

Lists the reports of sent campaigns, with opens, clicks, bounces and unsubscribes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `type` | query | no | The campaign type. |
| `since_send_time` | query | no | Restrict the response to campaigns sent after the set time. Uses ISO 8601 time format: 2015-10-21T15:41:36+00:00. |
| `before_send_time` | query | no | Restrict the response to campaigns sent before the set time. Uses ISO 8601 time format: 2015-10-21T15:41:36+00:00. |

### `mailchimp_get_report`

`GET /reports/{campaign_id}` · reads

Returns one sent campaign’s report: opens, clicks, bounces, unsubscribes, abuse reports and e-commerce revenue.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `campaign_id` | path | yes | The unique id for the campaign. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |

### `mailchimp_list_email_activity`

`GET /reports/{campaign_id}/email-activity` · reads

Lists what each recipient of a campaign did with it: opens, clicks and bounces, with times.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `campaign_id` | path | yes | The unique id for the campaign. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `since` | query | no | Restrict results to email activity events that occur after a specific time. Uses ISO 8601 time format: 2015-10-21T15:41:36+00:00. |

### `mailchimp_list_automations`

`GET /automations` · reads

Lists the account’s classic automations and their status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `count` | query | no | The number of records to return. Default value is 10. Maximum value is 1000 |
| `offset` | query | no | Used for [pagination](https://mailchimp.com/developer/marketing/docs/methods-parameters/#pagination), this is the number of records from a collection to skip. Default value is 0. |
| `fields` | query | no | A comma-separated list of fields to return. Reference parameters of sub-objects with dot notation. |
| `status` | query | no | Restrict the results to automations with the specified status. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A Marketing API key from Profile, Extras, API keys; its ending after the dash (us21) is your data center, which goes in the base address.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `MAILCHIMP_API_KEY`; the stored definition keeps only `Authorization: Bearer ${MAILCHIMP_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `mailchimp_ping` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/mailchimp/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"mailchimp_ping","arguments":{}}}'
```

The server makes `GET /ping` on Mailchimp with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Mailchimp's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Mailchimp's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A Mailchimp Marketing API key**, created in the Mailchimp account's profile under Extras, API keys. Mailchimp's guide: https://mailchimp.com/developer/marketing/guides/quick-start/
- **The base address with the account's data center**, the suffix of the key after the dash: a key ending in `-us21` uses `https://us21.api.mailchimp.com/3.0`.
- Mailchimp API keys have no read-only variant: a key can do anything the account can. The definition holds only reads, but the key itself is not limited. Create a key for this use alone, so it can be revoked without touching anything else.

## How sign-in works

- The key is sent as `Authorization: Bearer <key>`. Mailchimp's authentication docs accept either HTTP Basic (any username, the key as password) or a bearer token; the spec declares Basic. Source: https://mailchimp.com/developer/marketing/docs/fundamentals/#api-structure (read in a browser).

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Mailchimp** tile.
2. Enter the address, of the shape `https://us21.api.mailchimp.com/3.0` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "mailchimp",
    "baseUrl": "https://us21.api.mailchimp.com/3.0",
    "key": "${MAILCHIMP_KEY}"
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

## Connect Mailchimp to Claude, ChatGPT, Gemini, Copilot and Grok

Once Mailchimp's tools are in a deployed server (here named `mailchimp`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/mailchimp/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `mailchimp_ping` and so on, only those in the toolsets the key reaches.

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

### How to connect Mailchimp to Claude

#### Claude Code

```bash
claude mcp add --transport http mailchimp https://ontology.school.edu/<platform>/mailchimp/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"mailchimp": {"type": "http", "url": "https://ontology.school.edu/<platform>/mailchimp/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Mailchimp` and the URL `https://ontology.school.edu/<platform>/mailchimp/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "mailchimp": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/mailchimp/mcp",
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
      "content": "Which tools do you have from Mailchimp?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
      "name": "mailchimp",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "mailchimp"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Mailchimp to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Mailchimp today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Mailchimp?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "mailchimp",
      "server_url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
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
[mcp_servers.mailchimp]
url = "https://ontology.school.edu/<platform>/mailchimp/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Mailchimp to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "mailchimp": {
      "httpUrl": "https://ontology.school.edu/<platform>/mailchimp/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" mailchimp https://ontology.school.edu/<platform>/mailchimp/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Mailchimp?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "mailchimp",
      "url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Mailchimp that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Mailchimp to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "mailchimp": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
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
copilot mcp add --transport http mailchimp https://ontology.school.edu/<platform>/mailchimp/mcp \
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
    "mailchimp": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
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
    "mailchimp": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Mailchimp`, a description and the URL `https://ontology.school.edu/<platform>/mailchimp/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Mailchimp to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Mailchimp?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
      "server_label": "mailchimp",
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
    server_url="https://ontology.school.edu/<platform>/mailchimp/mcp",
    server_label="mailchimp",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http mailchimp https://ontology.school.edu/<platform>/mailchimp/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.mailchimp]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Mailchimp that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Mailchimp to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "mailchimp": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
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
    "mailchimp": {
      "url": "https://ontology.school.edu/<platform>/mailchimp/mcp",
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

- **Paging** is `count` (default 10, at most 1,000) and `offset`.
- **Members by hash.** `subscriber_hash` is the MD5 hash of the lowercase email address; the spec also accepts the address itself or the contact ID.
- **Member status** values are subscribed, unsubscribed, cleaned, pending, transactional and archived; campaign status values are save, paused, schedule, sending and sent (enums in the spec).
- **Automations** lists classic automations only; Customer Journeys are not in this endpoint.
- **Field selection.** `fields` and `exclude_fields` take dotted paths and keep answers small; lists of members are large without them.

## What was verified and how

- **All 16 operations, paths, parameters and enums** come from Mailchimp's own spec, https://raw.githubusercontent.com/mailchimp/mailchimp-client-lib-codegen/main/spec/marketing.json (version 3.0.91), filtered with the builder. `node scripts/library.mjs mailchimp --check` passes with 16 endpoints.
- **All 16 tools are GET.** None sends, schedules or changes a campaign, or adds, changes or removes a contact.
- **No live read was made.** No Mailchimp account or key was used.

## Not verified

- The exact menu path to the API keys page in the current Mailchimp interface.
- Mailchimp's rate limits: neither the spec nor the pages read state one, so no figure is given.

## Free test access

- Mailchimp's free plan includes API access: sign up at https://login.mailchimp.com/signup/. The sign-up flow itself was not opened, and the free plan's current limits were not checked.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/mailchimp/mailchimp-client-lib-codegen/main/spec/marketing.json (version 3.0.91)
