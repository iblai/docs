# How to connect Jack Henry Banno to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/jack-henry.md`](https://github.com/iblai/ontology/blob/main/docs/systems/jack-henry.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/jack-henry.png" alt="Jack Henry Banno logo" width="56" height="56">

ibl.ai/ontology serves Jack Henry Banno as 12 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Jack Henry Banno with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Jack Henry Banno tile picked under Systems, beside the HTTP API form it fills: name `jack-henry`, a base URL of the shape `https://digital.garden-fi.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/jack-henry.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_user` | `GET /a/consumer/api/v0/users/{userId}` | Returns the signed-in user's profile: name, user name, email, phone, address and preferences; userId is the sub of the user's identity token. |
| `list_accounts` | `GET /a/consumer/api/v0/users/{userId}/accounts` | Lists the user's accounts with their type, masked number, balances and status; active=true keeps only open accounts. |
| `get_account` | `GET /a/consumer/api/v0/users/{userId}/accounts/{accountId}` | Returns one of the user's accounts: name, type, masked number, available and current balance, interest and status. |
| `get_account_entitlements` | `GET /a/consumer/api/v0/users/{userId}/accounts/entitlements` | Returns what the user may do with each account (view, transfer, pay bills and so on). |
| `list_transactions` | `GET /a/consumer/api/v0/users/{userId}/accounts/{accountId}/transactions` | Lists an account's transactions, newest first; since and until bound the dates, updatedSince returns only changed ones, offset and limit page. |
| `get_transaction` | `GET /a/consumer/api/v0/users/{userId}/accounts/{accountId}/transactions/{transactionId}` | Returns one transaction in more detail: amount, dates, memo, check number, category and enrichment. |
| `list_transaction_categories` | `GET /a/consumer/api/v0/users/{userId}/transactions/enrichments/categories` | Lists the transaction enrichment categories the institution uses. |
| `list_messages` | `GET /a/consumer/api/v0/messages/{userId}` | Lists the institution's secure messages to the user, with unsafe HTML removed from each message body. |
| `get_message` | `GET /a/consumer/api/v0/messages/{userId}/{messageId}` | Returns one secure message to the user, with unsafe HTML removed. |
| `mark_message_read` | `PUT /a/consumer/api/v0/users/{userId}/messages/{messageId}` | Sets whether a message has been read; body {"read": true}. |
| `list_documents` | `GET /a/consumer/api/v0/users/{userId}/documents/all` | Lists metadata of the user's documents (statements, notices, tax forms) across accounts between startDate and endDate; accountId narrows to one account. |
| `get_current_disclosure` | `GET /a/consumer/api/v0/users/{userId}/documents/disclosures/current` | Returns the institution's current electronic documents disclosure. |

In a deployment each tool's name starts with the system's, e.g. `jack_henry_get_user`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `jack_henry_get_user`

`GET /a/consumer/api/v0/users/{userId}` · reads

Returns the signed-in user's profile: name, user name, email, phone, address and preferences; userId is the sub of the user's identity token.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |

### `jack_henry_list_accounts`

`GET /a/consumer/api/v0/users/{userId}/accounts` · reads

Lists the user's accounts with their type, masked number, balances and status; active=true keeps only open accounts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |
| `active` | query | no | DEPRECATED - If true, only return non-hidden accounts |

### `jack_henry_get_account`

`GET /a/consumer/api/v0/users/{userId}/accounts/{accountId}` · reads

Returns one of the user's accounts: name, type, masked number, available and current balance, interest and status.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |
| `accountId` | path | yes | ID of the desired account |

### `jack_henry_get_account_entitlements`

`GET /a/consumer/api/v0/users/{userId}/accounts/entitlements` · reads

Returns what the user may do with each account (view, transfer, pay bills and so on).

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |

### `jack_henry_list_transactions`

`GET /a/consumer/api/v0/users/{userId}/accounts/{accountId}/transactions` · reads

