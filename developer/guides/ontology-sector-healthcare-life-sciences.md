# Healthcare and life sciences: the `healthcare-life-sciences` MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/healthcare-life-sciences.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/healthcare-life-sciences.md). This page is generated — edit it in the repository, not here.

Hospitals, health systems and life-science companies: the EHR over FHIR, claims, the lab notebook, regulated documents, trial data and the public research registries.

Seeding this sector saves each of its 10 systems that has its credentials, then saves and deploys one MCP server named `healthcare-life-sciences` with their toolsets. Together the systems hold 135 tools. A system whose credentials are not set is skipped with a line saying which to set, so you seed only what you have. `clinicaltrials-gov`, `pubmed` take no key and always seed.

## What the server contains

Tools that read are the system's GET calls. Other tools are POST, PUT, PATCH or DELETE calls; most change data, a few only ask a question (a search sent as a POST). By default the server gets each system's `-reads` toolset, and its `-writes` toolset only when every tool in it only asks a question. With writes asked for (`--writes`, or `ONTOLOGY_SEED_WRITES=1` at install) it gets every `-writes` toolset. The gateway treats any `-writes` toolset as writing: only a platform admin, or a grant that names it, reaches it ([permissions](/developer/guides/ontology-permissions)).

| System | Tools that read | Other tools | Toolsets by default | Environment variables |
| --- | ---: | ---: | --- | --- |
| [HL7 FHIR R4](/developer/guides/connect-fhir) | 15 | 0 | `fhir-reads` | `FHIR_BASE_URL`, `FHIR_TOKEN_URL`, `FHIR_CLIENT_ID`, `FHIR_SECRET` |
| [ClinicalTrials.gov](/developer/guides/connect-clinicaltrials-gov) | 9 | 0 | `clinicaltrials-gov-reads` | none |
| [PubMed (NCBI E-utilities)](/developer/guides/connect-pubmed) | 14 | 0 | `pubmed-reads` | none |
| Change Healthcare | 1 | 3 | `change-healthcare-reads` | `CHANGE_HEALTHCARE_CLIENT_ID`, `CHANGE_HEALTHCARE_SECRET` |
| [Epic](/developer/guides/connect-epic) | 16 | 0 | `epic-reads` | `EPIC_BASE_URL`, `EPIC_TOKEN_URL`, `EPIC_CLIENT_ID`, `EPIC_SECRET`, `EPIC_REFRESH_TOKEN` |
| [Oracle Health Millennium](/developer/guides/connect-oracle-health) | 16 | 0 | `oracle-health-reads` | `ORACLE_HEALTH_BASE_URL`, `ORACLE_HEALTH_TOKEN_URL`, `ORACLE_HEALTH_CLIENT_ID`, `ORACLE_HEALTH_SECRET` |
| [athenahealth athenaOne](/developer/guides/connect-athenahealth) | 16 | 0 | `athenahealth-reads` | `ATHENAHEALTH_CLIENT_ID`, `ATHENAHEALTH_SECRET` |
| [Benchling](/developer/guides/connect-benchling) | 15 | 1 | `benchling-reads`, `benchling-writes` | `BENCHLING_BASE_URL`, `BENCHLING_CLIENT_ID`, `BENCHLING_SECRET` |
| [Veeva Vault](/developer/guides/connect-veeva-vault) | 15 | 1 | `veeva-vault-reads`, `veeva-vault-writes` | `VEEVA_VAULT_BASE_URL`, `VEEVA_VAULT_KEY` |
| [Medidata Rave EDC](/developer/guides/connect-medidata-rave) | 13 | 0 | `medidata-rave-reads` | `MEDIDATA_RAVE_BASE_URL`, `MEDIDATA_RAVE_KEY` |

The names follow one rule: the system's id in capitals with `_` for `-`, then `_BASE_URL` (its address, when each customer has their own), `_TOKEN_URL`, `_CLIENT_ID`, `_SECRET`, `_REFRESH_TOKEN` or `_KEY`. Each system's page or guide says where its vendor issues them.

## The environment variables to set

Set the lines of the systems you have; leave out the rest.

```bash
# fhir
FHIR_BASE_URL=
FHIR_TOKEN_URL=
FHIR_CLIENT_ID=
FHIR_SECRET=
# change-healthcare
CHANGE_HEALTHCARE_CLIENT_ID=
CHANGE_HEALTHCARE_SECRET=
# epic
EPIC_BASE_URL=
EPIC_TOKEN_URL=
EPIC_CLIENT_ID=
EPIC_SECRET=
EPIC_REFRESH_TOKEN=
# oracle-health
ORACLE_HEALTH_BASE_URL=
ORACLE_HEALTH_TOKEN_URL=
ORACLE_HEALTH_CLIENT_ID=
ORACLE_HEALTH_SECRET=
# athenahealth
ATHENAHEALTH_CLIENT_ID=
ATHENAHEALTH_SECRET=
# benchling
BENCHLING_BASE_URL=
BENCHLING_CLIENT_ID=
BENCHLING_SECRET=
# veeva-vault
VEEVA_VAULT_BASE_URL=
VEEVA_VAULT_KEY=
# medidata-rave
MEDIDATA_RAVE_BASE_URL=
MEDIDATA_RAVE_KEY=
```

## Three ways to get it

**1. In the console.** Open **Systems**, choose **HTTP API**, pick each system's tile and save it with what its vendor issued. Then make a server under **MCP servers**, tick the toolsets above and deploy it.

**2. With the seed script, against a running deployment.** Set the variables above in the shell, then:

```bash
node scripts/seed.mjs --sector healthcare-life-sciences --dry   # what would be sent, secrets hidden
ONTOLOGY_URL=https://ontology.example.com ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<session token> \
  node scripts/seed.mjs --sector healthcare-life-sciences
```

It saves each system that has its credentials through the console's own save (replacing one of the same name), then creates or updates the server `healthcare-life-sciences` and deploys it. A server already there keeps its sign-in, origins, hosts and toolsets and gains the new ones. `ONTOLOGY_TOKEN` must be the session token of a signed-in admin of the platform: `dm_token` in the browser's local storage for the console's address after signing in. A platform API key is refused by the console's management calls; it works only for agents calling a server. The session token expires, so this way suits a run by hand.

**3. At install, with no token.** Name the sector in the install's settings and the console seeds it in its own process each time it starts, for the platform it serves. See [seeding at install](/developer/guides/ontology-sectors#seeding-at-install).

```bash
ONTOLOGY_SEED_SECTORS=healthcare-life-sciences
```

## Attach it to an agent

Once deployed, the server answers at `https://<host>/<platform>/healthcare-life-sciences/mcp`. On os.ibl.ai, open the server in the console, press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent something only one of these systems can answer; the call shows under the server's **Activity** tab. Claude, Codex, Cursor and your own code connect to the same address: [connecting agents and clients](/developer/guides/ontology-connect-agents).
