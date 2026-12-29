# Guide: connecting Claude to an ibl.ai/ontology MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/connect-claude.md`](https://github.com/iblai/ontology/blob/main/docs/guides/connect-claude.md). This page is generated — edit it in the repository, not here.

How Claude calls the tools of a server deployed from this repository: Salesforce, Canvas, Moodle, Workday or any other [ready-made system](/developer/guides/ontology-systems), or a whole [sector's server](/developer/guides/ontology-sectors). The example server is `higher-education`; every system's own page repeats these steps with its own name filled in.

## What the server expects

- **Endpoint:** `https://<your-ontology-host>/<platform>/higher-education/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.

The examples use the host `ontology.school.edu`; put your own host, platform and key in their place. Each statement about a product is from its vendor's public documentation, linked beside it and read on 2026-12-26. Products change: when a step no longer matches the screen, the linked page is the authority.

## Which product fits

| Assistant | Product | Sends the key | Reaches a localhost server | Fits |
| --- | --- | --- | --- | --- |
| Claude | Claude Code | yes, any header | yes | yes |
| Claude | claude.ai, Claude Desktop and mobile (custom connector) | yes, as an API key | no: Anthropic's cloud connects | yes, on a public HTTPS address on port 443 |
| Claude | Claude Desktop (local config, through `mcp-remote`) | yes | yes | yes |
| Claude | Claude API (MCP connector) | a token only, no custom header | no | yes, with the key as the token |

## Claude Code

```bash
claude mcp add --transport http higher-education https://ontology.school.edu/<platform>/higher-education/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"higher-education": {"type": "http", "url": "https://ontology.school.edu/<platform>/higher-education/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

## claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `your systems` and the URL `https://ontology.school.edu/<platform>/higher-education/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

## Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "higher-education": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/higher-education/mcp",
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

## Claude API (the Messages API's MCP connector)

The connector takes one `authorization_token` and no custom headers, and the server must be public. Anthropic documents the token as an OAuth token and does not say how it is put on the wire; this server accepts the key as a bearer token, so pass the key alone. Send one beta header, `anthropic-beta: mcp-client-2026-11-21`:

```json
{
  "model": "<model>",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Which tools do you have from your systems?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/higher-education/mcp",
      "name": "higher-education",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "higher-education"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

## Check the connection

Ask the assistant which tools it has from the server, then ask something only one system can answer. Each call shows on the server's **Activity** tab in the console with its caller, its tool and its status. To see what any client sees, ask the server directly:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/higher-education/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

| What you see | Why |
| --- | --- |
| `401 Authentication required.` | no header reached the server: the key is not set, or the product cannot send one |
| The product says it cannot reach the server | it connects from its vendor's cloud and the server is on `localhost` or a private network |
| The product starts an OAuth sign-in and fails | it expects OAuth; this server has none. Use a product from the table that sends a header |
| A tool is missing | its toolset is not on the server, or the key was issued without it |

## See also

- Other assistants: [ChatGPT](/developer/guides/ontology-connect-chatgpt) · [Gemini](/developer/guides/ontology-connect-gemini) · [Microsoft Copilot and GitHub Copilot](/developer/guides/ontology-connect-copilot) · [Grok](/developer/guides/ontology-connect-grok) · [opencode, with screenshots of a real run](/developer/guides/ontology-connect-opencode)
- [Agents on os.ibl.ai, Cursor and your own code](/developer/guides/ontology-connect-agents)
- [Run the app and the connectors locally, then deploy them live](/developer/guides/ontology-run-locally-and-deploy)
