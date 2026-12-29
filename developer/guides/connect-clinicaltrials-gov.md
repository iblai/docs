# How to connect ClinicalTrials.gov to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/clinicaltrials-gov.md`](https://github.com/iblai/ontology/blob/main/docs/systems/clinicaltrials-gov.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/clinicaltrials-gov.png" alt="ClinicalTrials.gov logo" width="56" height="56">

ibl.ai/ontology serves ClinicalTrials.gov as 9 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read ClinicalTrials.gov with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The ClinicalTrials.gov tile picked under Systems, beside the HTTP API form it fills: name `clinicaltrials-gov`, base URL `https://clinicaltrials.gov/api/v2`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/clinicaltrials-gov.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_studies` | `GET /studies` | Searches registered clinical studies by condition, intervention, place, sponsor, outcome or free text, with filters on overall status and distance from a point; returns a page and a nextPageToken while more remain. |
| `get_study` | `GET /studies/{nctId}` | Returns one study by its NCT number (NCT01234567): its protocol, eligibility, locations, contacts and, where posted, results. |
| `get_data_model` | `GET /studies/metadata` | Returns the study data model: every field's name, piece name and type, which fields and sort may name. |
| `list_search_areas` | `GET /studies/search-areas` | Lists the search areas behind each query.* parameter and the fields each one searches. |
| `list_enums` | `GET /studies/enums` | Lists every enumerated field's allowed values, e.g. the overall statuses filter.overallStatus takes. |
| `get_size_stats` | `GET /stats/size` | Returns statistics on study record sizes: the total count, average size and the largest studies. |
| `get_field_value_stats` | `GET /stats/field/values` | Returns the most frequent values of given fields across all studies, with counts, e.g. fields=Phase or OverallStatus. |
| `get_field_size_stats` | `GET /stats/field/sizes` | Returns how many items list fields hold across studies, e.g. how many locations or conditions studies list. |
| `get_version` | `GET /version` | Returns the API version and the date the study data was last refreshed. |

In a deployment each tool's name starts with the system's, e.g. `clinicaltrials_gov_search_studies`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `clinicaltrials_gov_search_studies`

`GET /studies` · reads

Searches registered clinical studies by condition, intervention, place, sponsor, outcome or free text, with filters on overall status and distance from a point; returns a page and a nextPageToken while more remain.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query.cond` | query | no | "Conditions or disease" query in Essie expression syntax. See "ConditionSearch Area" on Search Areas for more details. |
| `query.term` | query | no | "Other terms" query in Essie expression syntax. See "BasicSearch Area" on Search Areas for more details. |
| `query.locn` | query | no | "Location terms" query in Essie expression syntax. See "LocationSearch Area" on Search Areas for more details. |
| `query.titles` | query | no | "Title / acronym" query in Essie expression syntax. See "TitleSearch Area" on Search Areas for more details. |
| `query.intr` | query | no | "Intervention / treatment" query in Essie expression syntax. See "InterventionSearch Area" on Search Areas for more details. |
| `query.outc` | query | no | "Outcome measure" query in Essie expression syntax. See "OutcomeSearch Area" on Search Areas for more details. |
| `query.spons` | query | no | "Sponsor / collaborator" query in Essie expression syntax. See "SponsorSearch Area" on Search Areas for more details. |
| `query.lead` | query | no | Searches in "LeadSponsorName" field. See Study Data Structure for more details. The query is in Essie expression syntax. |
| `query.id` | query | no | "Study IDs" query in Essie expression syntax. See "IdSearch Area" on Search Areas for more details. |
| `filter.overallStatus` | query | no | Filter by comma- or pipe-separated list of statuses |
| `filter.geo` | query | no | Filter by geo-function. Currently only distance function is supported. Format: `distance(latitude,longitude,distance)` |
| `filter.ids` | query | no | Filter by comma- or pipe-separated list of NCT IDs (a.k.a. ClinicalTrials.gov identifiers). The provided IDs will be searched in NCTId and NCTIdAlias fields. |
| `filter.advanced` | query | no | Filter by query in Essie expression syntax |
| `fields` | query | no | If specified, must be non-empty comma- or pipe-separated list of fields to return. If unspecified, all fields will be returned. Order of the fields does not matter. For `csv` format, specify list of columns. The column names are available on CSV Download. For `jso |
| `sort` | query | no | Comma- or pipe-separated list of sorting options of the studies. The returning studies are not sorted by default for a performance reason. Every list item contains a field/piece name and an optional sort direction (`asc` for ascending or `desc` for descending) after colon character. All piece and fi |
| `countTotal` | query | no | Count total number of studies in all pages and return `totalCount` field with first page, if `true`. For CSV, the result can be found in `x-total-count` response header. The parameter is ignored for the subsequent pages. |
| `pageSize` | query | no | Page size is maximum number of studies to return in response. It does not have to be the same for every page. If not specified or set to 0, the default value will be used. It will be coerced down to 1,000, if greater than that. |
| `pageToken` | query | no | Token to get next page. Set it to a `nextPageToken` value returned with the previous page in JSON format. For CSV, it can be found in `x-next-page-token` response header. Do not specify it for first page. |

### `clinicaltrials_gov_get_study`

`GET /studies/{nctId}` · reads

Returns one study by its NCT number (NCT01234567): its protocol, eligibility, locations, contacts and, where posted, results.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `nctId` | path | yes | NCT Number of a study. If found in NCTIdAlias field, 301 HTTP redirect to the actual study will be returned. |
| `fields` | query | no | If specified, must be non-empty comma- or pipe-separated list of fields to return. If unspecified, all fields will be returned. Order of the fields does not matter. For `csv` format, specify list of columns. The column names are available on CSV Download. For `jso |
| `markupFormat` | query | no | Format of `markup` type fields: * `markdown`- [markdown](https://spec.commonmark.org/0.28/) format * `legacy`- compatible with classic PRS Applicable only to `json` format. |

### `clinicaltrials_gov_get_data_model`

`GET /studies/metadata` · reads

Returns the study data model: every field's name, piece name and type, which fields and sort may name.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `includeIndexedOnly` | query | no | Include indexed-only fields, if `true` |
| `includeHistoricOnly` | query | no | Include fields available only in historic data, if `true` |

### `clinicaltrials_gov_list_search_areas`

`GET /studies/search-areas` · reads

Lists the search areas behind each query.* parameter and the fields each one searches.

It takes no parameters.

### `clinicaltrials_gov_list_enums`

`GET /studies/enums` · reads

Lists every enumerated field's allowed values, e.g. the overall statuses filter.overallStatus takes.

It takes no parameters.

### `clinicaltrials_gov_get_size_stats`

`GET /stats/size` · reads

Returns statistics on study record sizes: the total count, average size and the largest studies.

It takes no parameters.

### `clinicaltrials_gov_get_field_value_stats`

`GET /stats/field/values` · reads

Returns the most frequent values of given fields across all studies, with counts, e.g. fields=Phase or OverallStatus.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fields` | query | no | Filter by piece names or field paths of leaf fields. See Data Structure for the available values. If specified, must be non-empty comma- or pipe-separated list of fields to return. |
| `types` | query | no | Filter by field types |

### `clinicaltrials_gov_get_field_size_stats`

`GET /stats/field/sizes` · reads

Returns how many items list fields hold across studies, e.g. how many locations or conditions studies list.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `fields` | query | no | Filter by piece names or field paths of leaf fields. See Data Structure for the available values. If specified, must be non-empty comma- or pipe-separated list of fields to return. If unspecified, all available stats will be returned. |

### `clinicaltrials_gov_get_version`

`GET /version` · reads

Returns the API version and the date the study data was last refreshed.

It takes no parameters.

## How does the server sign in?

The API takes no key.

What to have ready: No key: the ClinicalTrials.gov API is public and takes none.

What the form asks for once the tile is picked:

- **Upstream Auth Header** stays empty: the API takes no key.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `clinicaltrials_gov_get_study` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"clinicaltrials_gov_get_study","arguments":{"nctId":"NCT04280705","fields":"NCTId,BriefTitle,OverallStatus"}}}'
```

The server makes `GET /studies/{nctId}` on ClinicalTrials.gov with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<ClinicalTrials.gov's JSON answer, as text>"
      }
    ]
  }
}
```

Recorded answer: the ACTT trial, NCT04280705, with status COMPLETED, in the live read of 2026-12-26 recorded below.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

Nothing. The ClinicalTrials.gov API v2 is public, takes no key and no account. The base URL is fixed: `https://clinicaltrials.gov/api/v2`. Reference: https://clinicaltrials.gov/data-api/api

