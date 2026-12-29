# How to connect Tenable Vulnerability Management to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/tenable.md`](https://github.com/iblai/ontology/blob/main/docs/systems/tenable.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/tenable.png" alt="Tenable Vulnerability Management logo" width="56" height="56">

ibl.ai/ontology serves Tenable Vulnerability Management as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Tenable Vulnerability Management with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Tenable Vulnerability Management tile picked under Systems, beside the HTTP API form it fills: name `tenable`, base URL `https://cloud.tenable.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/tenable.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_vulnerabilities` | `GET /workbenches/vulnerabilities` | Lists the vulnerabilities found across assets, grouped by plugin, with severity, VPR and CVSS scores and a count; up to 5,000 and data under 15 months old. One filter per call, e.g. filter.0.filter=severity, filter.0.quality=eq, filter.0.value=Critical; list_vulnerability_filters names the filters. |
| `get_vulnerability` | `GET /workbenches/vulnerabilities/{plugin_id}/info` | Returns one vulnerability (plugin) as seen in this account: description, solution, CVEs, CVSS and VPR scores, exploitability, and when it was first and last seen. |
| `list_vulnerability_outputs` | `GET /workbenches/vulnerabilities/{plugin_id}/outputs` | Lists the plugin output of one vulnerability on each affected asset, with port and protocol; up to 5,000. |
| `search_assets` | `GET /workbenches/assets` | Lists assets with their IPs, FQDNs, OS, agent, sources, last seen and ACR and exposure scores, up to 5,000; one filter per call, e.g. filter.0.filter=ipv4, filter.0.quality=eq, filter.0.value=10.0.0.5 (list_asset_filters names the filters); all_fields=full returns every attribute. |
| `get_asset` | `GET /workbenches/assets/{asset_id}/info` | Returns one asset's information: hostnames, IPs, MAC addresses, OS, sources, tags, cloud identifiers, ACR and exposure scores, vulnerability counts, and first and last seen. |
| `list_asset_vulnerabilities` | `GET /workbenches/assets/{asset_id}/vulnerabilities` | Lists the vulnerabilities recorded on one asset, by plugin with severity and VPR score, most numerous first; up to 5,000. |
| `get_asset_vulnerability` | `GET /workbenches/assets/{asset_id}/vulnerabilities/{plugin_id}/info` | Returns the details of one vulnerability on one asset: description, solution, risk information, references and discovery dates. |
| `get_asset_activity` | `GET /workbenches/assets/{asset_uuid}/activity` | Returns an asset's activity log: when it was discovered, seen, tagged, had attributes change or was updated, and by which scan or source. |
| `get_plugin` | `GET /plugins/plugin/{id}` | Returns a plugin's details from Tenable's plugin database: its name, family and attributes such as description, solution, CVSS, CVEs and publication dates. |
| `list_vulnerability_filters` | `GET /filters/workbenches/vulnerabilities` | Lists the filters the vulnerability tools take: each one's name, its operators (quality) and the values it allows (control). |
| `list_asset_filters` | `GET /filters/workbenches/assets` | Lists the filters the asset tools take: each one's name, its operators (quality) and the values it allows (control). |
| `list_scans` | `GET /scans` | Lists the scans the user may view, with name, status, owner, schedule and last run; started_from and started_to (Unix seconds) narrow by the latest run's start. |
| `get_scan` | `GET /scans/{scan_id}` | Returns a scan's results from its latest run, or from the run given by history_id: hosts with counts by severity, vulnerabilities and scan information. |
| `list_scan_history` | `GET /scans/{scan_id}/history` | Lists the runs of a scan with each one's ID, status and start and end time; sort e.g. start_date:desc. |

In a deployment each tool's name starts with the system's, e.g. `tenable_list_vulnerabilities`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `tenable_list_vulnerabilities`

`GET /workbenches/vulnerabilities` · reads

