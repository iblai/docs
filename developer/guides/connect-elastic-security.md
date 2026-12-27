# How to connect Elastic Security to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/elastic-security.md`](https://github.com/iblai/ontology/blob/main/docs/systems/elastic-security.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/elastic-security.png" alt="Elastic Security logo" width="56" height="56">

ibl.ai/ontology serves Elastic Security as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Elastic Security with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Elastic Security tile picked under Systems, beside the HTTP API form it fills: name `elastic-security`, a base URL of the shape `https://my-deployment.kb.us-east-1.aws.elastic.cloud`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/elastic-security.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_alerts` | `POST /api/detection_engine/signals/search` | Finds or aggregates detection alerts with an Elasticsearch query; it changes nothing. Body: {"query": {"bool": {"filter": [{"match_phrase": {"kibana.alert.workflow_status": "open"}}, {"range": {"@timestamp": {"gte": "now-24h"}}}]}}, "size": 50, "sort": [{"@timestamp": "desc"}], "aggs"}. |
| `find_rules` | `GET /api/detection_engine/rules/_find` | Lists detection rules, 20 a page by default; filter with alert.attributes.<field>:<value> on name, enabled, tags, createdBy, interval or updatedBy, e.g. alert.attributes.enabled: true. |
| `get_rule` | `GET /api/detection_engine/rules` | Returns one detection rule by its object id or its rule_id: query, type, severity, risk score, schedule, MITRE threat mapping, actions and execution status. |
| `list_rule_tags` | `GET /api/detection_engine/tags` | Lists every tag used on detection rules. |
| `find_cases` | `GET /api/cases/_find` | Searches cases by text, status (open, in-progress, closed), severity, tags, assignees, reporters and date, newest first by default; owner=securitySolution keeps Security's cases. |
| `get_case` | `GET /api/cases/{caseId}` | Returns one case: title, description, status, severity, assignees, tags, connector, and comment and alert counts. |
| `list_case_alerts` | `GET /api/cases/{caseId}/alerts` | Lists the alerts attached to a case, each with its ID, index and when it was attached. |
| `list_case_comments` | `GET /api/cases/{caseId}/comments/_find` | Lists a case's comments, a page at a time. |
| `list_case_activity` | `GET /api/cases/{caseId}/user_actions/_find` | Lists a case's activity: comments, status, severity, assignee, tag and connector changes and pushes, each with who and when; types narrows it, e.g. status. |
| `find_cases_for_alert` | `GET /api/cases/alerts/{alertId}` | Lists the cases an alert is attached to, by the alert's _id. |
| `find_exception_lists` | `GET /api/exception_lists/_find` | Lists exception lists (detection rule and endpoint exceptions) with their type and description; namespace_type single, agnostic or both. |
| `find_exception_list_items` | `GET /api/exception_lists/items/_find` | Lists the items of an exception list, given its list_id: each item's conditions (entries), OS types, comments and expiry. |
| `list_endpoints` | `GET /api/endpoint/metadata` | Lists hosts running Elastic Defend with their OS, IPs, agent health, policy and last check-in; hostStatuses is required (healthy, offline, updating, inactive or unenrolled), and kuery filters with KQL, e.g. united.endpoint.host.os.name : 'Windows'. |
| `add_case_comment` | `POST /api/cases/{caseId}/comments` | Adds a comment to a case. Body: {"type": "user", "comment": "Checked the host; no further activity.", "owner": "securitySolution"}. |

In a deployment each tool's name starts with the system's, e.g. `elastic_security_search_alerts`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `elastic_security_search_alerts`

`POST /api/detection_engine/signals/search` · reads (a question sent as a POST, ticked as a read)

Finds or aggregates detection alerts with an Elasticsearch query; it changes nothing. Body: {"query": {"bool": {"filter": [{"match_phrase": {"kibana.alert.workflow_status": "open"}}, {"range": {"@timestamp": {"gte": "now-24h"}}}]}}, "size": 50, "sort": [{"@timestamp": "desc"}], "aggs"}.

Sent on every call: `kbn-xsrf: true`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `elastic_security_find_rules`

`GET /api/detection_engine/rules/_find` · reads

Lists detection rules, 20 a page by default; filter with alert.attributes.<field>:<value> on name, enabled, tags, createdBy, interval or updatedBy, e.g. alert.attributes.enabled: true.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `filter` | query | no | Search query Filters the returned results according to the value of the specified field, using the alert.attributes.<field name>:<field value> syntax, where <field name> can be: - name - enabled - tags - createdBy - interval - updatedBy > info > Even though the JSON rule object uses created_by and u |
| `sort_field` | query | no | Field to sort by |
| `sort_order` | query | no | Sort order |
| `page` | query | no | Page number |
| `per_page` | query | no | Rules per page |

### `elastic_security_get_rule`

`GET /api/detection_engine/rules` · reads

Returns one detection rule by its object id or its rule_id: query, type, severity, risk score, schedule, MITRE threat mapping, actions and execution status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | The rule's `id` value. |
| `rule_id` | query | no | The rule's `rule_id` value. |

### `elastic_security_list_rule_tags`

`GET /api/detection_engine/tags` · reads

Lists every tag used on detection rules.

It takes no parameters.

### `elastic_security_find_cases`

`GET /api/cases/_find` · reads

Searches cases by text, status (open, in-progress, closed), severity, tags, assignees, reporters and date, newest first by default; owner=securitySolution keeps Security's cases.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search` | query | no | An Elasticsearch simple_query_string query that filters the objects in the response. |
| `status` | query | no | Filters the returned cases by state. |
| `severity` | query | no | The severity of the case. |
| `tags` | query | no | Filters the returned cases by tags. |
| `assignees` | query | no | Filters the returned cases by assignees. Valid values are `none` or unique identifiers for the user profiles. These identifiers can be found by using the suggest user profile API. |
| `reporters` | query | no | Filters the returned cases by the user name of the reporter. |
| `owner` | query | no | A filter to limit the response to a specific set of applications. If this parameter is omitted, the response contains information about all the cases that the user has access to read. |
| `from` | query | no | Returns only cases that were created after a specific date. The date must be specified as a KQL data range or date match expression. |
| `to` | query | no | Returns only cases that were created before a specific date. The date must be specified as a KQL data range or date match expression. |
| `sortField` | query | no | Determines which field is used to sort the results. |
| `sortOrder` | query | no | Determines the sort order. |
| `page` | query | no | The page number to return. |
| `perPage` | query | no | The number of items to return. Limited to 100 items. |

