# How to connect Slack to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/slack.md`](https://github.com/iblai/ontology/blob/main/docs/systems/slack.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/slack.png" alt="Slack logo" width="56" height="56">

ibl.ai/ontology serves Slack as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Slack with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Slack tile picked under Systems, beside the HTTP API form it fills: name `slack`, base URL `https://slack.com/api`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/slack.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_channels` | `GET /conversations.list` | Lists channels with their IDs; types is public_channel by default, or public_channel,private_channel,mpim,im. Page with the response’s next_cursor. |
| `get_channel` | `GET /conversations.info` | Returns one channel: name, topic, purpose and, with include_num_members, its size. |
| `channel_history` | `GET /conversations.history` | Lists a channel’s messages, newest first, between optional oldest and latest timestamps. The bot must be in the channel. |
| `thread_replies` | `GET /conversations.replies` | Lists a thread: the parent message, by its ts, and every reply. |
| `list_channel_members` | `GET /conversations.members` | Lists the user IDs of a channel’s members. |
| `search_messages` | `GET /search.messages` | Searches messages with Slack’s search syntax, e.g. budget in:#finance from:@dana after:2026-01-01. Needs a user token, not a bot token. |
| `list_users` | `GET /users.list` | Lists the workspace’s members, with names, titles and time zones. |
| `get_user` | `GET /users.info` | Returns one user by ID. |
| `find_user_by_email` | `GET /users.lookupByEmail` | Finds a user by email address; needs the users:read.email scope. |
| `get_permalink` | `GET /chat.getPermalink` | Returns a link to one message, by channel and ts. |
| `list_pins` | `GET /pins.list` | Lists the items pinned in a channel. |
| `auth_test` | `GET /auth.test` | Returns the workspace and the user or bot this token acts as. |
| `post_message` | `POST /chat.postMessage` | Posts a message to a channel, or as a thread reply with thread_ts. Body: {"channel", "text" (Slack mrkdwn), "thread_ts"}. |
| `update_message` | `POST /chat.update` | Edits a message the app posted. Body: {"channel", "ts", "text"}. |
| `add_reaction` | `POST /reactions.add` | Adds an emoji reaction to a message. Body: {"channel", "timestamp", "name": "white_check_mark"}. |

In a deployment each tool's name starts with the system's, e.g. `slack_list_channels`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `slack_list_channels`

`GET /conversations.list` · reads

Lists channels with their IDs; types is public_channel by default, or public_channel,private_channel,mpim,im. Page with the response’s next_cursor.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `types` | query | no | Mix and match channel types by providing a comma-separated list of any combination of `public_channel`, `private_channel`, `mpim`, `im` |
| `exclude_archived` | query | no | Set to `true` to exclude archived channels from the list |
| `limit` | query | no | The maximum number of items to return. Fewer than the requested number of items may be returned, even if the end of the list hasn't been reached. Must be an integer no larger than 1000. |
| `cursor` | query | no | Paginate through collections of data by setting the `cursor` parameter to a `next_cursor` attribute returned by a previous request's `response_metadata`. Default value fetches the first "page" of the collection. See pagination for more detail. |

### `slack_get_channel`

`GET /conversations.info` · reads

Returns one channel: name, topic, purpose and, with include_num_members, its size.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `channel` | query | no | Conversation ID to learn more about |
| `include_num_members` | query | no | Set to `true` to include the member count for the specified conversation. Defaults to `false` |

### `slack_channel_history`

`GET /conversations.history` · reads

Lists a channel’s messages, newest first, between optional oldest and latest timestamps. The bot must be in the channel.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `channel` | query | no | Conversation ID to fetch history for. |
| `oldest` | query | no | Start of time range of messages to include in results. |
| `latest` | query | no | End of time range of messages to include in results. |
| `inclusive` | query | no | Include messages with latest or oldest timestamp in results only when either timestamp is specified. |
| `limit` | query | no | The maximum number of items to return. Fewer than the requested number of items may be returned, even if the end of the users list hasn't been reached. |
| `cursor` | query | no | Paginate through collections of data by setting the `cursor` parameter to a `next_cursor` attribute returned by a previous request's `response_metadata`. Default value fetches the first "page" of the collection. See pagination for more detail. |

### `slack_thread_replies`

`GET /conversations.replies` · reads

Lists a thread: the parent message, by its ts, and every reply.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `channel` | query | no | Conversation ID to fetch thread from. |
| `ts` | query | no | Unique identifier of a thread's parent message. `ts` must be the timestamp of an existing message with 0 or more replies. If there are no replies then just the single message referenced by `ts` will return - it is just an ordinary, unthreaded message. |
| `oldest` | query | no | Start of time range of messages to include in results. |
| `latest` | query | no | End of time range of messages to include in results. |
| `limit` | query | no | The maximum number of items to return. Fewer than the requested number of items may be returned, even if the end of the users list hasn't been reached. |
| `cursor` | query | no | Paginate through collections of data by setting the `cursor` parameter to a `next_cursor` attribute returned by a previous request's `response_metadata`. Default value fetches the first "page" of the collection. See pagination for more detail. |

### `slack_list_channel_members`

`GET /conversations.members` · reads

Lists the user IDs of a channel’s members.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `channel` | query | no | ID of the conversation to retrieve members for |
| `limit` | query | no | The maximum number of items to return. Fewer than the requested number of items may be returned, even if the end of the users list hasn't been reached. |
| `cursor` | query | no | Paginate through collections of data by setting the `cursor` parameter to a `next_cursor` attribute returned by a previous request's `response_metadata`. Default value fetches the first "page" of the collection. See pagination for more detail. |

### `slack_search_messages`

`GET /search.messages` · reads

Searches messages with Slack’s search syntax, e.g. budget in:#finance from:@dana after:2026-01-01. Needs a user token, not a bot token.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `query` | query | no | Search query. |
| `sort` | query | no | Return matches sorted by either `score` or `timestamp`. |
| `sort_dir` | query | no | Change sort direction to ascending (`asc`) or descending (`desc`). |
| `count` | query | no | Pass the number of results you want per "page". Maximum of `100`. |
| `page` | query | no | — |

### `slack_list_users`

`GET /users.list` · reads

Lists the workspace’s members, with names, titles and time zones.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `limit` | query | no | The maximum number of items to return. Fewer than the requested number of items may be returned, even if the end of the users list hasn't been reached. Providing no `limit` value will result in Slack attempting to deliver you the entire result set. If the collection is too large you may experience ` |
| `cursor` | query | no | Paginate through collections of data by setting the `cursor` parameter to a `next_cursor` attribute returned by a previous request's `response_metadata`. Default value fetches the first "page" of the collection. See pagination for more detail. |