Lists the vulnerabilities found across assets, grouped by plugin, with severity, VPR and CVSS scores and a count; up to 5,000 and data under 15 months old. One filter per call, e.g. filter.0.filter=severity, filter.0.quality=eq, filter.0.value=Critical; list_vulnerability_filters names the filters.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `date_range` | query | no | The number of days of data prior to and including today that should be returned. |
| `filter.0.filter` | query | no | The name of the filter to apply to the exported scan report. You can find available filters by using the GET /filters/workbenches/vulnerabilities endpoint. For more information about the format of this parameter, see Workbench Filters |
| `filter.0.quality` | query | no | The operator of the filter to apply to the exported scan report. You can find the operators for the filter using the GET /filters/workbenches/vulnerabilities endpoint. For more information about the format of this parameter, see Workbench Filters |
| `filter.0.value` | query | no | The value of the filter to apply to the exported scan report. You can find valid values for the filter in the 'control' attribute of the objects returned by the GET /filters/workbenches/vulnerabilities endpoint. For more information about the format o |

### `tenable_get_vulnerability`

`GET /workbenches/vulnerabilities/{plugin_id}/info` · reads

Returns one vulnerability (plugin) as seen in this account: description, solution, CVEs, CVSS and VPR scores, exploitability, and when it was first and last seen.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `plugin_id` | path | yes | The ID of the plugin. You can find the plugin ID by examining the output of the GET /workbenches/vulnerabilities endpoint. |
| `date_range` | query | no | The number of days of data prior to and including today that should be returned. |

### `tenable_list_vulnerability_outputs`

`GET /workbenches/vulnerabilities/{plugin_id}/outputs` · reads

Lists the plugin output of one vulnerability on each affected asset, with port and protocol; up to 5,000.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `plugin_id` | path | yes | The ID of the plugin. You can find the plugin ID by examining the output of the GET /workbenches/vulnerabilities endpoint. |
| `date_range` | query | no | The number of days of data prior to and including today that should be returned. |
| `filter.0.filter` | query | no | The name of the filter to apply to the exported scan report. You can find available filters by using the GET /filters/workbenches/vulnerabilities endpoint. For more information about the format of this parameter, see Workbench Filters |
| `filter.0.quality` | query | no | The operator of the filter to apply to the exported scan report. You can find the operators for the filter using the GET /filters/workbenches/vulnerabilities endpoint. For more information about the format of this parameter, see Workbench Filters |
| `filter.0.value` | query | no | The value of the filter to apply to the exported scan report. You can find valid values for the filter in the 'control' attribute of the objects returned by the GET /filters/workbenches/vulnerabilities endpoint. For more information about the format o |

### `tenable_search_assets`

`GET /workbenches/assets` · reads

