# Guide: connecting Grok to an ibl.ai/ontology MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/connect-grok.md`](https://github.com/iblai/ontology/blob/main/docs/guides/connect-grok.md). This page is generated — edit it in the repository, not here.

How Grok calls the tools of a server deployed from this repository: Salesforce, Canvas, Moodle, Workday or any other [ready-made system](/developer/guides/ontology-systems), or a whole [sector's server](/developer/guides/ontology-sectors). The example server is `higher-education`; every system's own page repeats these steps with its own name filled in.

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
| Grok | xAI API (remote MCP tool) | yes, in `headers` | no: xAI connects | yes, on a public HTTPS address |
| Grok | Grok Build CLI | yes, `--header` | yes | yes |
| Grok | grok.com (custom connector) | not documented | no | not confirmed |

## xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from your systems?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/higher-education/mcp",
      "server_label": "higher_education",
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
    server_url="https://ontology.school.edu/<platform>/higher-education/mcp",
    server_label="higher_education",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

## Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http higher-education https://ontology.school.edu/<platform>/higher-education/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.higher_education]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

## grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting your systems that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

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

- Other assistants: [Claude](/developer/guides/ontology-connect-claude) · [ChatGPT](/developer/guides/ontology-connect-chatgpt) · [Gemini](/developer/guides/ontology-connect-gemini) · [Microsoft Copilot and GitHub Copilot](/developer/guides/ontology-connect-copilot) · [opencode, with screenshots of a real run](/developer/guides/ontology-connect-opencode)
- [Agents on os.ibl.ai, Cursor and your own code](/developer/guides/ontology-connect-agents)
- [Run the app and the connectors locally, then deploy them live](/developer/guides/ontology-run-locally-and-deploy)