Lists an account's transactions, newest first; since and until bound the dates, updatedSince returns only changed ones, offset and limit page.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |
| `accountId` | path | yes | ID of the user's account |
| `since` | query | no | inclusive `ISO-8601 instant` (with date and time) to start at (posted date). Cannot be combined with `updatedSince`. Limited based on when the institution went live with Banno. |
| `until` | query | no | inclusive `ISO-8601 instant` (with date and time) to end at (posted date). Cannot be combined with `updatedSince` |
| `updatedSince` | query | no | transactions changed since the `ISO-8601 instant` (with date and time) is provided (inclusive, posted date). Cannot be combined with `since` and `until`. Limited based on when the institution went live with Banno. |
| `offset` | query | no | Index of the first transaction to be returned from a sequential list of transactions. This index is 0 based and inclusive of the index given. |
| `limit` | query | no | Maximum number of elements to be returned. This value is limited to 500. |

### `jack_henry_get_transaction`

`GET /a/consumer/api/v0/users/{userId}/accounts/{accountId}/transactions/{transactionId}` · reads

Returns one transaction in more detail: amount, dates, memo, check number, category and enrichment.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |
| `accountId` | path | yes | ID of the user's account |
| `transactionId` | path | yes | ID of a specific transaction |

### `jack_henry_list_transaction_categories`

`GET /a/consumer/api/v0/users/{userId}/transactions/enrichments/categories` · reads

Lists the transaction enrichment categories the institution uses.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |

### `jack_henry_list_messages`

`GET /a/consumer/api/v0/messages/{userId}` · reads

Lists the institution's secure messages to the user, with unsafe HTML removed from each message body.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |

### `jack_henry_get_message`

`GET /a/consumer/api/v0/messages/{userId}/{messageId}` · reads

Returns one secure message to the user, with unsafe HTML removed.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |
| `messageId` | path | yes | ID of the message |

### `jack_henry_mark_message_read`

`PUT /a/consumer/api/v0/users/{userId}/messages/{messageId}` · writes: left unticked when the tile fills the form

Sets whether a message has been read; body {"read": true}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | ID of the desired user |
| `messageId` | path | yes | ID of the message |
| `body` | body | yes | The JSON body to send, as one object. |

### `jack_henry_list_documents`

`GET /a/consumer/api/v0/users/{userId}/documents/all` · reads

Lists metadata of the user's documents (statements, notices, tax forms) across accounts between startDate and endDate; accountId narrows to one account.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | id of the user |
| `startDate` | query | no | Inclusive date to list documents from. Uses yyyy-mm-dd format. |
| `endDate` | query | no | Inclusive date to list documents to. Defaults to now. Uses yyyy-mm-dd format. |
| `accountId` | query | no | Filter used to only return a subset of account documents. |

### `jack_henry_get_current_disclosure`

`GET /a/consumer/api/v0/users/{userId}/documents/disclosures/current` · reads