## How sign-in works

There is no sign-in. The definition's auth is an empty header (`{"header": ""}`), so the host sends nothing extra.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **ClinicalTrials.gov** tile.
2. Enter the address (`https://clinicaltrials.gov/api/v2` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "clinicaltrials-gov"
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

## Connect ClinicalTrials.gov to Claude, ChatGPT, Gemini, Copilot and Grok

Once ClinicalTrials.gov's tools are in a deployed server (here named `clinicaltrials-gov`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/clinicaltrials-gov/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `clinicaltrials_gov_search_studies` and so on, only those in the toolsets the key reaches.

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

### How to connect ClinicalTrials.gov to Claude

#### Claude Code

```bash
claude mcp add --transport http clinicaltrials-gov https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"clinicaltrials-gov": {"type": "http", "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `ClinicalTrials.gov` and the URL `https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "clinicaltrials-gov": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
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
      "content": "Which tools do you have from ClinicalTrials.gov?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
      "name": "clinicaltrials-gov",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "clinicaltrials-gov"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect ClinicalTrials.gov to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect ClinicalTrials.gov today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ClinicalTrials.gov?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "clinicaltrials_gov",
      "server_url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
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
[mcp_servers.clinicaltrials_gov]
url = "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect ClinicalTrials.gov to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "clinicaltrials-gov": {
      "httpUrl": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" clinicaltrials-gov https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ClinicalTrials.gov?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "clinicaltrials_gov",
      "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting ClinicalTrials.gov that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect ClinicalTrials.gov to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "clinicaltrials-gov": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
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
copilot mcp add --transport http clinicaltrials-gov https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp \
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
    "clinicaltrials-gov": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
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
    "clinicaltrials-gov": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `ClinicalTrials.gov`, a description and the URL `https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect ClinicalTrials.gov to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from ClinicalTrials.gov?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
      "server_label": "clinicaltrials_gov",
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
    server_url="https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
    server_label="clinicaltrials_gov",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http clinicaltrials-gov https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.clinicaltrials_gov]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting ClinicalTrials.gov that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect ClinicalTrials.gov to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "clinicaltrials-gov": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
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
    "clinicaltrials-gov": {
      "url": "https://ontology.school.edu/<platform>/clinicaltrials-gov/mcp",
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

- **Paging.** `search_studies` returns a page of studies and a `nextPageToken` while more remain; the next call passes it as `pageToken` with every other parameter unchanged except `countTotal`, `pageSize` and `pageToken` (stated in the OpenAPI document's description of `GET /studies`). The last page has no token.
- **countTotal=true** adds `totalCount` to the first page only.
- **fields** trims each study to the named pieces (e.g. `NCTId,BriefTitle,OverallStatus`); without it each study is the full record, which can be large (the average record is about 17 KB, per `get_size_stats`).
- **Query syntax.** `query.*` parameters take Essie expressions; if a query holds only NCT IDs, the filters are ignored (OpenAPI document).
- **filter.geo** takes `distance(lat,lon,radius)`, e.g. `distance(40.7,-74.0,10mi)`.
- **Rate limits:** none stated in the OpenAPI document; none hit during testing.
- **Version:** the document is API version 2.0.5; `get_version` returns the version and the data timestamp.

## What was verified and how

- **Source:** every tool is cut from the vendor's own OpenAPI 3.0.3 document, https://clinicaltrials.gov/api/oas/v2 (version 2.0.5). The document holds nine operations; the definition uses all nine. `node scripts/library.mjs clinicaltrials-gov --check` passes.
- **Live reads, no credentials, 2026-12-26, all against https://clinicaltrials.gov/api/v2 — 9 of 9 tools returned data:**
  - `search_studies`: `GET /studies?query.cond=asthma&filter.overallStatus=RECRUITING&pageSize=2&countTotal=true&fields=NCTId,BriefTitle` answered `totalCount: 381` and two studies; a second call with the returned `pageToken` returned the next page; `filter.geo=distance(40.7,-74.0,10mi)` answered `totalCount: 28208`.
  - `get_study`: `GET /studies/NCT04280705?fields=NCTId,BriefTitle,OverallStatus` answered the ACTT trial, status COMPLETED.
  - `get_data_model`: `GET /studies/metadata` answered the field tree (protocolSection and children).
  - `list_search_areas`: `GET /studies/search-areas` answered the areas (BasicSearch and others).
  - `list_enums`: `GET /studies/enums` answered enum types (OrgStudyIdType and others).
  - `get_size_stats`: `GET /stats/size` answered `totalStudies: 617293`, `averageSizeBytes`, `percentiles`, `ranges`, `largestStudies`.
  - `get_field_value_stats`: `GET /stats/field/values?fields=Phase` answered the phase counts.
  - `get_field_size_stats`: `GET /stats/field/sizes?fields=Condition` answered list-size counts.
  - `get_version`: `GET /version` answered `apiVersion 2.0.5`, `dataTimestamp 2026-12-22T10:00:05`.

## Not verified

- Parameters not exercised live: `query.locn`, `query.titles`, `query.intr`, `query.outc`, `query.spons`, `query.lead`, `query.id`, `filter.ids`, `filter.advanced`, `sort`, `markupFormat`, `includeIndexedOnly`, `includeHistoricOnly`, `types`. Their names come from the OpenAPI document.
- No published rate limit was found.

## Free test access

Free and open: https://clinicaltrials.gov/api/v2/version answers without any account.

## Vendor documents the tools were cut from

- https://clinicaltrials.gov/api/oas/v2 (version 2.0.5)
