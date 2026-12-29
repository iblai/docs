# How to connect Qualys VMDR to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/qualys.md`](https://github.com/iblai/ontology/blob/main/docs/systems/qualys.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/qualys.png" alt="Qualys VMDR logo" width="56" height="56">

ibl.ai/ontology serves Qualys VMDR as 9 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Qualys VMDR with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Qualys VMDR tile picked under Systems, beside the HTTP API form it fills: name `qualys`, a base URL of the shape `https://qualysapi.qualys.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/qualys.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_hosts` | `GET /api/6.0/fo/asset/host/?action=list` | Lists the scanned hosts the user may see, as XML: host ID, IP, tracking method, DNS and NetBIOS names and OS (details=All adds last scan dates, All/AGs asset groups), sorted by host ID. |
| `list_host_detections` | `GET /api/6.0/fo/asset/host/vm/detection/?action=list` | Lists hosts with their latest vulnerability detections, as XML: each detection's QID, severity, status (New, Active, Re-Opened, Fixed), first and last found, results and Qualys Detection Score (QDS). |
| `list_knowledge_base` | `GET /api/4.0/fo/knowledge_base/vuln/?action=list` | Lists vulnerabilities in the Qualys KnowledgeBase by QID, as XML: title, severity, category, CVEs, CVSS scores and, with details=All, diagnosis, consequence and solution. |
| `list_scans` | `GET /api/3.0/fo/scan/?action=list` | Lists vulnerability scans, as XML, launched in the past 30 days by default: scan reference, title, type, user, launch time, state and target. |
| `get_scan_results` | `GET /api/3.0/fo/scan/?action=fetch&output_format=json` | Returns a finished, canceled, paused or errored scan's results as JSON: per host and QID, IP, DNS and NetBIOS names and test results; mode=extended adds protocol, port, SSL and FQDN. |
| `list_scan_schedules` | `GET /api/5.0/fo/schedule/scan/?action=list` | Lists scheduled vulnerability scans, as XML, with their target, option profile, scanner, schedule and next launch. |
| `list_reports` | `GET /api/3.0/fo/report/?action=list` | Lists the reports saved in Report Share, as XML, with ID, title, type, user, launch time, output format, size, state and expiry. |
| `list_asset_groups` | `GET /api/2.0/fo/asset/group/?action=list` | Lists asset groups, as XML, with ID and title; show_attributes=ALL adds owner, IPs, domains, scanners and other attributes. |
| `list_ips` | `GET /api/2.0/fo/asset/ip/?action=list` | Lists the IP addresses and ranges in the subscription, as XML. |

In a deployment each tool's name starts with the system's, e.g. `qualys_list_hosts`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `qualys_list_hosts`

`GET /api/6.0/fo/asset/host/?action=list` · reads

Lists the scanned hosts the user may see, as XML: host ID, IP, tracking method, DNS and NetBIOS names and OS (details=All adds last scan dates, All/AGs asset groups), sorted by host ID.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | Host IDs or ranges, comma-separated, e.g. 190-400. |
| `id_min` | query | no | Only hosts with an ID at least this; for the next page. |
| `ips` | query | no | IPs or ranges, comma-separated, e.g. 10.10.10.1-10.10.10.100. |
| `ag_titles` | query | no | Asset group titles, comma-separated. |
| `os_pattern` | query | no | A URL-encoded PCRE regular expression the OS must match. |
| `details` | query | no | Basic (default), Basic/AGs, All, All/AGs or None. |
| `vm_scan_since` | query | no | Only hosts VM-scanned since this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |
| `no_vm_scan_since` | query | no | Only hosts not VM-scanned since this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |
| `show_asset_id` | query | no | 1 to show each host's asset ID. |
| `show_tags` | query | no | 1 to show asset tags. |
| `show_trurisk` | query | no | 1 to show the TruRisk score. |
| `truncation_limit` | query | no | Most records per call, 1,000 by default; the XML's WARNING element carries the URL of the next page. |

### `qualys_list_host_detections`

`GET /api/6.0/fo/asset/host/vm/detection/?action=list` · reads