Returns the institution's current electronic documents disclosure.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `userId` | path | yes | Id of the user. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `/a/consumer/api/v0/oidc/token`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: Your institution's Banno address (its Consumer API environment, or https://api.banno.com without Banno Online), an External Application's client ID and secret from the Banno Back Office, and a refresh token from one sign-in with the offline_access scope.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `/a/consumer/api/v0/oidc/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `JACK_HENRY_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `JACK_HENRY_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `jack_henry_get_user` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/jack-henry/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"jack_henry_get_user","arguments":{"userId":"<userId>"}}}'
```

The server makes `GET /a/consumer/api/v0/users/{userId}` on Jack Henry Banno with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Jack Henry Banno's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Jack Henry Banno's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The institution's Consumer API address**, without a path: e.g. `https://digital.garden-fi.com` (Jack Henry's Garden demo institution). For an institution with Banno Online it is the host of its Banno Online; for one with Banno Mobile only it is `https://api.banno.com`. The tools' paths start with `/a/consumer/api/v0/...`. Source: https://jackhenry.dev/open-api-docs/consumer-api/overview/baseurl/
- **An External Application's client ID and client secret.** The institution's back-office administrator creates it in Banno People (fintechs without an institution configure it in the jackhenry.dev developer portal), with a redirect URI and the scopes the tools need. Source: https://jackhenry.dev/open-api-docs/consumer-api/overview/configuration/
- **A refresh token**, obtained once by signing in as the user through the Authorization Code flow with the scope `https://api.banno.com/consumer/auth/offline_access` plus the read scopes (for these tools: `accounts.readonly`, `transactions.detail.readonly`, `user.profile.readonly`, `user.messages.readwrite`, `documents.readonly`, all under `https://api.banno.com/consumer/auth/`). Source: https://jackhenry.dev/open-api-docs/consumer-api/guides/refreshtokens/ and the scopes list in https://digital.garden-fi.com/.well-known/openid-configuration
- **The user's ID** (`userId`, the `sub` of the identity token) is a path value on every tool; the agent is told it, it is not a secret.

## How sign-in works

- **OAuth 2.0 refresh token grant, client ID and secret in the form body.** The host POSTs `grant_type=refresh_token&refresh_token=…&client_id=…&client_secret=…` to `https://{environment}/a/consumer/api/v0/oidc/token`, exactly as Jack Henry's guide shows, and sends the answer's `access_token` as a bearer. The answer has `token_type: "Bearer"`, `expires_in: 600` and a new `refresh_token`, which the host keeps. The institution's discovery document lists `refresh_token` among its grants and `client_secret_post` among its client auth methods.
- **This acts as ONE bank customer.** The Consumer API is the API behind Banno Online and Mobile, authenticated "on the user's behalf" (https://jackhenry.dev/open-api-docs/consumer-api/getting-started/). An agent built on it reads that one person's (or business user's) accounts, not the institution's whole book.
- **The Admin API does not fit.** Jack Henry's back-office API (base `https://banno.com`) uses client credentials "with a signed JSON Web Token (JWT) that uses a public key + private key pair", i.e. private_key_jwt: https://jackhenry.dev/open-api-docs/admin-api/overview/authentication/ . Jack Henry's shared security-scheme file says the same for its enterprise machine-to-machine sign-in ("Requires client_assertion (Private Key JWT)"): https://jackhenry.dev/authentication-framework/security-schemes.swagger.yaml
- **jXchange** (the core-processor SOAP/REST service) is reached through Jack Henry's partner programme, not a self-service public API; it was not built.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Jack Henry Banno** tile.
2. Enter the address, of the shape `https://digital.garden-fi.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "jack-henry",
    "baseUrl": "https://digital.garden-fi.com",
    "clientId": "…",
    "clientSecret": "${JACK_HENRY_SECRET}",
    "refreshToken": "${JACK_HENRY_REFRESH_TOKEN}"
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

## Connect Jack Henry Banno to Claude, ChatGPT, Gemini, Copilot and Grok

Once Jack Henry Banno's tools are in a deployed server (here named `jack-henry`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/jack-henry/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `jack_henry_get_user` and so on, only those in the toolsets the key reaches.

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

### How to connect Jack Henry Banno to Claude

#### Claude Code

```bash
claude mcp add --transport http jack-henry https://ontology.school.edu/<platform>/jack-henry/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"jack-henry": {"type": "http", "url": "https://ontology.school.edu/<platform>/jack-henry/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Jack Henry Banno` and the URL `https://ontology.school.edu/<platform>/jack-henry/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "jack-henry": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/jack-henry/mcp",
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
      "content": "Which tools do you have from Jack Henry Banno?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
      "name": "jack-henry",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "jack-henry"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Jack Henry Banno to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Jack Henry Banno today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Jack Henry Banno?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "jack_henry",
      "server_url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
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
[mcp_servers.jack_henry]
url = "https://ontology.school.edu/<platform>/jack-henry/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Jack Henry Banno to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "jack-henry": {
      "httpUrl": "https://ontology.school.edu/<platform>/jack-henry/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" jack-henry https://ontology.school.edu/<platform>/jack-henry/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Jack Henry Banno?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "jack_henry",
      "url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Jack Henry Banno that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Jack Henry Banno to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "jack-henry": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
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
copilot mcp add --transport http jack-henry https://ontology.school.edu/<platform>/jack-henry/mcp \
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
    "jack-henry": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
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
    "jack-henry": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Jack Henry Banno`, a description and the URL `https://ontology.school.edu/<platform>/jack-henry/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Jack Henry Banno to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Jack Henry Banno?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
      "server_label": "jack_henry",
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
    server_url="https://ontology.school.edu/<platform>/jack-henry/mcp",
    server_label="jack_henry",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http jack-henry https://ontology.school.edu/<platform>/jack-henry/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.jack_henry]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Jack Henry Banno that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Jack Henry Banno to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "jack-henry": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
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
    "jack-henry": {
      "url": "https://ontology.school.edu/<platform>/jack-henry/mcp",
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

- **Refresh-token lifetime.** Jack Henry's Tokens page (https://jackhenry.dev/authentication-framework/concepts/tokens/) says each access token lasts 10 minutes ("may change without notice") and each refresh token 90 days; the chain of refresh tokens "can be extended out (one token at a time) until 1 year from the original issue date of the first Refresh Token", after which the user must sign in again. So the customer repeats the one-time sign-in yearly.
- **One write, `mark_message_read`** (PUT with `{"read": true}`). Everything else reads.
- **Paging:** `list_transactions` takes `offset` and `limit` (and `since`, `until`, `updatedSince`).
- **The institution-details document is malformed.** Jack Henry's `institutions/details/details.swagger.yaml` does not parse as YAML (an unclosed quote around line 468), so its endpoints were left out.
- **Generated names were replaced**: every tool has a hand-given name; the documents' paths and query parameters are unchanged.

## What was verified and how

- **Every path and query parameter** comes from Jack Henry's own OpenAPI documents on jackhenry.dev (the pages' Swagger viewers load them), read 2026-12-26:
  - https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/accounts/details/accounts.swagger.yaml
  - https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/transactions/details/details.swagger.yaml
  - https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/user/details/details.swagger.yaml
  - https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/messages/details/details.swagger.yaml
  - https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/documents/details/documents.swagger.yaml
- `node scripts/library.mjs jack-henry --check` passes (12 endpoints).
- **Live, without credentials, against the Garden sandbox, 2026-12-26:**
  - `GET https://digital.garden-fi.com/.well-known/openid-configuration` answered 200: token endpoint `https://digital.garden-fi.com/a/consumer/api/v0/oidc/token`, grants `authorization_code`, `refresh_token`, token exchange; client auth `client_secret_basic`, `client_secret_post`, `private_key_jwt`; `offline_access` among the scopes.
  - `GET https://digital.garden-fi.com/a/consumer/api/v0/users/abc/accounts` answered 401: the path exists and wants a token.
  - `POST …/oidc/token` with `grant_type=refresh_token` and no client answered 400 `{"error":"invalid_request","error_description":"no client authentication mechanism provided"}`: the token address is live.

## Not verified

- **No authenticated call**, so no tool has returned data and the refresh-token round trip was not run.
- The exact scope each tool needs was matched from the scope names, not read endpoint by endpoint from each document's `security` block; check the scopes against each endpoint's definition before configuring the External Application.

## Free test access

Jack Henry offers a free developer account at https://jackhenry.dev/developer-programs/developer-account/ (sign-up with a Google account and a US phone number for 2FA), which gives access to the Digital Toolkit and the Garden demo institution (`digital.garden-fi.com`) for testing. Not signed up for here.

## Host support needed

- None for the Consumer API (refresh token, body client auth). The customer must run the Authorization Code flow once themselves to get the first refresh token.
- The Admin API (institution-wide, no user) would need private_key_jwt client assertions.

## Vendor documents the tools were cut from

- https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/accounts/details/accounts.swagger.yaml (version 0.0)
- https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/transactions/details/details.swagger.yaml (version 0.0)
- https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/user/details/details.swagger.yaml (version 1.0.0)
- https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/messages/details/details.swagger.yaml (version 1.0.0)
- https://jackhenry.dev/open-api-docs/consumer-api/api-reference/v0/documents/details/documents.swagger.yaml (version 0.0)
