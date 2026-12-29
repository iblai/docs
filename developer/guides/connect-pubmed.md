# How to connect PubMed (NCBI E-utilities) to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/pubmed.md`](https://github.com/iblai/ontology/blob/main/docs/systems/pubmed.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/pubmed.png" alt="PubMed (NCBI E-utilities) logo" width="56" height="56">

ibl.ai/ontology serves PubMed (NCBI E-utilities) as 14 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read PubMed (NCBI E-utilities) with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The PubMed (NCBI E-utilities) tile picked under Systems, beside the HTTP API form it fills: name `pubmed`, base URL `https://eutils.ncbi.nlm.nih.gov`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/pubmed.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_articles` | `GET /entrez/eutils/esearch.fcgi?db=pubmed&retmode=json` | Searches PubMed with PubMed's query syntax (e.g. asthma[mh] AND children[tiab]) and returns the matching PMIDs and the total count; get_summaries or fetch_abstracts reads them. |
| `get_summaries` | `GET /entrez/eutils/esummary.fcgi?db=pubmed&retmode=json` | Returns each article's summary: title, authors, journal, publication dates, DOI and other IDs, publication types. |
| `fetch_abstracts` | `GET /entrez/eutils/efetch.fcgi?db=pubmed&rettype=abstract&retmode=text` | Returns articles as plain text as PubMed shows them: citation, title, authors with affiliations, abstract and IDs. |
| `fetch_records` | `GET /entrez/eutils/efetch.fcgi?db=pubmed&retmode=xml` | Returns the full PubMed XML records: abstract sections, MeSH headings, keywords, affiliations, grants, publication types and references where deposited. |
| `find_similar_articles` | `GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pubmed&cmd=neighbor_score&retmode=json` | Lists articles PubMed computes as similar to each given article, with a score, highest first. |
| `find_citing_articles` | `GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pubmed&linkname=pubmed_pubmed_citedin&retmode=json` | Lists the PubMed articles that cite a given article, as PMIDs (citations PubMed Central knows of). |
| `find_references` | `GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pubmed&linkname=pubmed_pubmed_refs&retmode=json` | Lists the PubMed articles a given article cites, as PMIDs, where its reference list was deposited. |
| `find_pmc_articles` | `GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pmc&linkname=pubmed_pmc&retmode=json` | Returns the PubMed Central IDs of the free full-text copies of given articles, where one exists. |
| `get_full_text_links` | `GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&cmd=prlinks&retmode=json` | Returns the publisher and other full-text links for given articles, each with its provider and whether access is free or paid. |
| `get_database_info` | `GET /entrez/eutils/einfo.fcgi?db=pubmed&retmode=json` | Returns PubMed's record count, last update and its search fields and link names, which search_articles' [field] tags may use. |
| `spell_check` | `GET /entrez/eutils/espell.fcgi?db=pubmed` | Returns PubMed's spelling suggestion for a query, as XML in CorrectedQuery. |
| `match_citations` | `GET /entrez/eutils/ecitmatch.cgi?db=pubmed&retmode=xml` | Finds the PMIDs of citations given as journal\|year\|volume\|first page\|author\|your key\|, one per line; each line comes back with the PMID added. |
| `search_pmc` | `GET /entrez/eutils/esearch.fcgi?db=pmc&retmode=json` | Searches the full text of PubMed Central's free articles and returns PMC IDs and the total count. |
| `fetch_pmc_article` | `GET /entrez/eutils/efetch.fcgi?db=pmc` | Returns a PubMed Central article's full text as JATS XML: body sections, figures' captions, tables and references. |

In a deployment each tool's name starts with the system's, e.g. `pubmed_search_articles`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `pubmed_search_articles`

`GET /entrez/eutils/esearch.fcgi?db=pubmed&retmode=json` · reads

Searches PubMed with PubMed's query syntax (e.g. asthma[mh] AND children[tiab]) and returns the matching PMIDs and the total count; get_summaries or fetch_abstracts reads them.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `term` | query | no | The query, in PubMed syntax: words, [field] tags, AND, OR, NOT. |
| `field` | query | no | A search field the whole term is limited to, e.g. title or mesh. |
| `sort` | query | no | relevance, pub_date, Author or JournalName; most recently added first when left out. |
| `datetype` | query | no | The date mindate, maxdate and reldate apply to: pdat (published), edat (Entrez), crdt (created) or mhda (MeSH). |
| `reldate` | query | no | Only items dated in the last this many days. |
| `mindate` | query | no | The first date, YYYY, YYYY/MM or YYYY/MM/DD; needs maxdate. |
| `maxdate` | query | no | The last date, in the same form; needs mindate. |
| `retstart` | query | no | The offset of the first PMID returned, from 0. |
| `retmax` | query | no | PMIDs to return, 20 by default; PubMed returns only the first 9,999 of a search, whatever retstart says. |
| `rettype` | query | no | count to return only the count. |

### `pubmed_get_summaries`

`GET /entrez/eutils/esummary.fcgi?db=pubmed&retmode=json` · reads

Returns each article's summary: title, authors, journal, publication dates, DOI and other IDs, publication types.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |
| `retstart` | query | no | — |
| `retmax` | query | no | — |

### `pubmed_fetch_abstracts`

`GET /entrez/eutils/efetch.fcgi?db=pubmed&rettype=abstract&retmode=text` · reads

Returns articles as plain text as PubMed shows them: citation, title, authors with affiliations, abstract and IDs.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |

### `pubmed_fetch_records`

`GET /entrez/eutils/efetch.fcgi?db=pubmed&retmode=xml` · reads

Returns the full PubMed XML records: abstract sections, MeSH headings, keywords, affiliations, grants, publication types and references where deposited.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |
| `retstart` | query | no | — |
| `retmax` | query | no | — |

### `pubmed_find_similar_articles`

`GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pubmed&cmd=neighbor_score&retmode=json` · reads

Lists articles PubMed computes as similar to each given article, with a score, highest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |

### `pubmed_find_citing_articles`

`GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pubmed&linkname=pubmed_pubmed_citedin&retmode=json` · reads

Lists the PubMed articles that cite a given article, as PMIDs (citations PubMed Central knows of).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |

### `pubmed_find_references`

`GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pubmed&linkname=pubmed_pubmed_refs&retmode=json` · reads

Lists the PubMed articles a given article cites, as PMIDs, where its reference list was deposited.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |

### `pubmed_find_pmc_articles`

`GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pmc&linkname=pubmed_pmc&retmode=json` · reads

Returns the PubMed Central IDs of the free full-text copies of given articles, where one exists.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |

### `pubmed_get_full_text_links`

`GET /entrez/eutils/elink.fcgi?dbfrom=pubmed&cmd=prlinks&retmode=json` · reads

Returns the publisher and other full-text links for given articles, each with its provider and whether access is free or paid.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PubMed IDs (PMIDs), comma-separated, e.g. 33301246,32109013. |

### `pubmed_get_database_info`

`GET /entrez/eutils/einfo.fcgi?db=pubmed&retmode=json` · reads

Returns PubMed's record count, last update and its search fields and link names, which search_articles' [field] tags may use.

It takes no parameters.

### `pubmed_spell_check`

`GET /entrez/eutils/espell.fcgi?db=pubmed` · reads

Returns PubMed's spelling suggestion for a query, as XML in CorrectedQuery.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `term` | query | no | The query to check. |

### `pubmed_match_citations`

`GET /entrez/eutils/ecitmatch.cgi?db=pubmed&retmode=xml` · reads

Finds the PMIDs of citations given as journal|year|volume|first page|author|your key|, one per line; each line comes back with the PMID added.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `bdata` | query | no | Citations as journal_title\|year\|volume\|first_page\|author_name\|your_key\| with a %0D between citations, e.g. proc natl acad sci u s a\|1991\|88\|3248\|mann bj\|Art1\|. |

### `pubmed_search_pmc`

`GET /entrez/eutils/esearch.fcgi?db=pmc&retmode=json` · reads

Searches the full text of PubMed Central's free articles and returns PMC IDs and the total count.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `term` | query | no | The query, in Entrez syntax. |
| `field` | query | no | A search field the whole term is limited to. |
| `datetype` | query | no | The date mindate and maxdate apply to, e.g. pdat. |
| `mindate` | query | no | The first date, YYYY, YYYY/MM or YYYY/MM/DD; needs maxdate. |
| `maxdate` | query | no | The last date; needs mindate. |
| `retstart` | query | no | The offset of the first ID returned, from 0. |
| `retmax` | query | no | IDs to return, 20 by default. |

### `pubmed_fetch_pmc_article`

`GET /entrez/eutils/efetch.fcgi?db=pmc` · reads

Returns a PubMed Central article's full text as JATS XML: body sections, figures' captions, tables and references.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | PMC IDs without the PMC prefix, e.g. 7745181, comma-separated. |

## How does the server sign in?

The API takes no key.

What to have ready: No key: the E-utilities are public. Without a key NCBI allows three requests a second; an NCBI account's API key raises that to ten, but the host does not send one here.

What the form asks for once the tile is picked:

- **Upstream Auth Header** stays empty: the API takes no key.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `pubmed_search_articles` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/pubmed/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"pubmed_search_articles","arguments":{"term":"crispr sickle cell","retmax":"3","sort":"relevance","datetype":"pdat","mindate":"2023","maxdate":"2025"}}}'
```