Lists hosts with their latest vulnerability detections, as XML: each detection's QID, severity, status (New, Active, Re-Opened, Fixed), first and last found, results and Qualys Detection Score (QDS).

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | Host IDs or ranges, comma-separated. |
| `id_min` | query | no | Only hosts with an ID at least this; for the next page. |
| `ips` | query | no | IPs or ranges, comma-separated. |
| `ag_titles` | query | no | Asset group titles, comma-separated. |
| `qids` | query | no | QIDs or ranges, comma-separated, e.g. 68518-68522. |
| `severities` | query | no | Severities 1 to 5, comma-separated or a range, e.g. 4-5. |
| `status` | query | no | New, Active, Re-Opened and/or Fixed, comma-separated. |
| `include_vuln_type` | query | no | confirmed or potential. |
| `detection_updated_since` | query | no | Only detections whose status changed since this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |
| `show_igs` | query | no | 1 to include information-gathered records. |
| `show_results` | query | no | 0 to leave out each detection's result text. |
| `show_qds` | query | no | 1 to show the Qualys Detection Score. |
| `qds_min` | query | no | Only detections with a QDS at least this, 1 to 100. |
| `truncation_limit` | query | no | Most hosts per call, 1,000 by default; the XML's WARNING element carries the URL of the next page. |

### `qualys_list_knowledge_base`

`GET /api/4.0/fo/knowledge_base/vuln/?action=list` · reads

Lists vulnerabilities in the Qualys KnowledgeBase by QID, as XML: title, severity, category, CVEs, CVSS scores and, with details=All, diagnosis, consequence and solution.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | QIDs or ranges, comma-separated. |
| `id_min` | query | no | Only QIDs at least this. |
| `id_max` | query | no | Only QIDs at most this. |
| `details` | query | no | Basic (default), All or None. |
| `is_patchable` | query | no | 1 for patchable only, 0 for not patchable. |
| `last_modified_after` | query | no | Only QIDs modified after this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |
| `published_after` | query | no | Only QIDs published after this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |

### `qualys_list_scans`

`GET /api/3.0/fo/scan/?action=list` · reads

Lists vulnerability scans, as XML, launched in the past 30 days by default: scan reference, title, type, user, launch time, state and target.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `scan_ref` | query | no | A scan reference, e.g. scan/987659876.19876. |
| `state` | query | no | Running, Paused, Canceled, Finished, Error, Queued or Loading; comma-separated. |
| `processed` | query | no | 1 for processed scans only, 0 for unprocessed. |
| `type` | query | no | On-Demand, Scheduled or API. |
| `target` | query | no | IPs or ranges the scan targeted. |
| `user_login` | query | no | Only scans launched by this user login. |
| `launched_after_datetime` | query | no | Only scans launched after this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |
| `launched_before_datetime` | query | no | Only scans launched before this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |
| `show_ags` | query | no | 1 to show the asset groups scanned. |
| `show_op` | query | no | 1 to show the option profile. |
| `show_status` | query | no | 0 to hide each scan's status. |
| `show_last` | query | no | 1 to show only the most recent scan. |

### `qualys_get_scan_results`

`GET /api/3.0/fo/scan/?action=fetch&output_format=json` · reads

Returns a finished, canceled, paused or errored scan's results as JSON: per host and QID, IP, DNS and NetBIOS names and test results; mode=extended adds protocol, port, SSL and FQDN.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `scan_ref` | query | no | Required. The scan reference, e.g. scan/987659876.19876, from list_scans. |
| `ips` | query | no | Only these IPs or ranges, comma-separated. |
| `mode` | query | no | brief (default) or extended. |

### `qualys_list_scan_schedules`

`GET /api/5.0/fo/schedule/scan/?action=list` · reads

Lists scheduled vulnerability scans, as XML, with their target, option profile, scanner, schedule and next launch.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | One schedule's ID. |
| `active` | query | no | 1 for active schedules only, 0 for deactivated. |
| `show_notifications` | query | no | 1 to show notification settings. |
| `show_cloud_details` | query | no | 1 to show cloud provider, connector and target. |

### `qualys_list_reports`

`GET /api/3.0/fo/report/?action=list` · reads

Lists the reports saved in Report Share, as XML, with ID, title, type, user, launch time, output format, size, state and expiry.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | One report's ID. |
| `state` | query | no | Running, Finished, Submitted, Canceled or Errors. |
| `user_login` | query | no | Only reports launched by this user login. |
| `expires_before_datetime` | query | no | Only reports expiring before this date. A date, YYYY-MM-DD[THH:MM:SSZ] in UTC. |

### `qualys_list_asset_groups`

`GET /api/2.0/fo/asset/group/?action=list` · reads

Lists asset groups, as XML, with ID and title; show_attributes=ALL adds owner, IPs, domains, scanners and other attributes.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | Asset group IDs, comma-separated. |
| `title` | query | no | An exact asset group title. |
| `show_attributes` | query | no | ALL, or a comma-separated list such as ID,TITLE,OWNER_USER_NAME,NETWORK_IDS. |
| `truncation_limit` | query | no | Most records per call, 1,000 by default. |

### `qualys_list_ips`

`GET /api/2.0/fo/asset/ip/?action=list` · reads

