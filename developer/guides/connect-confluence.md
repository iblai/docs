# How to connect Confluence Cloud to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/confluence.md`](https://github.com/iblai/ontology/blob/main/docs/systems/confluence.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/confluence.png" alt="Confluence Cloud logo" width="56" height="56">

ibl.ai/ontology serves Confluence Cloud as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Confluence Cloud with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Confluence Cloud tile picked under Systems, beside the HTTP API form it fills: name `confluence`, a base URL of the shape `https://acme.atlassian.net`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/confluence.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search` | `GET /wiki/rest/api/search` | Searches pages, blog posts and attachments with CQL, e.g. type = page AND space = OPS AND text ~ "onboarding"; each result carries an excerpt and the content’s ID. |
| `list_spaces` | `GET /wiki/api/v2/spaces` | Lists the spaces the account can see, with each one’s ID and key. |
| `get_space` | `GET /wiki/api/v2/spaces/{id}` | Returns one space by its numeric ID, with its homepage ID. |
| `list_space_pages` | `GET /wiki/api/v2/spaces/{id}/pages` | Lists the pages in a space; depth=root gives only its top-level pages. |
| `list_pages` | `GET /wiki/api/v2/pages` | Lists pages, filtered by space IDs, an exact title or status. |
| `get_page` | `GET /wiki/api/v2/pages/{id}` | Returns one page; body-format=storage gives its body, and its version number is what update_page needs. |
| `list_child_pages` | `GET /wiki/api/v2/pages/{id}/children` | Lists a page’s direct child pages. |
| `list_page_ancestors` | `GET /wiki/api/v2/pages/{id}/ancestors` | Lists a page’s ancestors, for its place in the page tree. |
| `list_page_versions` | `GET /wiki/api/v2/pages/{id}/versions` | Lists a page’s versions: who edited it and when. |
| `list_page_comments` | `GET /wiki/api/v2/pages/{id}/footer-comments` | Lists the comments at the foot of a page. |
| `list_page_labels` | `GET /wiki/api/v2/pages/{id}/labels` | Lists a page’s labels. |
| `list_blog_posts` | `GET /wiki/api/v2/blogposts` | Lists blog posts, filtered by space IDs or an exact title. |
| `create_page` | `POST /wiki/api/v2/pages` | Creates a page. Body: {"spaceId", "status": "current", "title", "parentId", "body": {"representation": "storage", "value": "
…
"}}. |
| `update_page` | `PUT /wiki/api/v2/pages/{id}` | Replaces a page’s title and body. Body: {"id", "status": "current", "title", "body": {"representation": "storage", "value"}, "version": {"number": the current number plus one}}. |
| `add_page_comment` | `POST /wiki/api/v2/footer-comments` | Adds a comment to a page. Body: {"pageId", "body": {"representation": "storage", "value": "
…
"}}. |

In a deployment each tool's name starts with the system's, e.g. `confluence_search`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `confluence_search`

`GET /wiki/rest/api/search` · reads

Searches pages, blog posts and attachments with CQL, e.g. type = page AND space = OPS AND text ~ "onboarding"; each result carries an excerpt and the content’s ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `cql` | query | no | The CQL query to be used for the search. See [Advanced Searching using CQL](https://developer.atlassian.com/cloud/confluence/advanced-searching-using-cql/) for instructions on how to build a CQL query. |
| `limit` | query | no | The maximum number of content objects to return per page. Note, this may be restricted by fixed system limits. |
| `cursor` | query | no | Pointer to a set of search results, returned as part of the `next` or `prev` URL from the previous search call. |
| `excerpt` | query | no | The excerpt strategy to apply to the result |

### `confluence_list_spaces`

`GET /wiki/api/v2/spaces` · reads

Lists the spaces the account can see, with each one’s ID and key.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `keys` | query | no | Filter the results to spaces based on their keys. Multiple keys can be specified as a comma-separated list. |
| `type` | query | no | Filter the results to spaces based on their type. |
| `status` | query | no | Filter the results to spaces based on their status. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of spaces per result to return. If more results exist, use the `Link` response header to retrieve a relative URL that will return the next set of results. |

### `confluence_get_space`

`GET /wiki/api/v2/spaces/{id}` · reads

Returns one space by its numeric ID, with its homepage ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the space to be returned. |
| `description-format` | query | no | The content format type to be returned in the `description` field of the response. If available, the representation will be available under a response field of the same name under the `description` field. |

### `confluence_list_space_pages`

`GET /wiki/api/v2/spaces/{id}/pages` · reads

Lists the pages in a space; depth=root gives only its top-level pages.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the space for which pages should be returned. |
| `depth` | query | no | Filter the results to pages at the root level of the space or to all pages in the space. |
| `title` | query | no | Filter the results to pages based on their title. |
| `status` | query | no | Filter the results to pages based on their status. By default, `current` and `archived` are used. |
| `body-format` | query | no | The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field. |
| `sort` | query | no | Used to sort the result by a particular field. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results. |

### `confluence_list_pages`

`GET /wiki/api/v2/pages` · reads

Lists pages, filtered by space IDs, an exact title or status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `space-id` | query | no | Filter the results based on space ids. Multiple space ids can be specified as a comma-separated list. |
| `title` | query | no | Filter the results to pages based on their title. |
| `status` | query | no | Filter the results to pages based on their status. By default, `current` and `archived` are used. |
| `body-format` | query | no | The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field. |
| `sort` | query | no | Used to sort the result by a particular field. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results. |

### `confluence_get_page`

`GET /wiki/api/v2/pages/{id}` · reads

Returns one page; body-format=storage gives its body, and its version number is what update_page needs.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the page to be returned. If you don't know the page ID, use Get pages and filter the results. |
| `body-format` | query | no | The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field. |
| `include-labels` | query | no | Includes labels associated with this page in the response. The number of results will be limited to 50 and sorted in the default sort order. A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results. |
| `version` | query | no | Allows you to retrieve a previously published version. Specify the previous version's number to retrieve its details. |

### `confluence_list_child_pages`

`GET /wiki/api/v2/pages/{id}/children` · reads

Lists a page’s direct child pages.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the parent page. If you don't know the page ID, use Get pages and filter the results. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results. |
| `sort` | query | no | Used to sort the result by a particular field. |

### `confluence_list_page_ancestors`

`GET /wiki/api/v2/pages/{id}/ancestors` · reads

Lists a page’s ancestors, for its place in the page tree.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the page. |
| `limit` | query | no | Maximum number of pages per result to return. If more results exist, call this endpoint with the highest ancestor's ID to fetch the next set of results. |

### `confluence_list_page_versions`

`GET /wiki/api/v2/pages/{id}/versions` · reads

Lists a page’s versions: who edited it and when.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the page to be queried for its versions. If you don't know the page ID, use Get pages and filter the results. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of versions per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results. |
| `sort` | query | no | Used to sort the result by a particular field. |

### `confluence_list_page_comments`

`GET /wiki/api/v2/pages/{id}/footer-comments` · reads

Lists the comments at the foot of a page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the page for which footer comments should be returned. |
| `body-format` | query | no | The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field. |
| `sort` | query | no | Used to sort the result by a particular field. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of footer comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results. |

### `confluence_list_page_labels`

`GET /wiki/api/v2/pages/{id}/labels` · reads

Lists a page’s labels.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the page for which labels should be returned. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results. |

### `confluence_list_blog_posts`

`GET /wiki/api/v2/blogposts` · reads

Lists blog posts, filtered by space IDs or an exact title.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `space-id` | query | no | Filter the results based on space ids. Multiple space ids can be specified as a comma-separated list. |
| `title` | query | no | Filter the results to blog posts based on their title. |
| `status` | query | no | Filter the results to blog posts based on their status. By default, `current` is used. |
| `body-format` | query | no | The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field. |
| `sort` | query | no | Used to sort the result by a particular field. |
| `cursor` | query | no | Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results. |
| `limit` | query | no | Maximum number of blog posts per result to return. If more results exist, use the `Link` response header to retrieve a relative URL that will return the next set of results. |

### `confluence_create_page`

`POST /wiki/api/v2/pages` · writes: left unticked when the tile fills the form

Creates a page. Body: {"spaceId", "status": "current", "title", "parentId", "body": {"representation": "storage", "value": "
…
"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `confluence_update_page`

`PUT /wiki/api/v2/pages/{id}` · writes: left unticked when the tile fills the form

Replaces a page’s title and body. Body: {"id", "status": "current", "title", "body": {"representation": "storage", "value"}, "version": {"number": the current number plus one}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The ID of the page to be updated. If you don't know the page ID, use Get Pages and filter the results. |
| `body` | body | yes | The JSON body to send, as one object. |

### `confluence_add_page_comment`

`POST /wiki/api/v2/footer-comments` · writes: left unticked when the tile fills the form

Adds a comment to a page. Body: {"pageId", "body": {"representation": "storage", "value": "
…
"}}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: Your site’s address and an API token from id.atlassian.com (Security, Create and manage API tokens) for an integration account, given as the Base64 of email:token.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `CONFLUENCE_API_KEY`; the stored definition keeps only `Authorization: Basic ${CONFLUENCE_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `confluence_search` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/confluence/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"confluence_search","arguments":{}}}'
```

The server makes `GET /wiki/rest/api/search` on Confluence Cloud with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Confluence Cloud's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Confluence Cloud's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The site address**, e.g. `https://acme.atlassian.net`. Paths add `/wiki/...` themselves.
- **An API token for an integration account**, made the same way as for Jira:
  1. Sign in as the account the agent will act as, at https://id.atlassian.com/manage-profile/security/api-tokens.
  2. Click "Create API token" (unscoped). Name it, pick an expiry of 1 to 365 days.
  3. Click "Create" and copy the token at once.
  - Source: https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/