The server makes `GET /entrez/eutils/esearch.fcgi` on PubMed (NCBI E-utilities) with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<PubMed (NCBI E-utilities)'s JSON answer, as text>"
      }
    ]
  }
}
```

Recorded answer: an ESearch result with `count` 255 and three PMIDs, in the live read of 2026-12-26 recorded below.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

Nothing for normal use. The E-utilities at `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/` are public and answer without a key.

An optional API key raises the limit from three to ten requests a second. It comes from an NCBI account: sign in, click the username at the top right of any NCBI page to open Settings, and under "API Key Management" click "Create an API Key"; one key per account. Source: https://ncbiinsights.ncbi.nlm.nih.gov/2017/11/02/new-api-keys-for-the-e-utilities/

## How sign-in works

There is none in this definition: auth is an empty header. NCBI takes its key only as the `api_key` query parameter, never a header. The host could send it with `{"query": "api_key"}`, but that would make a key mandatory for every customer, so the definition leaves it out; a customer with heavy use can switch the auth to `{"query": "api_key"}`.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **PubMed (NCBI E-utilities)** tile.
2. Enter the address (`https://eutils.ncbi.nlm.nih.gov` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "pubmed"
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

## Connect PubMed (NCBI E-utilities) to Claude, ChatGPT, Gemini, Copilot and Grok