### `slack_get_user`

`GET /users.info` · reads

Returns one user by ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `user` | query | no | User to get info on |

### `slack_find_user_by_email`

`GET /users.lookupByEmail` · reads

Finds a user by email address; needs the users:read.email scope.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `email` | query | no | An email address belonging to a user in the workspace |

### `slack_get_permalink`

`GET /chat.getPermalink` · reads

Returns a link to one message, by channel and ts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `channel` | query | no | The ID of the conversation or channel containing the message |
| `message_ts` | query | no | A message's `ts` value, uniquely identifying it within a channel |

### `slack_list_pins`

`GET /pins.list` · reads

Lists the items pinned in a channel.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `channel` | query | no | Channel to get pinned items for. |

### `slack_auth_test`

`GET /auth.test` · reads

Returns the workspace and the user or bot this token acts as.

It takes no parameters.

### `slack_post_message`

`POST /chat.postMessage` · writes: left unticked when the tile fills the form

Posts a message to a channel, or as a thread reply with thread_ts. Body: {"channel", "text" (Slack mrkdwn), "thread_ts"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `slack_update_message`

`POST /chat.update` · writes: left unticked when the tile fills the form

Edits a message the app posted. Body: {"channel", "ts", "text"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

### `slack_add_reaction`

`POST /reactions.add` · writes: left unticked when the tile fills the form

Adds an emoji reaction to a message. Body: {"channel", "timestamp", "name": "white_check_mark"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A bot token (xoxb-…) from the OAuth & Permissions page of a Slack app installed in your workspace, with the read and chat:write scopes the tools need; searching messages takes a user token (xoxp-…) with search:read.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `SLACK_API_KEY`; the stored definition keeps only `Authorization: Bearer ${SLACK_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `slack_list_channels` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/slack/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"slack_list_channels","arguments":{}}}'
```

The server makes `GET /conversations.list` on Slack with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Slack's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Slack's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A Slack app installed in the workspace, and its bot token (`xoxb-…`)**, made like this:
  1. At https://api.slack.com/apps, click Create New App, give it a name and pick the workspace, then create it.
  2. Open OAuth & Permissions. Under Scopes, Bot Token Scopes, add what the tools need:
     - reading: `channels:read`, `groups:read`, `channels:history`, `groups:history`, `users:read`, `users:read.email` (for `find_user_by_email`), `pins:read`;
     - writing: `chat:write`, `reactions:write`.
  3. Click Install to Workspace, then Allow (a workspace admin may have to approve).
  4. Back on OAuth & Permissions, copy the token under OAuth Tokens.
  - Source: https://docs.slack.dev/app-management/quickstart-app-settings
- **Invite the bot** to every channel it should read or post in (`/invite @appname`); history reads fail with `not_in_channel` otherwise.
- **Search needs a user token.** `search_messages` accepts only a user token (`xoxp-…`) with the `search:read` user scope, which acts as and sees what the installing user sees. Source: https://docs.slack.dev/reference/methods/search.messages. A definition holds one token, so a customer who wants search supplies a user token (with the read scopes as user scopes) instead of the bot token, accepting that posts then appear as that person.

## How sign-in works

- **A fixed header:** `Authorization: Bearer xoxb-…`. Slack prefers the header and does not take the token as a query parameter. Source: https://docs.slack.dev/apis/web-api/
- **No refresh** unless the app turns on token rotation, which cannot be turned off again and which the host's fixed header does not handle. Source: https://docs.slack.dev/authentication/tokens

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Slack** tile.
2. Enter the address (`https://slack.com/api` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "slack",
    "key": "${SLACK_KEY}"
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

## Connect Slack to Claude, ChatGPT, Gemini, Copilot and Grok

Once Slack's tools are in a deployed server (here named `slack`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/slack/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `slack_list_channels` and so on, only those in the toolsets the key reaches.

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

### How to connect Slack to Claude

#### Claude Code

```bash
claude mcp add --transport http slack https://ontology.school.edu/<platform>/slack/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"slack": {"type": "http", "url": "https://ontology.school.edu/<platform>/slack/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Slack` and the URL `https://ontology.school.edu/<platform>/slack/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/slack/mcp",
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
      "content": "Which tools do you have from Slack?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/slack/mcp",
      "name": "slack",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "slack"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Slack to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Slack today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Slack?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "slack",
      "server_url": "https://ontology.school.edu/<platform>/slack/mcp",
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
[mcp_servers.slack]
url = "https://ontology.school.edu/<platform>/slack/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Slack to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "slack": {
      "httpUrl": "https://ontology.school.edu/<platform>/slack/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" slack https://ontology.school.edu/<platform>/slack/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Slack?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "slack",
      "url": "https://ontology.school.edu/<platform>/slack/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Slack that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Slack to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/slack/mcp",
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
copilot mcp add --transport http slack https://ontology.school.edu/<platform>/slack/mcp \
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
    "slack": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/slack/mcp",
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
    "slack": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/slack/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Slack`, a description and the URL `https://ontology.school.edu/<platform>/slack/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Slack to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Slack?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/slack/mcp",
      "server_label": "slack",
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
    server_url="https://ontology.school.edu/<platform>/slack/mcp",
    server_label="slack",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http slack https://ontology.school.edu/<platform>/slack/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.slack]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Slack that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Slack to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "slack": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/slack/mcp",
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
    "slack": {
      "url": "https://ontology.school.edu/<platform>/slack/mcp",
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

- **Errors come back as HTTP 200.** Every response is JSON with `ok`; a failure is `{"ok": false, "error": "…"}`. Live calls without a token returned HTTP 200 with `{"ok":false,"error":"not_authed"}`. An agent must read `ok`, not the status.
- **Writes take JSON.** "Most write methods allow arguments with application/json", and Slack recommends JSON for `chat.postMessage` (same web-api page). Reads take query parameters.
- **Paging:** cursor-based: pass `response_metadata.next_cursor` back as `cursor`; `limit` under 1000, 200 or fewer recommended. Source: https://docs.slack.dev/reference/methods/conversations.history
- **History limits for unlisted apps.** For apps created, or newly installed, after 2025-05-29 that are not internal and not Marketplace-approved, `conversations.history` and `conversations.replies` drop to 1 request a minute with at most 15 messages. A customer's own internal app keeps Tier 3 (50+ a minute) and up to 999. Sources: the conversations.history page above and https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps
- **Timestamps are IDs.** A message is identified by channel plus `ts` (e.g. `1712345678.123456`); threads hang off the parent's `ts`.
- **`search.messages` is legacy.** Slack's page recommends `assistant.search.context` instead; it is Tier 2 (20+ a minute), `count` up to 100.

## What was verified and how

- **Every path and query parameter** comes from Slack's own OpenAPI document, https://raw.githubusercontent.com/slackapi/slack-api-specs/master/web-api/slack_web_openapi_v2.json; `node scripts/library.mjs slack --check` passes. That repository was archived by Slack in 2021, so the document is old; each method the pick file uses was checked as still current on docs.slack.dev where noted above (conversations.history, search.messages), and the rest are long-standing methods.
- **Live, unauthenticated calls on 2026-12-26:** `auth.test`, `conversations.list`, `conversations.history`, `users.lookupByEmail` and a JSON `chat.postMessage` each answered HTTP 200 `{"ok":false,"error":"not_authed"}`: the methods exist; nothing was read.

## Not verified

- **No call with a token**, so no response shape was checked and no message was posted.
- **The archived document's parameter lists** were not compared one by one with today's method pages, beyond the two pages read. Newer parameters (e.g. `cursor` on `search.messages`) are missing from it and so from the tools.

## Free test access

- **A free Slack workspace**, created at https://slack.com/get-started (the page refused the fetcher). Free workspaces can install custom apps.
- **Slack Developer Program:** sandboxes for building apps, https://api.slack.com/developer-program

## Host support needed

- Only for apps that turn on token rotation (12-hour tokens with a refresh token at `oauth.v2.access`); a non-rotating bot or user token fits the fixed header.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/slackapi/slack-api-specs/master/web-api/slack_web_openapi_v2.json (version 1.7.0)
