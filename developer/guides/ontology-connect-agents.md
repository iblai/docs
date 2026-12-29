# Guide: connecting agents and clients

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/connect-agents.md`](https://github.com/iblai/ontology/blob/main/docs/guides/connect-agents.md). This page is generated — edit it in the repository, not here.

Every server has one endpoint on the platform's ontology server,
`https://<host>/<platform>/<slug>/mcp`, speaking MCP over streamable HTTP. A console hosted
elsewhere (the pages-only build) shows the server's second address,
`https://<host>/iblai/<platform>/<slug>/mcp`, which answers the same.
The examples below use the host `ontology.example.com`, the platform `acme` and the server
`institution`. Anything that speaks MCP can use it, provided it can reach the host and presents a
credential of that platform that the server accepts ([permissions.md](/developer/guides/ontology-permissions)).

![Server · Connect](https://raw.githubusercontent.com/iblai/ontology/main/docs/screenshots/07-server-connect.png)

One guide per assistant, each with every product of that family, its limits and the vendor's own
documentation: [Claude](/developer/guides/ontology-connect-claude) · [ChatGPT](/developer/guides/ontology-connect-chatgpt) ·
[Gemini](/developer/guides/ontology-connect-gemini) · [Microsoft and GitHub Copilot](/developer/guides/ontology-connect-copilot) ·
[Grok](/developer/guides/ontology-connect-grok) · [opencode, with screenshots of a real run](/developer/guides/ontology-connect-opencode). Each
[ready-made system's page](/developer/guides/ontology-systems) repeats them with that system's name filled in.
To get a server to connect to, on your machine and then live:
[run locally, then deploy](/developer/guides/ontology-run-locally-and-deploy).

## ibl.ai OS agents

Deploying a server writes its config and starts it on the platform's server. It registers nothing
on ibl.ai.
An agent gets the server when you attach it:

1. Open the server in the console and press **Attach** under **Connect**, or press **Attach a
   Server to an Agent** on **Agents**.
2. Pick the agent and the toolsets it may use. The console then, with your ibl.ai session:
   - creates an API key with your **Owner permissions**,
   - registers the server on ibl.ai for that agent alone, with the key as `Api-Token` and those
     toolsets as `x-ontology-toolsets`, which keeps the agent to them,
   - turns on the agent's MCP tool with that server.

   If a step fails, the steps before it are undone and the message says what was undone. A console
   hosted elsewhere first asks the server whether it keeps to the toolsets a call names; one at
   v1.4.1 or older does not, and nothing is made until it is updated.

3. Verify from the agent: ask "what tools do you have from institution?" and then a real question.
   The call appears under the server's **Activity** tab.

The agent only ever talks to ibl.ai; ibl.ai calls `https://<host>/<platform>/<slug>/mcp` on your
server, which must be reachable on 443 from ibl.ai's egress ([network.md](/developer/guides/ontology-network)). A
server that answers on `localhost` cannot be attached to an ibl.ai agent.

**From the OS instead.** The same connection can be made in the agent's own settings on
os.ibl.ai: **MCP**, then **Add Connector**, with the server's endpoint as **Connector Server**,
**API Key** as **Authentication Method**, **API-Token** as **Token Type** and, as **Token**, a
key that reaches the server's toolsets. A platform admin's key with **Owner permissions**, made
under **API** or with **Issue Token**, reaches every toolset the server offers, those that write too;
one issued for **Only the ticked toolsets** reaches just those. Watch, from 1:39:
[Connect the data source, create an MCP, and connect to an agent in 3 minutes](https://www.youtube.com/watch?v=gvjs9ZLCvrc&t=99s).

## Claude Desktop and Claude Code

Both read a `mcpServers` map. The person must reach the host (on the VPN, if it sits behind one)
and hold an API key that reaches the
server's toolsets: **MCP Gateway → New MCP Server** (or **Edit Server**) **→ Authentication → Issue
Token** creates one and shows it once. By default it has your **Owner permissions** and acts as you on
all of ibl.ai, so keep it to yourself; for someone else, choose **Only the ticked toolsets**
([permissions.md](/developer/guides/ontology-permissions#2-how-callers-sign-in)).

Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "institution": {
      "url": "https://ontology.example.com/acme/institution/mcp",
      "headers": { "Authorization": "Api-Token <token>" }
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http institution https://ontology.example.com/acme/institution/mcp \
  --header "Authorization: Api-Token <token>"
```

With an Entra auth service on the server, the client also sends the person's ID token in the header
the runtime expects (`entra_token` for a service named `entra`); the runtime verifies it itself.

## Codex CLI

`~/.codex/config.toml`:

```toml
[mcp_servers.institution]
url = "https://ontology.example.com/acme/institution/mcp"
http_headers = { Authorization = "Api-Token <token>" }
```

Keep the token out of the file if you can: put it in an environment variable and reference it the
way your Codex version supports (`bearer_token_env_var` on recent releases, which sends
`Authorization: Bearer`; the gateway accepts it).

## opencode

`opencode.json` takes a `remote` server with the header, the key read from the environment, and a
permission rule so the server's tools run without a prompt:

```json
{
  "permission": { "institution_*": "allow" },
  "mcp": {
    "institution": {
      "type": "remote",
      "url": "https://ontology.example.com/acme/institution/mcp",
      "headers": { "Authorization": "Api-Token {env:ONTOLOGY_TOKEN}" }
    }
  }
}
```

[connect-opencode.md](/developer/guides/ontology-connect-opencode) is a full walk-through, with five systems checked from
opencode against the servers' own answers.

## Cursor, Windsurf, other editors

Same shape as Claude Desktop: a `url` plus an `Authorization` header. Editors that only support
stdio can bridge with `mcp-remote`:

```json
{
  "mcpServers": {
    "institution": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.example.com/acme/institution/mcp",
        "--header",
        "Authorization: Api-Token <token>"
      ]
    }
  }
}
```

## Your own code

Python, official MCP SDK:

```python
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

URL = "https://ontology.example.com/acme/institution/mcp"
AUTH = {"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]}

async with streamablehttp_client(URL, headers=AUTH) as (read, write, _):
    async with ClientSession(read, write) as s:
        await s.initialize()
        tools = await s.list_tools()
        rows = await s.call_tool("at_risk_students", {"term": "2026-FA"})
```

Smoke test with cURL:

```bash
curl -sS -X POST https://ontology.example.com/acme/institution/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

To check a whole server the same way an agent calls it, run the smoke test from a checkout of
this repository. It checks the refusals (no key, a made-up key, an origin off the list), the
handshake, `tools/list`, and every `search_…` tool with the `get_…` that goes with it. It only
reads, and it paces itself under the tool-call limit:

```bash
MCP_AUTHORIZATION="Api-Token $ONTOLOGY_TOKEN" \
  node scripts/mcp-smoke.mjs https://ontology.example.com/acme/institution/mcp
```

Add `--insecure` for a server at `https://localhost`, whose certificate is Caddy's own; a run
without Caddy is plain `http://localhost:3000/…` and needs no flag. Without `MCP_AUTHORIZATION`
it checks the refusals only.

## A client on the same machine

A server run on your own machine ([dev_local.md](/developer/guides/ontology-dev-local)) answers at
`http://localhost:3000/<platform>/<slug>/mcp`, to MCP clients on that machine only. Issue a token
under the server's **Tokens & Origins** tab, and use the address and the snippets its **Connect**
tab shows. A browser client served from this machine (any `http://localhost:<port>` origin) is
taken as well.

## Browser-based agents and apps

claude.ai, os.ibl.ai and your own web apps call from a browser and send an `Origin` header. Add
each origin under **Allowed Origins** on the server, or the gateway refuses the call before it looks
at the token.

## What a caller sees

- `tools/list` returns only the tools in the toolsets the caller's grants reach. Two people with
  different policies see different lists from the same URL.
- A call with the header `x-ontology-toolsets: advising,enrollment` is served only those toolsets, of
  the ones the caller reaches. It keeps a client that holds a wide key to the tools it needs; it does
  not limit the key itself.
- Tool descriptions carry the certified definition of the term ("Student = a person admitted to and
  enrolled in ≥1 program"), which is what makes agents pick the right tool.
- `ask_question` (when included) accepts natural language, answers with certified SQL, and returns
  the SQL and the provenance alongside the rows. When the engine's model gives no answer it fails,
  and says whether the server holds a model key ([a model](/developer/guides/ontology-operations#a-model)).

## Troubleshooting

| Response                                 | Meaning                                                                            | Fix                                                                                                                                                |
| ---------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `403`, origin not allowed                | browser origin not on the server's list                                            | add it under Allowed Origins and deploy again                                                                                                      |
| `403`, host not allowed                  | the address's host name is not on the server's list                                | add it, or `*.name`, under Allowed Hosts and deploy again                                                                                          |
| refused over plain HTTP                  | the credential did not arrive over HTTPS                                           | call over HTTPS; the proxy must send `X-Forwarded-Proto`                                                                                           |
| `401`                                    | credential missing, expired or revoked                                             | issue a new key                                                                                                                                    |
| ibl.ai's refusal, in its own words       | the credential belongs to another platform                                         | use a key issued on the platform in the address                                                                                                    |
| `403`, no toolset                        | credential valid but reaches no toolset                                            | add the toolset's `Ontology:` policy to the key or its group                                                                                       |
| JSON-RPC error `-32003`                  | the tool is outside the toolsets the caller reaches, or an agent was attached with | grant the policy of the toolset that holds it; for an agent, revoke its key, remove its MCP server on ibl.ai and attach it again with that toolset |
| `429`                                    | over 120 requests or 30 tool calls a minute                                        | slow down; the limit is per caller                                                                                                                 |
| `503`                                    | ibl.ai did not answer the grant check                                              | retry; nothing was kept                                                                                                                            |
| `503`, a firewall blocked this server    | a firewall stopped the server's call before ibl.ai saw it                          | send ibl.ai the `cf-ray` from the message; until then, a platform admin's key with **Owner permissions** may still get in                          |
| `503`, `ONTOLOGY_PLATFORM` is not set    | the server has an engine but names no platform                                     | the server's operator sets it ([install.md](/developer/guides/ontology-install))                                                                                        |
| `403`, serves another platform           | its `ONTOLOGY_PLATFORM` names another platform                                     | use the address of that platform's own server                                                                                                      |
| `404`, the console's pages               | the address is a pages-only console's, not a server                                | use `https://<host>/<platform>/<slug>/mcp`                                                                                                         |
| timeout from an ibl.ai agent             | ibl.ai egress not allowed inbound                                                  | firewall rule for ibl.ai egress on 443                                                                                                             |
| works with cURL, not from Claude Desktop | client not on the VPN                                                              | connect to the VPN first                                                                                                                           |
