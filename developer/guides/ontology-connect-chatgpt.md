# Guide: connecting ChatGPT to an ibl.ai/ontology MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/connect-chatgpt.md`](https://github.com/iblai/ontology/blob/main/docs/guides/connect-chatgpt.md). This page is generated — edit it in the repository, not here.

How ChatGPT calls the tools of a server deployed from this repository: Salesforce, Canvas, Moodle, Workday or any other [ready-made system](/developer/guides/ontology-systems), or a whole [sector's server](/developer/guides/ontology-sectors). The example server is `higher-education`; every system's own page repeats these steps with its own name filled in.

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
| ChatGPT | ChatGPT (custom MCP server) | no: OAuth or no sign-in only | no | no |
| ChatGPT | OpenAI Responses API (`mcp` tool) | yes, in `headers` | no: OpenAI connects | yes, on a public HTTPS address |
| ChatGPT | Codex CLI | yes, in `http_headers` | yes | yes |

## ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect your systems today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](/developer/guides/ontology-connect-agents#iblai-os-agents)).

## OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from your systems?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "higher_education",
      "server_url": "https://ontology.school.edu/<platform>/higher-education/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      },
      "require_approval": "always"
    }
  ]
}
```

`require_approval` is `always` by default; `never`, or a list of tool names, relaxes it, and `allowed_tools` keeps the model to some tools. Sources: https://developers.openai.com/api/docs/guides/tools-connectors-mcp and https://developers.openai.com/api/reference/resources/responses/methods/create

## Codex CLI

`~/.codex/config.toml`, or `.codex/config.toml` in a trusted project. `env_http_headers` names the environment variable that holds a header's whole value, so set `ONTOLOGY_AUTH` to `Api-Token <key>`. It runs on your machine, so a localhost server works:

```toml
[mcp_servers.higher_education]
url = "https://ontology.school.edu/<platform>/higher-education/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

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

- Other assistants: [Claude](/developer/guides/ontology-connect-claude) · [Gemini](/developer/guides/ontology-connect-gemini) · [Microsoft Copilot and GitHub Copilot](/developer/guides/ontology-connect-copilot) · [Grok](/developer/guides/ontology-connect-grok) · [opencode, with screenshots of a real run](/developer/guides/ontology-connect-opencode)
- [Agents on os.ibl.ai, Cursor and your own code](/developer/guides/ontology-connect-agents)
- [Run the app and the connectors locally, then deploy them live](/developer/guides/ontology-run-locally-and-deploy)