### `elastic_security_get_case`

`GET /api/cases/{caseId}` · reads

Returns one case: title, description, status, severity, assignees, tags, connector, and comment and alert counts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `caseId` | path | yes | The identifier for the case. To retrieve case IDs, use the search cases (`_find)` API. All non-ASCII characters must be URL encoded. |

### `elastic_security_list_case_alerts`

`GET /api/cases/{caseId}/alerts` · reads

Lists the alerts attached to a case, each with its ID, index and when it was attached.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `caseId` | path | yes | The identifier for the case. To retrieve case IDs, use the search cases (`_find)` API. All non-ASCII characters must be URL encoded. |

### `elastic_security_list_case_comments`

`GET /api/cases/{caseId}/comments/_find` · reads

Lists a case's comments, a page at a time.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `caseId` | path | yes | The identifier for the case. To retrieve case IDs, use the search cases (`_find)` API. All non-ASCII characters must be URL encoded. |
| `page` | query | no | The page number to return. |
| `perPage` | query | no | The number of items to return. Limited to 100 items. |
| `sortOrder` | query | no | Determines the sort order. |

### `elastic_security_list_case_activity`

`GET /api/cases/{caseId}/user_actions/_find` · reads

Lists a case's activity: comments, status, severity, assignee, tag and connector changes and pushes, each with who and when; types narrows it, e.g. status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `caseId` | path | yes | The identifier for the case. To retrieve case IDs, use the search cases (`_find)` API. All non-ASCII characters must be URL encoded. |
| `types` | query | no | Determines the types of user actions to return. |
| `page` | query | no | The page number to return. |
| `perPage` | query | no | The number of items to return. Limited to 100 items. |
| `sortOrder` | query | no | Determines the sort order. |

### `elastic_security_find_cases_for_alert`

`GET /api/cases/alerts/{alertId}` · reads

Lists the cases an alert is attached to, by the alert's _id.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `alertId` | path | yes | An identifier for the alert. |
| `owner` | query | no | A filter to limit the response to a specific set of applications. If this parameter is omitted, the response contains information about all the cases that the user has access to read. |

### `elastic_security_find_exception_lists`

`GET /api/exception_lists/_find` · reads

Lists exception lists (detection rule and endpoint exceptions) with their type and description; namespace_type single, agnostic or both.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `filter` | query | no | Filters the returned results according to the value of the specified field. Uses the `so type.field name:field` value syntax, where `so type` can be: - `exception-list`: Specify a space-aware exception list. - `exception-list-agnostic`: Specify an exception list that is shared across spaces. |
| `namespace_type` | query | no | Determines whether the returned containers are Kibana associated with a Kibana space or available in all spaces (`agnostic` or `single`) |
| `page` | query | no | The page number to return |
| `per_page` | query | no | The number of exception lists to return per page |
| `sort_field` | query | no | Determines which field is used to sort the results. |
| `sort_order` | query | no | Determines the sort order, which can be `desc` or `asc`. |

### `elastic_security_find_exception_list_items`

`GET /api/exception_lists/items/_find` · reads

Lists the items of an exception list, given its list_id: each item's conditions (entries), OS types, comments and expiry.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `list_id` | query | no | The `list_id`s of the items to fetch. |
| `namespace_type` | query | no | Determines whether the returned containers are Kibana associated with a Kibana space or available in all spaces (`agnostic` or `single`) |
| `filter` | query | no | Filters the returned results according to the value of the specified field, using the `<field name>:<field value>` syntax. |
| `search` | query | no | Free-text search term applied to exception list item fields (for example a hostname or file path fragment). |
| `page` | query | no | The page number to return |
| `per_page` | query | no | The number of exception list items to return per page |
| `sort_field` | query | no | Determines which field is used to sort the results. |
| `sort_order` | query | no | Determines the sort order, which can be `desc` or `asc`. |

### `elastic_security_list_endpoints`

`GET /api/endpoint/metadata` · reads

Lists hosts running Elastic Defend with their OS, IPs, agent health, policy and last check-in; hostStatuses is required (healthy, offline, updating, inactive or unenrolled), and kuery filters with KQL, e.g. united.endpoint.host.os.name : 'Windows'.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `kuery` | query | no | A KQL string to filter the endpoint metadata results. |
| `hostStatuses` | query | no | A set of host statuses to filter the results by (for example, `healthy`, `updating`). |
| `page` | query | no | The page number to return. |
| `pageSize` | query | no | The number of endpoints to return per page. |
| `sortField` | query | no | The field used to sort the results. |
| `sortDirection` | query | no | The sort order, either `asc` or `desc`. |

### `elastic_security_add_case_comment`

`POST /api/cases/{caseId}/comments` · writes: left unticked when the tile fills the form

Adds a comment to a case. Body: {"type": "user", "comment": "Checked the host; no further activity.", "owner": "securitySolution"}.

Sent on every call: `kbn-xsrf: true`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `caseId` | path | yes | The identifier for the case. To retrieve case IDs, use the search cases (`_find)` API. All non-ASCII characters must be URL encoded. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: ApiKey <key>`.

What to have ready: Your Kibana address (add /s/your-space for a space other than Default) and a base64 API key made in Kibana under Stack Management > API keys for a user or role with read access to Security (rules, alerts, cases); Elastic Defend endpoint reads also need its endpoint privileges.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: ApiKey `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `ELASTIC_SECURITY_API_KEY`; the stored definition keeps only `Authorization: ApiKey ${ELASTIC_SECURITY_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `elastic_security_find_rules` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/elastic-security/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"elastic_security_find_rules","arguments":{}}}'
```

The server makes `GET /api/detection_engine/rules/_find` on Elastic Security with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Elastic Security's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Elastic Security's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The Kibana address** of the deployment, e.g. `https://my-deployment.kb.us-east-1.aws.elastic.cloud` on Elastic Cloud, or a self-managed Kibana. For a Kibana space other than Default, the address ends in `/s/<space-id>`: Elastic's reference gives every operation as `/s/{space_id}/api/...` for non-default spaces.
- **An API key**, created in Kibana under Stack Management > API keys (or with Elasticsearch's create-API-key API), for a user or with role descriptors that can read Security: detection rules and alerts, Cases, exception lists, and Elastic Defend endpoint metadata if `list_endpoints` is wanted; `add_case_comment` needs write access to Cases. The customer enters the **encoded** key, the base64 value Kibana shows once.
- Elastic's exact privilege names per operation were not read; the hint describes the access in general terms.

## How sign-in works

- One header: `Authorization: ApiKey <encoded key>`. Elastic's Kibana API authentication page: "You must create an API key and use the encoded value in the request header. For example: Authorization: ApiKey base64AccessApiKey" (https://www.elastic.co/docs/api/doc/kibana/authentication). The OpenAPI document lists `apiKeyAuth` and `basicAuth`. The host supports the header exactly.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Elastic Security** tile.
2. Enter the address, of the shape `https://my-deployment.kb.us-east-1.aws.elastic.cloud` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "elastic-security",
    "baseUrl": "https://my-deployment.kb.us-east-1.aws.elastic.cloud",
    "key": "${ELASTIC_SECURITY_KEY}"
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

## Connect Elastic Security to Claude, ChatGPT, Gemini, Copilot and Grok

Once Elastic Security's tools are in a deployed server (here named `elastic-security`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/elastic-security/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `elastic_security_search_alerts` and so on, only those in the toolsets the key reaches.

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

### How to connect Elastic Security to Claude

#### Claude Code

```bash
claude mcp add --transport http elastic-security https://ontology.school.edu/<platform>/elastic-security/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"elastic-security": {"type": "http", "url": "https://ontology.school.edu/<platform>/elastic-security/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Elastic Security` and the URL `https://ontology.school.edu/<platform>/elastic-security/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "elastic-security": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/elastic-security/mcp",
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
      "content": "Which tools do you have from Elastic Security?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
      "name": "elastic-security",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "elastic-security"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Elastic Security to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Elastic Security today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Elastic Security?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "elastic_security",
      "server_url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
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
[mcp_servers.elastic_security]
url = "https://ontology.school.edu/<platform>/elastic-security/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Elastic Security to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "elastic-security": {
      "httpUrl": "https://ontology.school.edu/<platform>/elastic-security/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" elastic-security https://ontology.school.edu/<platform>/elastic-security/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Elastic Security?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "elastic_security",
      "url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Elastic Security that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Elastic Security to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "elastic-security": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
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
copilot mcp add --transport http elastic-security https://ontology.school.edu/<platform>/elastic-security/mcp \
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
    "elastic-security": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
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
    "elastic-security": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Elastic Security`, a description and the URL `https://ontology.school.edu/<platform>/elastic-security/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Elastic Security to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Elastic Security?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
      "server_label": "elastic_security",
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
    server_url="https://ontology.school.edu/<platform>/elastic-security/mcp",
    server_label="elastic_security",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http elastic-security https://ontology.school.edu/<platform>/elastic-security/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.elastic_security]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Elastic Security that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Elastic Security to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "elastic-security": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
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
    "elastic-security": {
      "url": "https://ontology.school.edu/<platform>/elastic-security/mcp",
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

- **kbn-xsrf on POST.** Kibana refuses a POST without a `kbn-xsrf` (or `kbn-version`) header with 400 "Request must contain a kbn-xsrf header." (Kibana's own source, `src/core/packages/http/server-internal/src/lifecycle_handlers.ts`, `createXsrfPostAuthHandler`, which checks only that the header is present; the document's introduction: "Write operations (POST, PUT, DELETE) require the kbn-xsrf: true header"). The two POST tools, `search_alerts` and `add_case_comment`, send the fixed header `kbn-xsrf: true`, so they do not depend on a deployment exempting API keys. The other 12 tools are GETs, which Kibana does not check.
- **search_alerts** is a POST that only reads (in `ask`); its body is an Elasticsearch query with `query`, `aggs`, `size`, `sort`, `fields`, `_source`, `runtime_mappings` and `track_total_hits`. It searches the space's alert index, so it is the "search" for this system.
- **Rule filters** use `alert.attributes.<field>:<value>` on name, enabled, tags, createdBy, interval or updatedBy (from the parameter's description).
- **list_endpoints** requires `hostStatuses`; the document defines it as an array, and the host sends one value per call.
- **Case owner.** Cases belong to an application: `securitySolution`, `observability` or `cases`. `find_cases` takes `owner=securitySolution`; `add_case_comment`'s body must name the case's owner.
- **Array filters** (`status` aside, also `tags`, `assignees`, `severity`) take one value per call through the host.
- **Version.** The source is the `9.5` branch's document. All 14 operations are also in the `8.19` branch's document, with the same paths and these query parameters, checked with `--list` against https://raw.githubusercontent.com/elastic/kibana/8.19/oas_docs/output/kibana.yaml (8.19 also has an `includeComments` option on `get_case`, not used).

## What was verified and how

- **All 14 operations, paths and query parameters** come from Elastic's own Kibana OpenAPI document in its repository, https://raw.githubusercontent.com/elastic/kibana/9.5/oas_docs/output/kibana.yaml, filtered with the builder. Descriptions were checked against each operation's description, parameters and response schema there (e.g. `Cases_alert_response_properties` has `id`, `index`, `attached_at`; `Cases_sortField` defaults to `createdAt` and `Cases_sort_order` to `desc`; `Security_Endpoint_Management_API_HostStatuses` lists healthy, offline, updating, inactive, unenrolled; the `add_case_comment` body is `Cases_add_user_comment_request_properties` with required `type`, `comment`, `owner`).
- The `search_alerts` example body follows the document's own example for `SearchAlerts`.
- `node scripts/library.mjs elastic-security --check` passes with 14 endpoints.
- **No live call.** Every customer has a different Kibana address, and Elastic has no public unauthenticated Kibana to call. No call returned data.

## Not verified

- Any response body or call with a key.
- That the POST tools are accepted with `kbn-xsrf: true` on a live deployment (read from Kibana's source, not called).
- The privilege names needed for each tool.
- That a single value for an array-typed query parameter (`hostStatuses`, `tags`, `assignees`) is accepted as sent.

## Free test access

Elastic offers a 14-day free trial of Elastic Cloud, including Security, per https://www.elastic.co/cloud/cloud-trial-overview ("Start your free 14-day trial"). Nothing was signed up for.

## Host support needed

None. The fixed `kbn-xsrf: true` header on the two POST tools is a plain value the host sends.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/elastic/kibana/9.5/oas_docs/output/kibana.yaml