Once PubMed (NCBI E-utilities)'s tools are in a deployed server (here named `pubmed`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/pubmed/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `pubmed_search_articles` and so on, only those in the toolsets the key reaches.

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

### How to connect PubMed (NCBI E-utilities) to Claude

#### Claude Code

```bash
claude mcp add --transport http pubmed https://ontology.school.edu/<platform>/pubmed/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"pubmed": {"type": "http", "url": "https://ontology.school.edu/<platform>/pubmed/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `PubMed (NCBI E-utilities)` and the URL `https://ontology.school.edu/<platform>/pubmed/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "pubmed": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/pubmed/mcp",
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
      "content": "Which tools do you have from PubMed (NCBI E-utilities)?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/pubmed/mcp",
      "name": "pubmed",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "pubmed"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect PubMed (NCBI E-utilities) to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect PubMed (NCBI E-utilities) today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PubMed (NCBI E-utilities)?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "pubmed",
      "server_url": "https://ontology.school.edu/<platform>/pubmed/mcp",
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
[mcp_servers.pubmed]
url = "https://ontology.school.edu/<platform>/pubmed/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect PubMed (NCBI E-utilities) to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "pubmed": {
      "httpUrl": "https://ontology.school.edu/<platform>/pubmed/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" pubmed https://ontology.school.edu/<platform>/pubmed/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PubMed (NCBI E-utilities)?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "pubmed",
      "url": "https://ontology.school.edu/<platform>/pubmed/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting PubMed (NCBI E-utilities) that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect PubMed (NCBI E-utilities) to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "pubmed": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/pubmed/mcp",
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
copilot mcp add --transport http pubmed https://ontology.school.edu/<platform>/pubmed/mcp \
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
    "pubmed": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/pubmed/mcp",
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
    "pubmed": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/pubmed/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `PubMed (NCBI E-utilities)`, a description and the URL `https://ontology.school.edu/<platform>/pubmed/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect PubMed (NCBI E-utilities) to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from PubMed (NCBI E-utilities)?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/pubmed/mcp",
      "server_label": "pubmed",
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
    server_url="https://ontology.school.edu/<platform>/pubmed/mcp",
    server_label="pubmed",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http pubmed https://ontology.school.edu/<platform>/pubmed/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.pubmed]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting PubMed (NCBI E-utilities) that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect PubMed (NCBI E-utilities) to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "pubmed": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/pubmed/mcp",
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
    "pubmed": {
      "url": "https://ontology.school.edu/<platform>/pubmed/mcp",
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

- **One host, fixed values.** Every tool calls one of `esearch.fcgi`, `esummary.fcgi`, `efetch.fcgi`, `elink.fcgi`, `einfo.fcgi`, `espell.fcgi` or `ecitmatch.cgi`; the database (`db=pubmed` or `db=pmc`), the link (`linkname`, `cmd`) and the format (`retmode`, `rettype`) are `fixed` values the agent never sees.
- **Formats.** ESearch, ESummary, ELink and EInfo are asked for JSON. EFetch for PubMed answers text (`fetch_abstracts`) or XML (`fetch_records`); `fetch_pmc_article` answers JATS XML; `spell_check` answers XML only; `match_citations` answers pipe-separated text.
- **Paging stops at 9,999.** `search_articles` returns up to `retmax` PMIDs (20 by default) from `retstart`, but PubMed serves only the first 9,999 PMIDs of any search: live, `retmax=20000` answered 9,999 IDs with "Restrictions achieved. start and count adjusted to 0, 9999", and `retstart=9998&retmax=5` answered one ID. The NLM page's 100,000 ceiling no longer holds for PubMed; narrow the query (dates) instead. ESummary and EFetch take at most 10,000 IDs.
- **sort** values that work were found live: `relevance`, `pub_date`, `Author`, `JournalName`. `journal` and `title` (listed on the NLM page) answered "Unknown sort schema ... ignored".
- **Rate limit:** three requests a second per IP without a key; ten with one (NCBI Insights post above). NCBI also asks large jobs to run on weekends or 9 PM–5 AM Eastern on weekdays.
- **`tool` and `email`** parameters are encouraged by NCBI; the definition does not send them.

## What was verified and how

- **No OpenAPI document exists**; every tool is an `extra` checked against the parameter reference. NCBI's own book (https://www.ncbi.nlm.nih.gov/books/NBK25499/) answered with a browser-check page to automated requests and was not read. Parameters were checked against NLM's E-utilities page, https://www.nlm.nih.gov/dataguide/eutilities/utilities.html (which says it is no longer updated), and every tool was then called live.
- `node scripts/library.mjs pubmed --check` passes.
- **Live reads, no key, 2026-12-26 — 14 of 14 tools returned data:**
  - `search_articles`: `esearch.fcgi?db=pubmed&retmode=json&term=crispr+sickle+cell&retmax=3&sort=relevance&datetype=pdat&mindate=2023&maxdate=2025` answered `count 255` and three PMIDs.
  - `get_summaries`: `esummary.fcgi?db=pubmed&retmode=json&id=33301246,32109013` answered both summaries.
  - `fetch_abstracts`: `efetch.fcgi?db=pubmed&rettype=abstract&retmode=text&id=33301246` answered the citation and abstract.
  - `fetch_records`: `efetch.fcgi?db=pubmed&retmode=xml&id=33301246` answered a PubmedArticleSet.
  - `find_similar_articles`: `elink.fcgi?dbfrom=pubmed&db=pubmed&cmd=neighbor_score&retmode=json&id=33301246` answered scored links.
  - `find_citing_articles`: `linkname=pubmed_pubmed_citedin` answered a list of citing PMIDs.
  - `find_references`: `linkname=pubmed_pubmed_refs` answered seven PMIDs (this link name is not on the NLM page; it works).
  - `find_pmc_articles`: `db=pmc&linkname=pubmed_pmc` answered PMC 7745181.
  - `get_full_text_links`: `cmd=prlinks&retmode=json` answered provider links (NEJM via Atypon, PMC).
  - `get_database_info`: `einfo.fcgi?db=pubmed&retmode=json` answered count 41,641,623 and the field list.
  - `spell_check`: `espell.fcgi?db=pubmed&term=asthmaa+childen` answered CorrectedQuery "asthma children".
  - `match_citations`: `ecitmatch.cgi?db=pubmed&retmode=xml&bdata=proc+natl+acad+sci+u+s+a|1991|88|3248|mann+bj|Art1|` answered PMID 2014248.
  - `search_pmc`: `esearch.fcgi?db=pmc&retmode=json&term=crispr+sickle+cell&retmax=2` answered count 6330.
  - `fetch_pmc_article`: `efetch.fcgi?db=pmc&id=7757073` answered a pmc-articleset with the article.

## Not verified

- NCBI's own E-utilities reference (NBK25499) was not read: it is behind a browser check for automated clients. The NLM page used instead says it is no longer maintained.
- `retmax` above 10,000 on ESearch, `reldate`, `field` and `rettype=count` were not exercised live.
- The api_key path was not tried (no key was made).

## Free test access

No account needed: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/einfo.fcgi?db=pubmed&retmode=json answers openly. A free NCBI account (https://account.ncbi.nlm.nih.gov/) gives an API key.
