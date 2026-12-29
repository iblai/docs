# Cybersecurity: the `cybersecurity` MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/cybersecurity.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/cybersecurity.md). This page is generated — edit it in the repository, not here.

Security teams: endpoint detections, the SIEM, vulnerability scanners, Microsoft's security stack, on-call and identity.

Seeding this sector saves each of its 10 systems that has its credentials, then saves and deploys one MCP server named `cybersecurity` with their toolsets. Together the systems hold 127 tools. A system whose credentials are not set is skipped with a line saying which to set, so you seed only what you have.

## What the server contains

Tools that read are the system's GET calls. Other tools are POST, PUT, PATCH or DELETE calls; most change data, a few only ask a question (a search sent as a POST). By default the server gets each system's `-reads` toolset, and its `-writes` toolset only when every tool in it only asks a question. With writes asked for (`--writes`, or `ONTOLOGY_SEED_WRITES=1` at install) it gets every `-writes` toolset. The gateway treats any `-writes` toolset as writing: only a platform admin, or a grant that names it, reaches it ([permissions](/developer/guides/ontology-permissions)).

| System | Tools that read | Other tools | Toolsets by default | Environment variables |
| --- | ---: | ---: | --- | --- |
| [CrowdStrike Falcon](/developer/guides/connect-crowdstrike-falcon) | 11 | 4 | `crowdstrike-falcon-reads`, `crowdstrike-falcon-writes` | `CROWDSTRIKE_FALCON_BASE_URL`, `CROWDSTRIKE_FALCON_CLIENT_ID`, `CROWDSTRIKE_FALCON_SECRET` |
| [Splunk](/developer/guides/connect-splunk) | 11 | 2 | `splunk-reads`, `splunk-writes` | `SPLUNK_BASE_URL`, `SPLUNK_KEY` |
| [Microsoft Defender & Sentinel](/developer/guides/connect-microsoft-security) | 7 | 2 | `microsoft-security-reads` | `MICROSOFT_SECURITY_TOKEN_URL`, `MICROSOFT_SECURITY_CLIENT_ID`, `MICROSOFT_SECURITY_SECRET` |
| [PagerDuty](/developer/guides/connect-pagerduty) | 16 | 0 | `pagerduty-reads` | `PAGERDUTY_KEY` |
| [Okta](/developer/guides/connect-okta) | 11 | 3 | `okta-reads` | `OKTA_BASE_URL`, `OKTA_KEY` |
| [Microsoft Sentinel](/developer/guides/connect-microsoft-sentinel) | 11 | 4 | `microsoft-sentinel-reads` | `MICROSOFT_SENTINEL_BASE_URL`, `MICROSOFT_SENTINEL_TOKEN_URL`, `MICROSOFT_SENTINEL_CLIENT_ID`, `MICROSOFT_SENTINEL_SECRET` |
| [Elastic Security](/developer/guides/connect-elastic-security) | 12 | 2 | `elastic-security-reads` | `ELASTIC_SECURITY_BASE_URL`, `ELASTIC_SECURITY_KEY` |
| [Tenable Vulnerability Management](/developer/guides/connect-tenable) | 14 | 0 | `tenable-reads` | `TENABLE_KEY` |
| [Qualys VMDR](/developer/guides/connect-qualys) | 9 | 0 | `qualys-reads` | `QUALYS_BASE_URL`, `QUALYS_KEY` |
| [Rapid7 InsightVM](/developer/guides/connect-rapid7) | 5 | 3 | `rapid7-reads`, `rapid7-writes` | `RAPID7_BASE_URL`, `RAPID7_KEY` |

The names follow one rule: the system's id in capitals with `_` for `-`, then `_BASE_URL` (its address, when each customer has their own), `_TOKEN_URL`, `_CLIENT_ID`, `_SECRET`, `_REFRESH_TOKEN` or `_KEY`. Each system's page or guide says where its vendor issues them.

## The environment variables to set

Set the lines of the systems you have; leave out the rest.

```bash
# crowdstrike-falcon
CROWDSTRIKE_FALCON_BASE_URL=
CROWDSTRIKE_FALCON_CLIENT_ID=
CROWDSTRIKE_FALCON_SECRET=
# splunk
SPLUNK_BASE_URL=
SPLUNK_KEY=
# microsoft-security
MICROSOFT_SECURITY_TOKEN_URL=
MICROSOFT_SECURITY_CLIENT_ID=
MICROSOFT_SECURITY_SECRET=
# pagerduty
PAGERDUTY_KEY=
# okta
OKTA_BASE_URL=
OKTA_KEY=
# microsoft-sentinel
MICROSOFT_SENTINEL_BASE_URL=
MICROSOFT_SENTINEL_TOKEN_URL=
MICROSOFT_SENTINEL_CLIENT_ID=
MICROSOFT_SENTINEL_SECRET=
# elastic-security
ELASTIC_SECURITY_BASE_URL=
ELASTIC_SECURITY_KEY=
# tenable
TENABLE_KEY=
# qualys
QUALYS_BASE_URL=
QUALYS_KEY=
# rapid7
RAPID7_BASE_URL=
RAPID7_KEY=
```

## Three ways to get it

**1. In the console.** Open **Systems**, choose **HTTP API**, pick each system's tile and save it with what its vendor issued. Then make a server under **MCP servers**, tick the toolsets above and deploy it.

**2. With the seed script, against a running deployment.** Set the variables above in the shell, then:

```bash
node scripts/seed.mjs --sector cybersecurity --dry   # what would be sent, secrets hidden
ONTOLOGY_URL=https://ontology.example.com ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<session token> \
  node scripts/seed.mjs --sector cybersecurity
```

It saves each system that has its credentials through the console's own save (replacing one of the same name), then creates or updates the server `cybersecurity` and deploys it. A server already there keeps its sign-in, origins, hosts and toolsets and gains the new ones. `ONTOLOGY_TOKEN` must be the session token of a signed-in admin of the platform: `dm_token` in the browser's local storage for the console's address after signing in. A platform API key is refused by the console's management calls; it works only for agents calling a server. The session token expires, so this way suits a run by hand.

**3. At install, with no token.** Name the sector in the install's settings and the console seeds it in its own process each time it starts, for the platform it serves. See [seeding at install](/developer/guides/ontology-sectors#seeding-at-install).

```bash
ONTOLOGY_SEED_SECTORS=cybersecurity
```

## Attach it to an agent

Once deployed, the server answers at `https://<host>/<platform>/cybersecurity/mcp`. On os.ibl.ai, open the server in the console, press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent something only one of these systems can answer; the call shows under the server's **Activity** tab. Claude, Codex, Cursor and your own code connect to the same address: [connecting agents and clients](/developer/guides/ontology-connect-agents).
