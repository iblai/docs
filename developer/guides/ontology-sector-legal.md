# Legal: the `legal` MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/legal.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/legal.md). This page is generated — edit it in the repository, not here.

Law firms and legal departments: matters and billing, e-discovery, contracts and signatures.

Seeding this sector saves each of its 5 systems that has its credentials, then saves and deploys one MCP server named `legal` with their toolsets. Together the systems hold 66 tools. A system whose credentials are not set is skipped with a line saying which to set, so you seed only what you have.

## What the server contains

Tools that read are the system's GET calls. Other tools are POST, PUT, PATCH or DELETE calls; most change data, a few only ask a question (a search sent as a POST). By default the server gets each system's `-reads` toolset, and its `-writes` toolset only when every tool in it only asks a question. With writes asked for (`--writes`, or `ONTOLOGY_SEED_WRITES=1` at install) it gets every `-writes` toolset. The gateway treats any `-writes` toolset as writing: only a platform admin, or a grant that names it, reaches it ([permissions](/developer/guides/ontology-permissions)).

| System | Tools that read | Other tools | Toolsets by default | Environment variables |
| --- | ---: | ---: | --- | --- |
| Clio Manage | 11 | 3 | `clio-reads` | `CLIO_CLIENT_ID`, `CLIO_SECRET`, `CLIO_REFRESH_TOKEN` |
| [Relativity](/developer/guides/connect-relativity) | 6 | 6 | `relativity-reads`, `relativity-writes` | `RELATIVITY_BASE_URL`, `RELATIVITY_CLIENT_ID`, `RELATIVITY_SECRET` |
| [Everlaw](/developer/guides/connect-everlaw) | 12 | 1 | `everlaw-reads`, `everlaw-writes` | `EVERLAW_BASE_URL`, `EVERLAW_KEY` |
| [Ironclad](/developer/guides/connect-ironclad) | 13 | 1 | `ironclad-reads` | `IRONCLAD_BASE_URL`, `IRONCLAD_CLIENT_ID`, `IRONCLAD_SECRET`, `IRONCLAD_KEY` |
| [DocuSign eSignature](/developer/guides/connect-docusign) | 12 | 1 | `docusign-reads` | `DOCUSIGN_BASE_URL`, `DOCUSIGN_CLIENT_ID`, `DOCUSIGN_SECRET`, `DOCUSIGN_REFRESH_TOKEN` |

The names follow one rule: the system's id in capitals with `_` for `-`, then `_BASE_URL` (its address, when each customer has their own), `_TOKEN_URL`, `_CLIENT_ID`, `_SECRET`, `_REFRESH_TOKEN` or `_KEY`. Each system's page or guide says where its vendor issues them.

## The environment variables to set

Set the lines of the systems you have; leave out the rest.

```bash
# clio
CLIO_CLIENT_ID=
CLIO_SECRET=
CLIO_REFRESH_TOKEN=
# relativity
RELATIVITY_BASE_URL=
RELATIVITY_CLIENT_ID=
RELATIVITY_SECRET=
# everlaw
EVERLAW_BASE_URL=
EVERLAW_KEY=
# ironclad
IRONCLAD_BASE_URL=
IRONCLAD_CLIENT_ID=
IRONCLAD_SECRET=
IRONCLAD_KEY=
# docusign
DOCUSIGN_BASE_URL=
DOCUSIGN_CLIENT_ID=
DOCUSIGN_SECRET=
DOCUSIGN_REFRESH_TOKEN=
```

## Three ways to get it

**1. In the console.** Open **Systems**, choose **HTTP API**, pick each system's tile and save it with what its vendor issued. Then make a server under **MCP servers**, tick the toolsets above and deploy it.

**2. With the seed script, against a running deployment.** Set the variables above in the shell, then:

```bash
node scripts/seed.mjs --sector legal --dry   # what would be sent, secrets hidden
ONTOLOGY_URL=https://ontology.example.com ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<session token> \
  node scripts/seed.mjs --sector legal
```

It saves each system that has its credentials through the console's own save (replacing one of the same name), then creates or updates the server `legal` and deploys it. A server already there keeps its sign-in, origins, hosts and toolsets and gains the new ones. `ONTOLOGY_TOKEN` must be the session token of a signed-in admin of the platform: `dm_token` in the browser's local storage for the console's address after signing in. A platform API key is refused by the console's management calls; it works only for agents calling a server. The session token expires, so this way suits a run by hand.

**3. At install, with no token.** Name the sector in the install's settings and the console seeds it in its own process each time it starts, for the platform it serves. See [seeding at install](/developer/guides/ontology-sectors#seeding-at-install).

```bash
ONTOLOGY_SEED_SECTORS=legal
```

## Attach it to an agent

Once deployed, the server answers at `https://<host>/<platform>/legal/mcp`. On os.ibl.ai, open the server in the console, press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent something only one of these systems can answer; the call shows under the server's **Activity** tab. Claude, Codex, Cursor and your own code connect to the same address: [connecting agents and clients](/developer/guides/ontology-connect-agents).
