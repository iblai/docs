# Guide: connecting Microsoft Copilot and GitHub Copilot to an ibl.ai/ontology MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/connect-copilot.md`](https://github.com/iblai/ontology/blob/main/docs/guides/connect-copilot.md). This page is generated — edit it in the repository, not here.

How Microsoft Copilot and GitHub Copilot calls the tools of a server deployed from this repository: Salesforce, Canvas, Moodle, Workday or any other [ready-made system](/developer/guides/ontology-systems), or a whole [sector's server](/developer/guides/ontology-sectors). The example server is `higher-education`; every system's own page repeats these steps with its own name filled in.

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
| Copilot | GitHub Copilot in VS Code, Copilot CLI | yes, in `headers` | yes | yes |
| Copilot | GitHub Copilot coding agent | yes, from a `COPILOT_MCP_` secret | no: GitHub connects | yes, on a public HTTPS address |
| Copilot | Microsoft Copilot Studio, and Microsoft 365 Copilot through it | yes, as an API key in a header you name | no: Microsoft connects | yes, on a public HTTPS address |
| Copilot | Microsoft 365 Copilot (declarative-agent MCP plugin) | no: OAuth, Entra SSO or none | no | no |

## GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "higher-education": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/higher-education/mcp",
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
copilot mcp add --transport http higher-education https://ontology.school.edu/<platform>/higher-education/mcp \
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
    "higher-education": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/higher-education/mcp",
      "headers": {
        "Authorization": "Api-Token ${input:ontology-token}"
      }
    }
  }
}
```

Sources: https://code.visualstudio.com/docs/agents/reference/mcp-configuration and https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers

## GitHub Copilot coding agent

In the repository: **Settings > Copilot > MCP servers**, the **MCP configuration** JSON. Add an Agents secret named `COPILOT_MCP_ONTOLOGY_AUTH` holding `Api-Token <key>`. The coding agent does not support OAuth servers, so a header is the fit; it runs tools without asking, so issue the key for read toolsets only. GitHub makes the call, so the server must be public:

```json
{
  "mcpServers": {
    "higher-education": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/higher-education/mcp",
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

## Microsoft Copilot Studio and Microsoft 365 Copilot

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `your systems`, a description and the URL `https://ontology.school.edu/<platform>/higher-education/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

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

- Other assistants: [Claude](/developer/guides/ontology-connect-claude) · [ChatGPT](/developer/guides/ontology-connect-chatgpt) · [Gemini](/developer/guides/ontology-connect-gemini) · [Grok](/developer/guides/ontology-connect-grok) · [opencode, with screenshots of a real run](/developer/guides/ontology-connect-opencode)
- [Agents on os.ibl.ai, Cursor and your own code](/developer/guides/ontology-connect-agents)
- [Run the app and the connectors locally, then deploy them live](/developer/guides/ontology-run-locally-and-deploy)
