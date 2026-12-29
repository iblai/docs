# How to connect AVEVA PI System to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/aveva-pi.md`](https://github.com/iblai/ontology/blob/main/docs/systems/aveva-pi.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/aveva-pi.png" alt="AVEVA PI System logo" width="56" height="56">

ibl.ai/ontology serves AVEVA PI System as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read AVEVA PI System with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The AVEVA PI System tile picked under Systems, beside the HTTP API form it fills: name `aveva-pi`, a base URL of the shape `https://pi.example.com/piwebapi`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/aveva-pi.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_asset_servers` | `GET /assetservers` | Lists the AF (Asset Framework) servers known to this PI Web API, with each one's WebId. |
| `list_asset_databases` | `GET /assetservers/{webId}/assetdatabases` | Lists the AF databases on one asset server. |
| `search_elements` | `GET /assetdatabases/{webId}/elements` | Lists the elements (assets) of an AF database, filtered by name, template or category, one level deep or through the whole hierarchy. |
| `get_element_by_path` | `GET /elements` | Returns one AF element by its path, e.g. \\AFSERVER\Database\Plant\Pump01. |
| `list_element_attributes` | `GET /elements/{webId}/attributes` | Lists the attributes of one element, such as temperature or flow, each with the WebId used to read its values. |
| `get_attribute_by_path` | `GET /attributes` | Returns one AF attribute by its path, e.g. \\AFSERVER\Database\Plant\Pump01\|Temperature, with the WebId used to read its values. |
| `list_data_servers` | `GET /dataservers` | Lists the PI Data Archive servers known to this PI Web API, with each one's WebId. |
| `search_points` | `GET /dataservers/{webId}/points` | Lists the PI points (tags) on one Data Archive server, filtered by name. |
| `get_point_by_path` | `GET /points` | Returns one PI point by its path, \\SERVER\TagName, with the WebId used to read its values. |
| `get_value` | `GET /streams/{webId}/value` | Returns the value of a stream (an attribute or a point) at a time; by default the current value. |
| `get_recorded_values` | `GET /streams/{webId}/recorded` | Returns the compressed (archived) values of a stream over a time range, up to maxCount. |
| `get_interpolated_values` | `GET /streams/{webId}/interpolated` | Returns values of a stream interpolated at a fixed interval over a time range. |
| `get_summary` | `GET /streams/{webId}/summary` | Returns summaries of a stream over a time range, such as total, average, minimum, maximum or count, optionally per interval. |
| `search_event_frames` | `GET /assetdatabases/{webId}/eventframes` | Lists event frames (downtime, batches, excursions and other events) in an AF database over a time range, filtered by name, template, category or referenced element. |

In a deployment each tool's name starts with the system's, e.g. `aveva_pi_list_asset_servers`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `aveva_pi_list_asset_servers`

`GET /assetservers` · reads

Lists the AF (Asset Framework) servers known to this PI Web API, with each one's WebId.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.WebId;Items.Name. |

### `aveva_pi_list_asset_databases`

`GET /assetservers/{webId}/assetdatabases` · reads

Lists the AF databases on one asset server.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The asset server's WebId, from list_asset_servers. |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.WebId;Items.Name;Items.Path. |

### `aveva_pi_search_elements`

`GET /assetdatabases/{webId}/elements` · reads

Lists the elements (assets) of an AF database, filtered by name, template or category, one level deep or through the whole hierarchy.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The AF database's WebId, from list_asset_databases. |
| `nameFilter` | query | no | A name pattern; * matches any characters, e.g. Pump*. |
| `templateName` | query | no | Only elements of this element template or one derived from it. |
| `categoryName` | query | no | Only elements in this category. |
| `searchFullHierarchy` | query | no | true to search below the top level; the default is false. |
| `startIndex` | query | no | The zero-based index of the first item, for paging. |
| `maxCount` | query | no | Items per page; the default is 1000. |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.WebId;Items.Name;Items.Path. |

### `aveva_pi_get_element_by_path`

`GET /elements` · reads

Returns one AF element by its path, e.g. \\AFSERVER\Database\Plant\Pump01.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `path` | query | no | The element's path: \\server\database\element\child. |
| `selectedFields` | query | no | Fields to return, separated by semicolons. |

### `aveva_pi_list_element_attributes`

`GET /elements/{webId}/attributes` · reads

Lists the attributes of one element, such as temperature or flow, each with the WebId used to read its values.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The element's WebId, from search_elements or get_element_by_path. |
| `nameFilter` | query | no | A name pattern; * matches any characters. |
| `categoryName` | query | no | Only attributes in this category. |
| `searchFullHierarchy` | query | no | true to include child attributes; the default is false. |
| `startIndex` | query | no | The zero-based index of the first item, for paging. |
| `maxCount` | query | no | Items per page; the default is 1000. |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.WebId;Items.Name;Items.DefaultUnitsName. |

### `aveva_pi_get_attribute_by_path`

`GET /attributes` · reads

Returns one AF attribute by its path, e.g. \\AFSERVER\Database\Plant\Pump01|Temperature, with the WebId used to read its values.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `path` | query | no | The attribute's path: the element's path, then \| and the attribute's name. |
| `selectedFields` | query | no | Fields to return, separated by semicolons. |

### `aveva_pi_list_data_servers`

`GET /dataservers` · reads

Lists the PI Data Archive servers known to this PI Web API, with each one's WebId.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.WebId;Items.Name. |

### `aveva_pi_search_points`

`GET /dataservers/{webId}/points` · reads

Lists the PI points (tags) on one Data Archive server, filtered by name.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The data server's WebId, from list_data_servers. |
| `nameFilter` | query | no | A point-name pattern; * matches any characters, e.g. SINUSOID*. |
| `startIndex` | query | no | The zero-based index of the first item, for paging. |
| `maxCount` | query | no | Items per page; the default is 1000. |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.WebId;Items.Name;Items.EngineeringUnits. |

### `aveva_pi_get_point_by_path`

`GET /points` · reads

Returns one PI point by its path, \\SERVER\TagName, with the WebId used to read its values.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `path` | query | no | The point's path: \\dataserver\pointname. |
| `selectedFields` | query | no | Fields to return, separated by semicolons. |

### `aveva_pi_get_value`

`GET /streams/{webId}/value` · reads

Returns the value of a stream (an attribute or a point) at a time; by default the current value.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The attribute's or point's WebId. |
| `time` | query | no | A PI time string, e.g. * for now or *-1h; the default is the current value. |
| `timeZone` | query | no | The time zone a time string without one is read in; the server's by default. |
| `desiredUnits` | query | no | Units to convert an attribute's value to; not for points. |
| `selectedFields` | query | no | Fields to return, separated by semicolons. |

### `aveva_pi_get_recorded_values`

`GET /streams/{webId}/recorded` · reads

Returns the compressed (archived) values of a stream over a time range, up to maxCount.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The attribute's or point's WebId. |
| `startTime` | query | no | A PI time string, e.g. *-1d (the default) or 2026-12-01T00:00:00Z. |
| `endTime` | query | no | A PI time string; the default is * (now). Earlier than startTime gives values newest first. |
| `timeZone` | query | no | The time zone a time string without one is read in. |
| `boundaryType` | query | no | Inside (default), Outside or Interpolated. |
| `filterExpression` | query | no | A filter on the values, '.' being the stream, e.g. '.' > 50. |
| `maxCount` | query | no | The most values to return; the default is 1000. |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.Timestamp;Items.Value. |

### `aveva_pi_get_interpolated_values`

`GET /streams/{webId}/interpolated` · reads

Returns values of a stream interpolated at a fixed interval over a time range.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The attribute's or point's WebId. |
| `startTime` | query | no | A PI time string, e.g. *-1d. |
| `endTime` | query | no | A PI time string, e.g. *. |
| `timeZone` | query | no | The time zone a time string without one is read in. |
| `interval` | query | no | The sampling interval, e.g. 1h (the default) or 15m. |
| `desiredUnits` | query | no | Units to convert an attribute's values to; not for points. |
| `filterExpression` | query | no | A filter on the values, '.' being the stream. |
| `selectedFields` | query | no | Fields to return, separated by semicolons, e.g. Items.Timestamp;Items.Value. |

### `aveva_pi_get_summary`

`GET /streams/{webId}/summary` · reads

Returns summaries of a stream over a time range, such as total, average, minimum, maximum or count, optionally per interval.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The attribute's or point's WebId. |
| `startTime` | query | no | A PI time string, e.g. *-1d. |
| `endTime` | query | no | A PI time string, e.g. *. |
| `timeZone` | query | no | The time zone a time string without one is read in. |
| `summaryType` | query | no | Total (default), Average, Minimum, Maximum, Range, StdDev, PopulationStdDev, Count, PercentGood, All and others. |
| `calculationBasis` | query | no | TimeWeighted (default) or EventWeighted, among others. |
| `summaryDuration` | query | no | The length of each summary interval, e.g. 1h; one summary over the range if left out. |
| `filterExpression` | query | no | A filter on the values, '.' being the stream. |
| `selectedFields` | query | no | Fields to return, separated by semicolons. |

### `aveva_pi_search_event_frames`

`GET /assetdatabases/{webId}/eventframes` · reads

Lists event frames (downtime, batches, excursions and other events) in an AF database over a time range, filtered by name, template, category or referenced element.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `webId` | path | yes | The AF database's WebId, from list_asset_databases. |
| `searchMode` | query | no | How the times are read, e.g. Overlapped or Inclusive; see PI Web API's Search Mode topic. |
| `startTime` | query | no | A PI time string, e.g. *-7d. |
| `endTime` | query | no | A PI time string, e.g. *. |
| `nameFilter` | query | no | An event frame name pattern; * matches any characters. |
| `referencedElementNameFilter` | query | no | Only event frames referencing an element whose name matches this pattern. |
| `templateName` | query | no | Only event frames of this template. |
| `categoryName` | query | no | Only event frames in this category. |
| `severity` | query | no | Only event frames of this severity, e.g. Major. |
| `searchFullHierarchy` | query | no | true to include child event frames. |
| `startIndex` | query | no | The zero-based index of the first item, for paging. |
| `maxCount` | query | no | Items per page; the default is 1000. |
| `selectedFields` | query | no | Fields to return, separated by semicolons. |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: Your PI Web API address (ending in /piwebapi) with Basic authentication turned on, and the base64 of DOMAIN\user:password for a Windows account mapped to read-only PI and AF identities.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `AVEVA_PI_API_KEY`; the stored definition keeps only `Authorization: Basic ${AVEVA_PI_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `aveva_pi_list_asset_servers` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/aveva-pi/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"aveva_pi_list_asset_servers","arguments":{}}}'
```

The server makes `GET /assetservers` on AVEVA PI System with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<AVEVA PI System's JSON answer, as text>"
      }
    ]
  }
}
```