- **The credential the host stores** is the Base64 of `email:token`; the host sends it after `Authorization: Basic `.
- **Which account matters.** The token sees what that user sees: give the integration user view rights on the spaces the agent reads, and add/comment rights where it writes. It uses a Confluence licence seat.
- **Scoped tokens** work only on the gateway `https://api.atlassian.com/ex/confluence/{cloudId}`, not on the site address (same source).

## How sign-in works

- **A fixed header:** `Authorization: Basic base64(email:api_token)`. Source: https://developer.atlassian.com/cloud/confluence/basic-auth-for-rest-apis/ (the Jira page of the same name was read; Atlassian documents the same scheme for Confluence).
- **No refresh.** The token lasts until its expiry date or revocation.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Confluence Cloud** tile.
2. Enter the address, of the shape `https://acme.atlassian.net` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "confluence",
    "baseUrl": "https://acme.atlassian.net",
    "key": "${CONFLUENCE_KEY}"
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

## Connect Confluence Cloud to Claude, ChatGPT, Gemini, Copilot and Grok

Once Confluence Cloud's tools are in a deployed server (here named `confluence`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/confluence/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `confluence_search` and so on, only those in the toolsets the key reaches.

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

### How to connect Confluence Cloud to Claude

#### Claude Code

```bash
claude mcp add --transport http confluence https://ontology.school.edu/<platform>/confluence/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"confluence": {"type": "http", "url": "https://ontology.school.edu/<platform>/confluence/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Confluence Cloud` and the URL `https://ontology.school.edu/<platform>/confluence/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "confluence": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/confluence/mcp",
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
      "content": "Which tools do you have from Confluence Cloud?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/confluence/mcp",
      "name": "confluence",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "confluence"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Confluence Cloud to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Confluence Cloud today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Confluence Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "confluence",
      "server_url": "https://ontology.school.edu/<platform>/confluence/mcp",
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
[mcp_servers.confluence]
url = "https://ontology.school.edu/<platform>/confluence/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Confluence Cloud to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "confluence": {
      "httpUrl": "https://ontology.school.edu/<platform>/confluence/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" confluence https://ontology.school.edu/<platform>/confluence/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Confluence Cloud?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "confluence",
      "url": "https://ontology.school.edu/<platform>/confluence/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Confluence Cloud that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Confluence Cloud to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "confluence": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/confluence/mcp",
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
copilot mcp add --transport http confluence https://ontology.school.edu/<platform>/confluence/mcp \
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
    "confluence": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/confluence/mcp",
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
    "confluence": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/confluence/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Confluence Cloud`, a description and the URL `https://ontology.school.edu/<platform>/confluence/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Confluence Cloud to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Confluence Cloud?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/confluence/mcp",
      "server_label": "confluence",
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
    server_url="https://ontology.school.edu/<platform>/confluence/mcp",
    server_label="confluence",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http confluence https://ontology.school.edu/<platform>/confluence/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.confluence]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Confluence Cloud that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Confluence Cloud to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "confluence": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/confluence/mcp",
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
    "confluence": {
      "url": "https://ontology.school.edu/<platform>/confluence/mcp",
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

- **Two API versions on purpose.** Pages, spaces, comments, labels and versions use REST v2 (`/wiki/api/v2/...`). v2 has no search, so `search` uses the v1 CQL endpoint `/wiki/rest/api/search`.
- **Spaces have two identifiers.** v2 filters by numeric `space-id`; people know spaces by key. `list_spaces?keys=OPS` turns a key into an ID.
- **Bodies.** `body-format=storage` returns the XHTML-based storage format; writes send `{"representation": "storage", "value": "<p>…</p>"}`. Without `body-format` a page comes back without its body.
- **Updates need the version.** `update_page` must carry `version.number` one higher than the current one (from `get_page`), or it fails with a conflict.
- **Paging:** v2 lists are cursor-paged: follow `_links.next` (or the `Link` header) and pass its `cursor`. Default and maximum `limit` differ by endpoint and are given in the document.
- **Rate limits:** as for Jira, API-token traffic is outside the 2026 points-based quotas and stays under burst limits; 429 carries `Retry-After`. Source: https://developer.atlassian.com/cloud/jira/platform/rate-limiting/ (the page names Jira and Confluence Cloud together).

## What was verified and how

- **Every path and query parameter** comes from Atlassian's own documents: REST v2, https://dac-static.atlassian.com/cloud/confluence/openapi-v2.v3.json (its server is `https://{your-domain}/wiki/api/v2`, so the pick file prefixes `/wiki/api/v2`), and REST v1, https://developer.atlassian.com/cloud/confluence/swagger.v3.json, for `search`. `node scripts/library.mjs confluence --check` passes.
- **No successful live read was made.** Several Confluence Cloud sites were tried unauthenticated; each answered 401, 403 or 404, so no public space was found to read.

## Not verified

- **No call returned data**, so response shapes, the write bodies and the v1 search cursor were not exercised.
- **The Confluence basic-auth page** was not fetched; the claim rests on the Jira page and the support article, which covers both products.
- **Scoped tokens through the gateway**, including whether its paths keep `/wiki`, were not tried.

## Free test access

- **Confluence Free plan:** up to 10 users, https://www.atlassian.com/software/confluence/free
- **Atlassian developer site:** a free cloud instance with Confluence, https://go.atlassian.com/cloud-dev

## Host support needed

- None strictly: the fixed header fits once the customer Base64-encodes `email:token`. A field that takes email and token separately would remove that step.

## Vendor documents the tools were cut from

- https://dac-static.atlassian.com/cloud/confluence/openapi-v2.v3.json (version 2.0.0)
- https://developer.atlassian.com/cloud/confluence/swagger.v3.json (version 1.0.0)
