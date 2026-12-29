# Guide: connecting Gemini to an ibl.ai/ontology MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/connect-gemini.md`](https://github.com/iblai/ontology/blob/main/docs/guides/connect-gemini.md). This page is generated — edit it in the repository, not here.

How Gemini calls the tools of a server deployed from this repository: Salesforce, Canvas, Moodle, Workday or any other [ready-made system](/developer/guides/ontology-systems), or a whole [sector's server](/developer/guides/ontology-sectors). The example server is `higher-education`; every system's own page repeats these steps with its own name filled in.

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
| Gemini | Gemini CLI | yes, in `headers` | yes | yes |
| Gemini | Gemini API (`mcp_server` tool) | yes, in `headers` | no: Google connects | yes, on a public HTTPS address |
| Gemini | Gemini app (custom app) | not documented: dynamic registration or credentials | no | not confirmed |
| Gemini | Gemini Enterprise (custom MCP data store) | no: OAuth 2.0 or no sign-in only | no | no |

## Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "higher-education": {
      "httpUrl": "https://ontology.school.edu/<platform>/higher-education/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" higher-education https://ontology.school.edu/<platform>/higher-education/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

## Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from your systems?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "higher_education",
      "url": "https://ontology.school.edu/<platform>/higher-education/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

## The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting your systems that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](/developer/guides/ontology-connect-agents#iblai-os-agents)).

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

- Other assistants: [Claude](/developer/guides/ontology-connect-claude) · [ChatGPT](/developer/guides/ontology-connect-chatgpt) · [Microsoft Copilot and GitHub Copilot](/developer/guides/ontology-connect-copilot) · [Grok](/developer/guides/ontology-connect-grok) · [opencode, with screenshots of a real run](/developer/guides/ontology-connect-opencode)
- [Agents on os.ibl.ai, Cursor and your own code](/developer/guides/ontology-connect-agents)
- [Run the app and the connectors locally, then deploy them live](/developer/guides/ontology-run-locally-and-deploy)