The text is AVEVA PI System's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The PI Web API address**, ending in `/piwebapi`, e.g. `https://pi.example.com/piwebapi`. The tools add `/assetservers`, `/streams/...` and so on after it.
- **Basic authentication turned on** in PI Web API. AVEVA lists four methods, Kerberos, Basic, Bearer and Anonymous, set in the `AuthenticationMethods` configuration item; **Kerberos is the only one enabled by default**, so an administrator must add `Basic` (https://docs.aveva.com/bundle/pi-web-api/page/1023024.html).
- **A Windows account** (a service account is best) mapped in PI Data Archive and AF to identities that may only read, and the **base64 of `user:password`** for it. The user may be written `DOMAIN\user`, `user@domain` or `user` (AVEVA's User Identity topic, https://docs.aveva.com/bundle/pi-web-api-reference/page/help/topics/user-identity.html). That base64 string is what goes in the host's key field; the host sends `Authorization: Basic <it>`.
- Optionally, an administrator can set PI Web API to read-only mode; AVEVA strongly recommends it when Anonymous is on (same authentication page). All 14 tools are GET, so nothing here writes.

## How sign-in works

- **Basic**, one fixed header, which the host supports: `Authorization: Basic base64(user:password)` on every call. AVEVA's own Python sample sends it this way with `requests.auth.HTTPBasicAuth` (https://github.com/AVEVA/sample-pi_web_api-common_actions-python, `read_attributes.py`, `call_security_method`). AVEVA notes Basic sends Windows credentials with every request and should be used only over SSL on a server you trust (authentication page).
- **Kerberos** (the default) is a negotiation the host cannot do.
- **Bearer** also fits the host, as another choice the customer can make in the form: PI Web API 2023 and later take an access token from AVEVA Identity Manager (AIM), requested with `grant_type=client_credentials`, `client_id` and `client_secret` in the form body and `scope=system`; the token URL is the `token_endpoint` in `https://<host>/piwebapi/.well-known/openid-configuration` (https://docs.aveva.com/bundle/pi-web-api-reference/page/help/topics/bearer-authentication.html). That is OAuth client credentials with client authentication in the body, `scope` `system`, and the customer's own AIM token address. AVEVA says Bearer and Kerberos cannot be enabled together and the client needs `clientid` mappings on the AF and Data Archive resources. Basic is the definition's default because it needs no AIM server and no per-customer token address.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **AVEVA PI System** tile.
2. Enter the address, of the shape `https://pi.example.com/piwebapi` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "aveva-pi",
    "baseUrl": "https://pi.example.com/piwebapi",
    "key": "${AVEVA_PI_KEY}"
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

## Connect AVEVA PI System to Claude, ChatGPT, Gemini, Copilot and Grok

Once AVEVA PI System's tools are in a deployed server (here named `aveva-pi`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/aveva-pi/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `aveva_pi_list_asset_servers` and so on, only those in the toolsets the key reaches.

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

### How to connect AVEVA PI System to Claude

#### Claude Code

```bash
claude mcp add --transport http aveva-pi https://ontology.school.edu/<platform>/aveva-pi/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"aveva-pi": {"type": "http", "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `AVEVA PI System` and the URL `https://ontology.school.edu/<platform>/aveva-pi/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "aveva-pi": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/aveva-pi/mcp",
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
      "content": "Which tools do you have from AVEVA PI System?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
      "name": "aveva-pi",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "aveva-pi"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect AVEVA PI System to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect AVEVA PI System today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from AVEVA PI System?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "aveva_pi",
      "server_url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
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
[mcp_servers.aveva_pi]
url = "https://ontology.school.edu/<platform>/aveva-pi/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect AVEVA PI System to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "aveva-pi": {
      "httpUrl": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" aveva-pi https://ontology.school.edu/<platform>/aveva-pi/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from AVEVA PI System?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "aveva_pi",
      "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting AVEVA PI System that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect AVEVA PI System to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "aveva-pi": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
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
copilot mcp add --transport http aveva-pi https://ontology.school.edu/<platform>/aveva-pi/mcp \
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
    "aveva-pi": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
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
    "aveva-pi": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `AVEVA PI System`, a description and the URL `https://ontology.school.edu/<platform>/aveva-pi/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect AVEVA PI System to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from AVEVA PI System?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
      "server_label": "aveva_pi",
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
    server_url="https://ontology.school.edu/<platform>/aveva-pi/mcp",
    server_label="aveva_pi",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http aveva-pi https://ontology.school.edu/<platform>/aveva-pi/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.aveva_pi]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting AVEVA PI System that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect AVEVA PI System to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "aveva-pi": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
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
    "aveva-pi": {
      "url": "https://ontology.school.edu/<platform>/aveva-pi/mcp",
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

- **WebIds.** Every object is addressed by a WebId, an opaque URL-safe identifier found in answers (WebID topic, https://docs.aveva.com/bundle/pi-web-api-reference/page/help/topics/webid.html). The usual path is list_asset_servers → list_asset_databases → search_elements → list_element_attributes → get_recorded_values, or get_attribute_by_path / get_point_by_path when the agent knows a path.
- **Paths use backslashes**: `\\AFSERVER\Database\Element|Attribute` for an attribute, `\\DATASERVER\Tag` for a point (Path Syntax topic in the same reference).
- **Time strings** are PI's own: `*` now, `*-1d`, `t`, `y`, or an absolute date (Time Strings topic).
- **Page size** defaults to 1000 items (`maxCount`), with `startIndex` for the next page (GetElements, GetPoints pages).
- **`selectedFields`** trims answers, e.g. `Items.Timestamp;Items.Value`; worth using, as PI answers carry many links.
- **`summaryType`** may be given several times in PI Web API; the tool sends one value.
- **CSRF defense**: by default PI Web API requires an `X-Requested-With` header on POST, PUT, PATCH and DELETE (https://docs.aveva.com/bundle/pi-web-api/page/1023034.html). The host does not send it; every tool here is GET, which the defense does not touch.
- No writes are offered: writing a value to a stream changes process history.

## What was verified and how

- **Every path and parameter** was read on AVEVA's PI Web API Reference at docs.aveva.com. Its pages render with JavaScript, so their text was read from the same site's documentation backend, e.g. `https://docs-be.aveva.com/api/bundle/pi-web-api-reference/page/help/controllers/stream/actions/getrecorded.html`. Pages read (each under `.../page/help/controllers/`): `assetserver/actions/list`, `assetserver/actions/getdatabases`, `assetdatabase/actions/getelements`, `assetdatabase/actions/geteventframes`, `element/actions/getbypath`, `element/actions/getattributes`, `attribute/actions/getbypath`, `dataserver/actions/list`, `dataserver/actions/getpoints`, `point/actions/getbypath`, `stream/actions/getvalue`, `stream/actions/getrecorded`, `stream/actions/getinterpolated`, `stream/actions/getsummary`. Value lists in the notes come from the Search Mode, Boundary Type, Summary Type, Calculation Basis and Severity topics.
- **Sign-in**: the Authentication methods and Other security settings pages of the PI Web API admin guide (`https://docs.aveva.com/bundle/pi-web-api/page/1023024.html`, `.../1023034.html`), the Bearer Authentication topic, and AVEVA's GitHub sample above.
- `node scripts/library.mjs aveva-pi --check` passes (it checks names and path shapes, not AVEVA).
- **No live call was made.** PI Web API runs on the customer's own server; the old OSIsoft public demo host `devdata.osisoft.com` did not answer (connection failed, 2026-12-26).

## Not verified

- Any tool's answer against a real PI Web API.
- How the gateway encodes backslashes and `|` in `path` (AVEVA's URL Encoding topic, not read, covers what PI Web API expects).

## Free test access

AVEVA's community announced the end of the PI Developers Club, including removal of its free trial site (https://community.aveva.com/pi-square-community/f/annoucement-board/100597/product-news-pi-developers-club-end-of-life, seen in a search result, not opened). No free PI Web API sandbox was found on AVEVA's pages; AVEVA's feedback site says there are no plans for a community edition. The owner would need a customer's PI System, or evaluation licensing from AVEVA's account team.

## Host support needed

1. **Kerberos (Negotiate) sign-in**, PI Web API's default. Without it the customer must enable Basic or Bearer.
2. **A second fixed header**, `X-Requested-With: XMLHttpRequest`, before any write could be offered.