Lists assets with their IPs, FQDNs, OS, agent, sources, last seen and ACR and exposure scores, up to 5,000; one filter per call, e.g. filter.0.filter=ipv4, filter.0.quality=eq, filter.0.value=10.0.0.5 (list_asset_filters names the filters); all_fields=full returns every attribute.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `date_range` | query | no | The number of days of data prior to and including today that should be returned. |
| `filter.0.filter` | query | no | The name of the filter to apply to the exported scan report. You can find available filters by using the GET /filters/workbenches/assets endpoint. If you specify the name of the filter, you must specify the operator as the filter.0.quality parameter and the value as the |
| `filter.0.quality` | query | no | The operator of the filter to apply to the exported scan report. You can find the operators for the filter using the GET /filters/workbenches/assets endpoint. For more information about the format of this parameter, see Workbench Filters. |
| `filter.0.value` | query | no | The value of the filter to apply to the exported scan report. You can find valid values for the filter in the 'control' attribute of the objects returned by the GET /filters/workbenches/assets endpoint. For more information about the format of this parameter, see [Workb |
| `all_fields` | query | no | Specifies whether to return all asset fields or only the default fields. When this parameter is present in the request (for example, `all_fields=full`), the system returns the full set of asset attributes. When this parameter is absent, the system returns only the default fields. The schema for this |

### `tenable_get_asset`

`GET /workbenches/assets/{asset_id}/info` · reads

Returns one asset's information: hostnames, IPs, MAC addresses, OS, sources, tags, cloud identifiers, ACR and exposure scores, vulnerability counts, and first and last seen.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `asset_id` | path | yes | The unique identifier of the asset. You can find the UUID by examining the output of the GET /workbenches/assets endpoint. |
| `all_fields` | query | no | Specifies whether to return all asset fields or only the default fields. When this parameter is present in the request (for example, `all_fields=full`), the system returns the full set of asset attributes. When this parameter is absent, the system returns only the default fields. The schema for this |

### `tenable_list_asset_vulnerabilities`

`GET /workbenches/assets/{asset_id}/vulnerabilities` · reads

Lists the vulnerabilities recorded on one asset, by plugin with severity and VPR score, most numerous first; up to 5,000.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `asset_id` | path | yes | The unique identifier of the asset. You can find the UUID by examining the output of the GET /workbenches/assets endpoint. |
| `date_range` | query | no | The number of days of data prior to and including today that should be returned. |
| `filter.0.filter` | query | no | The name of the filter to apply to the exported scan report. You can find available filters by using the GET /filters/workbenches/assets endpoint. For more information about the format of this parameter, see Workbench Filters. |
| `filter.0.quality` | query | no | The operator of the filter to apply to the exported scan report. You can find the operators for the filter using the GET /filters/workbenches/assets endpoint. For more information about the format of this parameter, see Workbench Filters. |
| `filter.0.value` | query | no | The value of the filter to apply to the exported scan report. You can find valid values for the filter in the 'control' attribute of the objects returned by the GET /filters/workbenches/assets endpoint. For more information about the format of this parameter, see [Workb |

### `tenable_get_asset_vulnerability`

`GET /workbenches/assets/{asset_id}/vulnerabilities/{plugin_id}/info` · reads

Returns the details of one vulnerability on one asset: description, solution, risk information, references and discovery dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `asset_id` | path | yes | The unique identifier of the asset. |
| `plugin_id` | path | yes | The ID of the plugin. |
| `date_range` | query | no | The number of days of data prior to and including today that should be returned. |

### `tenable_get_asset_activity`

`GET /workbenches/assets/{asset_uuid}/activity` · reads

Returns an asset's activity log: when it was discovered, seen, tagged, had attributes change or was updated, and by which scan or source.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `asset_uuid` | path | yes | The unique identifier of the asset. You can find the UUID by examining the output of the GET /workbenches/assets endpoint. |

### `tenable_get_plugin`

`GET /plugins/plugin/{id}` · reads

Returns a plugin's details from Tenable's plugin database: its name, family and attributes such as description, solution, CVSS, CVEs and publication dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the plugin. |

### `tenable_list_vulnerability_filters`

`GET /filters/workbenches/vulnerabilities` · reads

Lists the filters the vulnerability tools take: each one's name, its operators (quality) and the values it allows (control).

It takes no parameters.

### `tenable_list_asset_filters`

`GET /filters/workbenches/assets` · reads

Lists the filters the asset tools take: each one's name, its operators (quality) and the values it allows (control).

It takes no parameters.

### `tenable_list_scans`

`GET /scans` · reads

Lists the scans the user may view, with name, status, owner, schedule and last run; started_from and started_to (Unix seconds) narrow by the latest run's start.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `folder_id` | query | no | The unique identifier of the folder to filter by. When provided, only scans within this folder are returned. |
| `last_modification_date` | query | no | Filters results to scans that are either currently active or were executed on or after the specified Unix timestamp (in seconds). **Note:** Despite the parameter name, this refers to the scan execution time, not the date the scan configuration was last modified. |
| `started_from` | query | no | Filters results to scans whose most recent run started on or after the specified Unix timestamp (in seconds). The response returns this start time in the `creation_date` property. Scans that have never run are excluded. If you also specify `started_to`, this value must be less than or equal to `star |
| `started_to` | query | no | Filters results to scans whose most recent run started before the specified Unix timestamp (in seconds). Scans whose most recent run started at exactly the specified time are excluded, so to include an entire day, specify the first second of the following day. The response returns this start time in |

### `tenable_get_scan`

`GET /scans/{scan_id}` · reads

Returns a scan's results from its latest run, or from the run given by history_id: hosts with counts by severity, vulnerabilities and scan information.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `scan_id` | path | yes | The unique identifier for the scan. You can use either the `schedule_uuid` (string) or the `id` (integer) retrieved from the List Scans endpoint. **Note:** Tenable recommends using the `schedule_uuid` for consistency across scan instances. |
| `history_id` | query | no | The unique identifier of the specific scan historical instance you want to retrieve. This value enables you to access data from a previous execution of the scan and corresponds to the `id` attribute from the Get scan history endpoint. |

### `tenable_list_scan_history`

`GET /scans/{scan_id}/history` · reads

Lists the runs of a scan with each one's ID, status and start and end time; sort e.g. start_date:desc.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `scan_id` | path | yes | The unique identifier for the scan. This identifier can be either the `scans.schedule_uuid` or the `scans.id` attribute in the response message from the List scans endpoint. Tenable recommends that you use `scans.schedule_uuid`. |
| `limit` | query | no | The number of records to retrieve. If this parameter is omitted, Tenable Vulnerability Management uses the default value of `50`. |
| `offset` | query | no | The starting record to retrieve. If this parameter is omitted, Tenable Vulnerability Management uses the default value of `0`. |
| `sort` | query | no | The field you want to use to sort the results by along with the sort order. The field is specified first, followed by a colon, and the order is specified second (`asc` or `desc`). For example, `start_date:desc` would sort results by the `start_date` field in descending order. If you specify multiple |
| `exclude_rollover` | query | no | Indicates whether or not to exclude rollover scans from the scan history. If no value is provided for this parameter, Tenable Vulnerability Management uses the default value `false`. |

## How does the server sign in?

One fixed header on every call: `X-ApiKeys: <key>`.

What to have ready: An API key pair from Tenable Vulnerability Management (profile icon > My Account > API Keys > Generate) for a user with the Basic role or higher, entered as one key in the form accessKey=YOUR_ACCESS_KEY;secretKey=YOUR_SECRET_KEY.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `X-ApiKeys: `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `TENABLE_API_KEY`; the stored definition keeps only `X-ApiKeys: ${TENABLE_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `tenable_list_vulnerabilities` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/tenable/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"tenable_list_vulnerabilities","arguments":{}}}'
```

The server makes `GET /workbenches/vulnerabilities` on Tenable Vulnerability Management with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Tenable Vulnerability Management's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Tenable Vulnerability Management's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An API key pair** from Tenable Vulnerability Management (formerly Tenable.io): sign in at https://cloud.tenable.com, profile icon > **My Account** > **API Keys** > **Generate**. The access key and secret key are shown once; generating new keys invalidates the old ones, since "each account can only have one API key at a time". Source: https://developer.tenable.com/docs/api-access.md
- **What to enter as the one key:** both keys in a single value, `accessKey=YOUR_ACCESS_KEY;secretKey=YOUR_SECRET_KEY` (no quotes, no spaces). The form's header is `X-ApiKeys: `, so the request carries `X-ApiKeys: accessKey=…;secretKey=…`.
- **A user role.** Every tool here is a read. Tenable's pages state the Basic [16] user role (or a custom role with the matching READ privilege) for assets, plugins and filters; scan history needs Scan Operator [24] with Can View [16] on the scan. A dedicated user with the least role that reads what the agent needs is the safe choice.
- The base address is fixed: `https://cloud.tenable.com`.

## How sign-in works

- One header, `X-ApiKeys`, holding both keys: "X-ApiKeys: accessKey=ACCESS_KEY; secretKey=SECRET_KEY;" (https://developer.tenable.com/docs/authorization.md, which also shows the form without spaces or a trailing `;` in its curl example). The document's security scheme says the same: `apiKey` in header `X-ApiKeys`, "Format - accessKey=ACCESS_KEY;secretKey=SECRET_KEY". The host sends the header with the customer's value as entered; the whole value is the secret.
- Tenable Security Center and Enclave Security use `x-apikey` instead and are a different product and address; this definition is for the cloud product only.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Tenable Vulnerability Management** tile.
2. Enter the address (`https://cloud.tenable.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "tenable",
    "key": "${TENABLE_KEY}"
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

## Connect Tenable Vulnerability Management to Claude, ChatGPT, Gemini, Copilot and Grok

Once Tenable Vulnerability Management's tools are in a deployed server (here named `tenable`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/tenable/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `tenable_list_vulnerabilities` and so on, only those in the toolsets the key reaches.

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

### How to connect Tenable Vulnerability Management to Claude

#### Claude Code

```bash
claude mcp add --transport http tenable https://ontology.school.edu/<platform>/tenable/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"tenable": {"type": "http", "url": "https://ontology.school.edu/<platform>/tenable/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Tenable Vulnerability Management` and the URL `https://ontology.school.edu/<platform>/tenable/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "tenable": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/tenable/mcp",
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
      "content": "Which tools do you have from Tenable Vulnerability Management?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/tenable/mcp",
      "name": "tenable",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "tenable"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Tenable Vulnerability Management to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Tenable Vulnerability Management today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Tenable Vulnerability Management?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "tenable",
      "server_url": "https://ontology.school.edu/<platform>/tenable/mcp",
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
[mcp_servers.tenable]
url = "https://ontology.school.edu/<platform>/tenable/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Tenable Vulnerability Management to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "tenable": {
      "httpUrl": "https://ontology.school.edu/<platform>/tenable/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" tenable https://ontology.school.edu/<platform>/tenable/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Tenable Vulnerability Management?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "tenable",
      "url": "https://ontology.school.edu/<platform>/tenable/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Tenable Vulnerability Management that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Tenable Vulnerability Management to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "tenable": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/tenable/mcp",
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
copilot mcp add --transport http tenable https://ontology.school.edu/<platform>/tenable/mcp \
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
    "tenable": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/tenable/mcp",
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
    "tenable": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/tenable/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Tenable Vulnerability Management`, a description and the URL `https://ontology.school.edu/<platform>/tenable/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Tenable Vulnerability Management to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Tenable Vulnerability Management?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/tenable/mcp",
      "server_label": "tenable",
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
    server_url="https://ontology.school.edu/<platform>/tenable/mcp",
    server_label="tenable",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http tenable https://ontology.school.edu/<platform>/tenable/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.tenable]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Tenable Vulnerability Management that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Tenable Vulnerability Management to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "tenable": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/tenable/mcp",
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
    "tenable": {
      "url": "https://ontology.school.edu/<platform>/tenable/mcp",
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

- **One filter per call.** The workbench tools take filters as `filter.0.filter`, `filter.0.quality` and `filter.0.value`; Tenable allows `filter.1.*` and more, but the document names only index 0, so each tool takes one filter. `list_vulnerability_filters` and `list_asset_filters` return the valid names, operators and values. `filter.search_type` (and/or) only matters with several filters and is left out.
- **5,000 and 15 months.** Workbench lists stop at 5,000 rows and cover data under 450 days old. Tenable's pages point to the export endpoints for more; exports are not included (they are multi-step jobs with large chunk downloads).
- **Asset IDs** are UUIDs from `search_assets`; plugin IDs come from `list_vulnerabilities`.
- **scan_id** takes either the scan's `schedule_uuid` or its integer `id`; Tenable recommends `schedule_uuid`.
- **Rate limiting:** a 429 with a `retry-after` header, per user, depending on load (https://developer.tenable.com/docs/rate-limiting.md). Tenable also recommends a User-Agent of the form `Integration/1.0 (VENDOR; PRODUCT; Build/VERSION)` (https://developer.tenable.com/docs/user-agent-header.md); the host sends its own User-Agent.
- **No writes.** The document's writes are scan launches, deletes, imports, ACR overrides and remediation projects, none of them low-risk notes, so the definition is read-only.

## What was verified and how

- **All 14 operations, paths and query parameters** come from Tenable's own OpenAPI 3.1 document, https://developer.tenable.com/openapi/vulnerability-management.json (title "Vulnerability Management", 119 paths, server `https://cloud.tenable.com`), read by the builder. Each description was checked against the operation's summary, description and 200-response schema in that document. The same per-operation definitions appear on Tenable's reference pages, e.g. https://developer.tenable.com/reference/assets-list-assets.md
- `node scripts/library.mjs tenable --check` passes with 14 endpoints.
- **Live, no credentials, 2026-12-26:** `GET https://cloud.tenable.com/scans` and `GET https://cloud.tenable.com/workbenches/vulnerabilities` each answered **401** `{"statusCode":401,"error":"Unauthorized","message":"Missing authentication"}`, which shows the host and that the API refuses unsigned calls. No call returned data.

## Not verified

- Any response body or call with keys.
- That the API accepts the key value without the spaces and trailing `;` that the Authorization page's first sample shows (its curl example has none, which is the form given to the customer).
- The exact roles for each tool beyond what the reference pages state.

## Free test access

Tenable's evaluation page (https://www.tenable.com/products/vulnerability-management/evaluate) offers a free trial of Tenable One Vulnerability Management that, per the page, also includes Web App Scanning; its length and whether API keys are available during the trial were not read. Nothing was signed up for. There is no public sandbox API.

## Host support needed

None. The two keys travel in one header, which the host supports.

## Vendor documents the tools were cut from

- https://developer.tenable.com/openapi/vulnerability-management.json (version 1.0.0)
