# Higher education: the `higher-education` MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/higher-education.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/higher-education.md). This page is generated — edit it in the repository, not here.

Colleges and universities: the learning management systems, the student information systems, HR and finance, CRM, advancement and the 1EdTech rostering standards.

Seeding this sector saves each of its 12 systems that has its credentials, then saves and deploys one MCP server named `higher-education` with their toolsets. Together the systems hold 177 tools. A system whose credentials are not set is skipped with a line saying which to set, so you seed only what you have.

## What the server contains

Tools that read are the system's GET calls. Other tools are POST, PUT, PATCH or DELETE calls; most change data, a few only ask a question (a search sent as a POST). By default the server gets each system's `-reads` toolset, and its `-writes` toolset only when every tool in it only asks a question. With writes asked for (`--writes`, or `ONTOLOGY_SEED_WRITES=1` at install) it gets every `-writes` toolset. The gateway treats any `-writes` toolset as writing: only a platform admin, or a grant that names it, reaches it ([permissions](/developer/guides/ontology-permissions)).

| System | Tools that read | Other tools | Toolsets by default | Environment variables |
| --- | ---: | ---: | --- | --- |
| [Canvas LMS](/developer/guides/connect-canvas) | 11 | 5 | `canvas-reads` | `CANVAS_BASE_URL`, `CANVAS_KEY` |
| [Blackboard Learn](/developer/guides/connect-blackboard) | 12 | 3 | `blackboard-reads` | `BLACKBOARD_BASE_URL`, `BLACKBOARD_CLIENT_ID`, `BLACKBOARD_SECRET` |
| [D2L Brightspace](/developer/guides/connect-brightspace) | 13 | 0 | `brightspace-reads` | `BRIGHTSPACE_BASE_URL`, `BRIGHTSPACE_CLIENT_ID`, `BRIGHTSPACE_SECRET`, `BRIGHTSPACE_REFRESH_TOKEN` |
| [Moodle](/developer/guides/connect-moodle) | 13 | 0 | `moodle-reads` | `MOODLE_BASE_URL`, `MOODLE_KEY` |
| [Ellucian Colleague](/developer/guides/connect-ellucian-colleague) | 18 | 0 | `ellucian-colleague-reads` | `ELLUCIAN_COLLEAGUE_SECRET` |
| [Ellucian Banner](/developer/guides/connect-ellucian-banner) | 18 | 0 | `ellucian-banner-reads` | `ELLUCIAN_BANNER_SECRET` |
| [Workday](/developer/guides/connect-workday) | 13 | 0 | `workday-reads` | `WORKDAY_BASE_URL`, `WORKDAY_TOKEN_URL`, `WORKDAY_CLIENT_ID`, `WORKDAY_SECRET`, `WORKDAY_REFRESH_TOKEN` |
| [Salesforce Education Cloud](/developer/guides/connect-salesforce-education) | 7 | 0 | `salesforce-education-reads` | `SALESFORCE_EDUCATION_BASE_URL`, `SALESFORCE_EDUCATION_CLIENT_ID`, `SALESFORCE_EDUCATION_SECRET` |
| [Blackbaud Raiser's Edge NXT](/developer/guides/connect-raisers-edge-nxt) | 15 | 0 | `raisers-edge-nxt-reads` | `RAISERS_EDGE_NXT_CLIENT_ID`, `RAISERS_EDGE_NXT_SECRET`, `RAISERS_EDGE_NXT_REFRESH_TOKEN`, `RAISERS_EDGE_NXT_KEY` |
| [Anthology Reach](/developer/guides/connect-anthology-reach) | 13 | 0 | `anthology-reach-reads` | `ANTHOLOGY_REACH_BASE_URL`, `ANTHOLOGY_REACH_TOKEN_URL`, `ANTHOLOGY_REACH_CLIENT_ID`, `ANTHOLOGY_REACH_SECRET` |
| [1EdTech Edu-API](/developer/guides/connect-edu-api) | 15 | 0 | `edu-api-reads` | `EDU_API_BASE_URL`, `EDU_API_TOKEN_URL`, `EDU_API_CLIENT_ID`, `EDU_API_SECRET` |
| [OneRoster 1.2](/developer/guides/connect-oneroster) | 19 | 2 | `oneroster-reads` | `ONEROSTER_BASE_URL`, `ONEROSTER_TOKEN_URL`, `ONEROSTER_CLIENT_ID`, `ONEROSTER_SECRET` |

The names follow one rule: the system's id in capitals with `_` for `-`, then `_BASE_URL` (its address, when each customer has their own), `_TOKEN_URL`, `_CLIENT_ID`, `_SECRET`, `_REFRESH_TOKEN` or `_KEY`. Each system's page or guide says where its vendor issues them.

## The environment variables to set

Set the lines of the systems you have; leave out the rest.

```bash
# canvas
CANVAS_BASE_URL=
CANVAS_KEY=
# blackboard
BLACKBOARD_BASE_URL=
BLACKBOARD_CLIENT_ID=
BLACKBOARD_SECRET=
# brightspace
BRIGHTSPACE_BASE_URL=
BRIGHTSPACE_CLIENT_ID=
BRIGHTSPACE_SECRET=
BRIGHTSPACE_REFRESH_TOKEN=
# moodle
MOODLE_BASE_URL=
MOODLE_KEY=
# ellucian-colleague
ELLUCIAN_COLLEAGUE_SECRET=
# ellucian-banner
ELLUCIAN_BANNER_SECRET=
# workday
WORKDAY_BASE_URL=
WORKDAY_TOKEN_URL=
WORKDAY_CLIENT_ID=
WORKDAY_SECRET=
WORKDAY_REFRESH_TOKEN=
# salesforce-education
SALESFORCE_EDUCATION_BASE_URL=
SALESFORCE_EDUCATION_CLIENT_ID=
SALESFORCE_EDUCATION_SECRET=
# raisers-edge-nxt
RAISERS_EDGE_NXT_CLIENT_ID=
RAISERS_EDGE_NXT_SECRET=
RAISERS_EDGE_NXT_REFRESH_TOKEN=
RAISERS_EDGE_NXT_KEY=
# anthology-reach
ANTHOLOGY_REACH_BASE_URL=
ANTHOLOGY_REACH_TOKEN_URL=
ANTHOLOGY_REACH_CLIENT_ID=
ANTHOLOGY_REACH_SECRET=
# edu-api
EDU_API_BASE_URL=
EDU_API_TOKEN_URL=
EDU_API_CLIENT_ID=
EDU_API_SECRET=
# oneroster
ONEROSTER_BASE_URL=
ONEROSTER_TOKEN_URL=
ONEROSTER_CLIENT_ID=
ONEROSTER_SECRET=
```

## Three ways to get it

**1. In the console.** Open **Systems**, choose **HTTP API**, pick each system's tile and save it with what its vendor issued. Then make a server under **MCP servers**, tick the toolsets above and deploy it.

**2. With the seed script, against a running deployment.** Set the variables above in the shell, then:

```bash
node scripts/seed.mjs --sector higher-education --dry   # what would be sent, secrets hidden
ONTOLOGY_URL=https://ontology.example.com ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<session token> \
  node scripts/seed.mjs --sector higher-education
```

It saves each system that has its credentials through the console's own save (replacing one of the same name), then creates or updates the server `higher-education` and deploys it. A server already there keeps its sign-in, origins, hosts and toolsets and gains the new ones. `ONTOLOGY_TOKEN` must be the session token of a signed-in admin of the platform: `dm_token` in the browser's local storage for the console's address after signing in. A platform API key is refused by the console's management calls; it works only for agents calling a server. The session token expires, so this way suits a run by hand.

**3. At install, with no token.** Name the sector in the install's settings and the console seeds it in its own process each time it starts, for the platform it serves. See [seeding at install](/developer/guides/ontology-sectors#seeding-at-install).

```bash
ONTOLOGY_SEED_SECTORS=higher-education
```

## Attach it to an agent

Once deployed, the server answers at `https://<host>/<platform>/higher-education/mcp`. On os.ibl.ai, open the server in the console, press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent something only one of these systems can answer; the call shows under the server's **Activity** tab. Claude, Codex, Cursor and your own code connect to the same address: [connecting agents and clients](/developer/guides/ontology-connect-agents).