Lists the IP addresses and ranges in the subscription, as XML.

Sent on every call: `X-Requested-With: ibl.ai gateway`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ips` | query | no | Only these IPs or ranges, comma-separated. |
| `tracking_method` | query | no | IP, DNS or NETBIOS. |
| `network_id` | query | no | A custom network's ID (Network Support only). |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: Your Qualys platform's API server (Help > About in Qualys, e.g. https://qualysapi.qualys.com) and, after Authorization: Basic, the Base64 of username:password for a Qualys user with API access and a Reader role, e.g. printf 'user:password' | base64.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `QUALYS_API_KEY`; the stored definition keeps only `Authorization: Basic ${QUALYS_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `qualys_list_hosts` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/qualys/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"qualys_list_hosts","arguments":{}}}'
```

The server makes `GET /api/6.0/fo/asset/host/` on Qualys VMDR with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Qualys VMDR's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Qualys VMDR's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The Qualys API server address for their platform**, e.g. `https://qualysapi.qualys.com` (US Platform 1). The guide: the API URL "depends on the Qualys platform where your account is located … log in to your Qualys account and go to Help > About. You'll see this information under Security Operations Center (SOC)."
- **A Qualys user name and password** for a user with API access. Every tool reads; a Reader or Scanner sees only the hosts and scans in its assigned asset groups, a Manager the whole subscription (permission notes in each API's section of the guide).
- **What to enter as the key:** the Base64 of `username:password`, after the form's `Authorization: Basic `, e.g. `printf 'user:password' | base64`, as the Jira definition does.

## How sign-in works

- Basic HTTP authentication on every call, plus the header `X-Requested-With`: "The following header parameter must be included in all API calls using basic HTTP authentication and session based authentication: "X-Requested-With: <user description, like a user agent>"" (Qualys API (VM, PC) User Guide, version 10.42, December 9, 2026, p. 25, https://cdn2.qualys.com/docs/qualys-api-vmpc-user-guide.pdf).
- The pick file sends `X-Requested-With: ibl.ai gateway` as a fixed, non-secret header on every endpoint (top-level `headers`), and the key in `Authorization: Basic`.
- The guide's other sign-ins (session cookie; JWTs from the customer's identity provider once Qualys Support enables it) are not used.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Qualys VMDR** tile.
2. Enter the address, of the shape `https://qualysapi.qualys.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "qualys",
    "baseUrl": "https://qualysapi.qualys.com",
    "key": "${QUALYS_KEY}"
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

## Connect Qualys VMDR to Claude, ChatGPT, Gemini, Copilot and Grok

Once Qualys VMDR's tools are in a deployed server (here named `qualys`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/qualys/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `qualys_list_hosts` and so on, only those in the toolsets the key reaches.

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

### How to connect Qualys VMDR to Claude

#### Claude Code

```bash
claude mcp add --transport http qualys https://ontology.school.edu/<platform>/qualys/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"qualys": {"type": "http", "url": "https://ontology.school.edu/<platform>/qualys/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Qualys VMDR` and the URL `https://ontology.school.edu/<platform>/qualys/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "qualys": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/qualys/mcp",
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
      "content": "Which tools do you have from Qualys VMDR?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/qualys/mcp",
      "name": "qualys",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "qualys"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Qualys VMDR to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Qualys VMDR today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Qualys VMDR?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "qualys",
      "server_url": "https://ontology.school.edu/<platform>/qualys/mcp",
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
[mcp_servers.qualys]
url = "https://ontology.school.edu/<platform>/qualys/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Qualys VMDR to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "qualys": {
      "httpUrl": "https://ontology.school.edu/<platform>/qualys/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" qualys https://ontology.school.edu/<platform>/qualys/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Qualys VMDR?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "qualys",
      "url": "https://ontology.school.edu/<platform>/qualys/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Qualys VMDR that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Qualys VMDR to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "qualys": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/qualys/mcp",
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
copilot mcp add --transport http qualys https://ontology.school.edu/<platform>/qualys/mcp \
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
    "qualys": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/qualys/mcp",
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
    "qualys": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/qualys/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Qualys VMDR`, a description and the URL `https://ontology.school.edu/<platform>/qualys/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Qualys VMDR to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Qualys VMDR?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/qualys/mcp",
      "server_label": "qualys",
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
    server_url="https://ontology.school.edu/<platform>/qualys/mcp",
    server_label="qualys",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http qualys https://ontology.school.edu/<platform>/qualys/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.qualys]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Qualys VMDR that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Qualys VMDR to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "qualys": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/qualys/mcp",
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
    "qualys": {
      "url": "https://ontology.school.edu/<platform>/qualys/mcp",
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

- **Answers are XML** (with a DTD reference), except `get_scan_results`, which sends a fixed `output_format=json`. The host passes XML through as text.
- **Path versions.** Qualys versions each API separately and lists end-of-service dates in the guide's "API Life Cycle - EOS/EOL" chapter (pp. 18–23) and in each API's "API Version History" table. The paths used are the ones those tables mark **Active**:
  - Host List `/api/6.0/fo/asset/host/` (5.0: EOS February 2027; 2.0–4.0: EOS December 2025)
  - Host List VM Detection `/api/6.0/fo/asset/host/vm/detection/` (5.0: EOS February 2027)
  - KnowledgeBase `/api/4.0/fo/knowledge_base/vuln/` (3.0: EOS August 2026; 2.0: EOS December 2025)
  - Scan list and scan results `/api/3.0/fo/scan/` (2.0: EOS December 2025)
  - Scan schedules `/api/5.0/fo/schedule/scan/` (2.0–4.0: EOS December 2025)
  - Report list `/api/3.0/fo/report/` (2.0: EOS December 2025)
  - Asset group list `/api/2.0/fo/asset/group/` and IP list `/api/2.0/fo/asset/ip/`: the guide documents only version 2.0 and lists no end-of-service for them, and live calls returned no EOS warning (below).
- **Scanner appliances left out.** The guide documents only `/api/2.0/fo/appliance/`, but a live call to it answered "EOS Warning: This API Path … /api/2.0/fo/appliance/index.php will be EOS in 62 days … Please use new API path … /api/3.0/fo/appliance/index.php", a version the guide does not describe, so no appliance tool was written.
- **action is fixed.** Each Qualys resource takes an `action` query value; every tool sends its own (`list`, or `fetch` for scan results) as a fixed value. `list_scans` and `get_scan_results` share the path `/api/3.0/fo/scan/` with different actions.
- **Paging.** Host, detection and asset-group lists return 1,000 records by default (`truncation_limit`); when there are more, the XML carries a `WARNING` with the next page's URL, which uses `id_min`.
- **Scan list window.** Without launch dates, `list_scans` returns scans from the past 30 days.
- **Comma lists** (`ids`, `ips`, `qids`, `severities`, `status`) take several values in one string.

## What was verified and how

- **Every path, action and parameter** was read in Qualys's own VM/PC API user guide (version 10.42, PDF linked above): Host List V6.0 (pp. 1082 ff.), Host List VM Detection V6.0 (pp. 1265 ff.), KnowledgeBase V4.0 (p. 510), Scan List V3.0 (pp. 41–42, with "Scan List Parameters", p. 124), scan fetch (the V3.0 sample `…/api/3.0/fo/scan/index.php?action=fetch&scan_ref=…&output_format=json`, and the fetch parameters `scan_ref`, `ips`, `mode`, `output_format`, pp. 56–57), Scan Schedule list V5.0 (p. 99), Report List V3.0 (pp. 1001 ff.), Asset Group List (p. 1332), IP List (p. 984).
- `node scripts/library.mjs qualys --check` passes with 9 endpoints. There is no Qualys OpenAPI document; all tools are hand-written `extra` entries.
- **Live, no credentials, 2026-12-26**, against `https://qualysapi.qualys.com`, each of the 9 tools' paths with its fixed `action`:
  - **without** `X-Requested-With`: every one answered **302** (body "Please see: /qwebhelp/fo_portal/api/notification1.htm");
  - **with** `X-Requested-With: ibl.ai gateway`: every one answered **401** with `SIMPLE_RETURN` "Bad Login/Password", none with an EOS warning;
  - a made-up path (`/api/9.0/fo/zzz/?action=list`) with the header answered **404**, so the 401s show the 9 paths exist and stop at the sign-in.
  - Earlier the same day, `/api/2.0/fo/asset/host/` answered with an EOS warning naming `/api/5.0/`; the guide marks 6.0 Active, and the 6.0 path answered without a warning.
- **No call returned data.** No Qualys account was used.

## Not verified

- Any response body; any call with credentials.
- That an authenticated call accepts the value `ibl.ai gateway` (the guide allows any "user description, like a user agent"; the unauthenticated check accepted it).
- The JSON shape of `get_scan_results` (the guide links a separate "Scan Results JSON" page, not read).
- The `/api/3.0/fo/appliance/` API the live warning recommends.

## Free test access

Qualys offers a free trial from its website (https://www.qualys.com/free-trial/ , not opened); whether trial accounts include API access was not checked. Nothing was signed up for. There is no public sandbox API.

## Host support needed

None. The fixed `X-Requested-With` header and the Basic header sign-in are both supported.
