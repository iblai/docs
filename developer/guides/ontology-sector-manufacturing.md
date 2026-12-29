# Manufacturing: the `manufacturing` MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/manufacturing.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/manufacturing.md). This page is generated — edit it in the repository, not here.

Manufacturers: the ERP, asset maintenance, plant process data, product design data and service tickets.

Seeding this sector saves each of its 8 systems that has its credentials, then saves and deploys one MCP server named `manufacturing` with their toolsets. Together the systems hold 103 tools. A system whose credentials are not set is skipped with a line saying which to set, so you seed only what you have.

## What the server contains

Tools that read are the system's GET calls. Other tools are POST, PUT, PATCH or DELETE calls; most change data, a few only ask a question (a search sent as a POST). By default the server gets each system's `-reads` toolset, and its `-writes` toolset only when every tool in it only asks a question. With writes asked for (`--writes`, or `ONTOLOGY_SEED_WRITES=1` at install) it gets every `-writes` toolset. The gateway treats any `-writes` toolset as writing: only a platform admin, or a grant that names it, reaches it ([permissions](/developer/guides/ontology-permissions)).

| System | Tools that read | Other tools | Toolsets by default | Environment variables |
| --- | ---: | ---: | --- | --- |
| [SAP S/4HANA Cloud](/developer/guides/connect-sap-s4hana) | 12 | 0 | `sap-s4hana-reads` | `SAP_S4HANA_BASE_URL`, `SAP_S4HANA_KEY` |
| [Oracle NetSuite](/developer/guides/connect-oracle-netsuite) | 15 | 0 | `oracle-netsuite-reads` | `ORACLE_NETSUITE_BASE_URL`, `ORACLE_NETSUITE_CLIENT_ID`, `ORACLE_NETSUITE_SECRET`, `ORACLE_NETSUITE_REFRESH_TOKEN` |
| [IBM Maximo](/developer/guides/connect-ibm-maximo) | 11 | 1 | `ibm-maximo-reads` | `IBM_MAXIMO_BASE_URL`, `IBM_MAXIMO_KEY` |
| [AVEVA PI System](/developer/guides/connect-aveva-pi) | 14 | 0 | `aveva-pi-reads` | `AVEVA_PI_BASE_URL`, `AVEVA_PI_KEY` |
| [Plex Smart Manufacturing](/developer/guides/connect-plex) | 16 | 0 | `plex-reads` | `PLEX_KEY` |
| [Autodesk Fusion](/developer/guides/connect-autodesk-fusion) | 13 | 0 | `autodesk-fusion-reads` | `AUTODESK_FUSION_CLIENT_ID`, `AUTODESK_FUSION_SECRET`, `AUTODESK_FUSION_REFRESH_TOKEN` |
| [PTC Windchill](/developer/guides/connect-ptc-windchill) | 8 | 0 | `ptc-windchill-reads` | `PTC_WINDCHILL_BASE_URL`, `PTC_WINDCHILL_KEY` |
| [ServiceNow](/developer/guides/connect-servicenow) | 11 | 2 | `servicenow-reads` | `SERVICENOW_BASE_URL`, `SERVICENOW_CLIENT_ID`, `SERVICENOW_SECRET` |

The names follow one rule: the system's id in capitals with `_` for `-`, then `_BASE_URL` (its address, when each customer has their own), `_TOKEN_URL`, `_CLIENT_ID`, `_SECRET`, `_REFRESH_TOKEN` or `_KEY`. Each system's page or guide says where its vendor issues them.

## The environment variables to set

Set the lines of the systems you have; leave out the rest.

```bash
# sap-s4hana
SAP_S4HANA_BASE_URL=
SAP_S4HANA_KEY=
# oracle-netsuite
ORACLE_NETSUITE_BASE_URL=
ORACLE_NETSUITE_CLIENT_ID=
ORACLE_NETSUITE_SECRET=
ORACLE_NETSUITE_REFRESH_TOKEN=
# ibm-maximo
IBM_MAXIMO_BASE_URL=
IBM_MAXIMO_KEY=
# aveva-pi
AVEVA_PI_BASE_URL=
AVEVA_PI_KEY=
# plex
PLEX_KEY=
# autodesk-fusion
AUTODESK_FUSION_CLIENT_ID=
AUTODESK_FUSION_SECRET=
AUTODESK_FUSION_REFRESH_TOKEN=
# ptc-windchill
PTC_WINDCHILL_BASE_URL=
PTC_WINDCHILL_KEY=
# servicenow
SERVICENOW_BASE_URL=
SERVICENOW_CLIENT_ID=
SERVICENOW_SECRET=
```

## Three ways to get it

**1. In the console.** Open **Systems**, choose **HTTP API**, pick each system's tile and save it with what its vendor issued. Then make a server under **MCP servers**, tick the toolsets above and deploy it.

**2. With the seed script, against a running deployment.** Set the variables above in the shell, then:

```bash
node scripts/seed.mjs --sector manufacturing --dry   # what would be sent, secrets hidden
ONTOLOGY_URL=https://ontology.example.com ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<session token> \
  node scripts/seed.mjs --sector manufacturing
```

It saves each system that has its credentials through the console's own save (replacing one of the same name), then creates or updates the server `manufacturing` and deploys it. A server already there keeps its sign-in, origins, hosts and toolsets and gains the new ones. `ONTOLOGY_TOKEN` must be the session token of a signed-in admin of the platform: `dm_token` in the browser's local storage for the console's address after signing in. A platform API key is refused by the console's management calls; it works only for agents calling a server. The session token expires, so this way suits a run by hand.

**3. At install, with no token.** Name the sector in the install's settings and the console seeds it in its own process each time it starts, for the platform it serves. See [seeding at install](/developer/guides/ontology-sectors#seeding-at-install).

```bash
ONTOLOGY_SEED_SECTORS=manufacturing
```

## Attach it to an agent

Once deployed, the server answers at `https://<host>/<platform>/manufacturing/mcp`. On os.ibl.ai, open the server in the console, press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent something only one of these systems can answer; the call shows under the server's **Activity** tab. Claude, Codex, Cursor and your own code connect to the same address: [connecting agents and clients](/developer/guides/ontology-connect-agents).
