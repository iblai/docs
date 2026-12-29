# K-12: the `k-12` MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/k-12.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/k-12.md). This page is generated — edit it in the repository, not here.

School districts: rostering, the student information systems and the learning management systems schools use.

Seeding this sector saves each of its 11 systems that has its credentials, then saves and deploys one MCP server named `k-12` with their toolsets. Together the systems hold 168 tools. A system whose credentials are not set is skipped with a line saying which to set, so you seed only what you have.

## What the server contains

Tools that read are the system's GET calls. Other tools are POST, PUT, PATCH or DELETE calls; most change data, a few only ask a question (a search sent as a POST). By default the server gets each system's `-reads` toolset, and its `-writes` toolset only when every tool in it only asks a question. With writes asked for (`--writes`, or `ONTOLOGY_SEED_WRITES=1` at install) it gets every `-writes` toolset. The gateway treats any `-writes` toolset as writing: only a platform admin, or a grant that names it, reaches it ([permissions](/developer/guides/ontology-permissions)).

| System | Tools that read | Other tools | Toolsets by default | Environment variables |
| --- | ---: | ---: | --- | --- |
| [Clever](/developer/guides/connect-clever) | 14 | 0 | `clever-reads` | `CLEVER_KEY` |
| [ClassLink Roster Server](/developer/guides/connect-classlink) | 15 | 0 | `classlink-reads` | `CLASSLINK_BASE_URL`, `CLASSLINK_KEY` |
| [Google Classroom](/developer/guides/connect-google-classroom) | 12 | 4 | `google-classroom-reads` | `GOOGLE_CLASSROOM_CLIENT_ID`, `GOOGLE_CLASSROOM_SECRET`, `GOOGLE_CLASSROOM_REFRESH_TOKEN` |
| [Infinite Campus](/developer/guides/connect-infinite-campus) | 15 | 0 | `infinite-campus-reads` | `INFINITE_CAMPUS_BASE_URL`, `INFINITE_CAMPUS_TOKEN_URL`, `INFINITE_CAMPUS_CLIENT_ID`, `INFINITE_CAMPUS_SECRET` |
| [Skyward SMS 2.0](/developer/guides/connect-skyward) | 15 | 0 | `skyward-reads` | `SKYWARD_BASE_URL`, `SKYWARD_CLIENT_ID`, `SKYWARD_SECRET` |
| [Schoology](/developer/guides/connect-schoology) | 15 | 0 | `schoology-reads` | `SCHOOLOGY_CLIENT_ID`, `SCHOOLOGY_SECRET` |
| [Canvas LMS](/developer/guides/connect-canvas) | 11 | 5 | `canvas-reads` | `CANVAS_BASE_URL`, `CANVAS_KEY` |
| [Moodle](/developer/guides/connect-moodle) | 13 | 0 | `moodle-reads` | `MOODLE_BASE_URL`, `MOODLE_KEY` |
| [D2L Brightspace](/developer/guides/connect-brightspace) | 13 | 0 | `brightspace-reads` | `BRIGHTSPACE_BASE_URL`, `BRIGHTSPACE_CLIENT_ID`, `BRIGHTSPACE_SECRET`, `BRIGHTSPACE_REFRESH_TOKEN` |
| [Blackboard Learn](/developer/guides/connect-blackboard) | 12 | 3 | `blackboard-reads` | `BLACKBOARD_BASE_URL`, `BLACKBOARD_CLIENT_ID`, `BLACKBOARD_SECRET` |
| [OneRoster 1.2](/developer/guides/connect-oneroster) | 19 | 2 | `oneroster-reads` | `ONEROSTER_BASE_URL`, `ONEROSTER_TOKEN_URL`, `ONEROSTER_CLIENT_ID`, `ONEROSTER_SECRET` |

The names follow one rule: the system's id in capitals with `_` for `-`, then `_BASE_URL` (its address, when each customer has their own), `_TOKEN_URL`, `_CLIENT_ID`, `_SECRET`, `_REFRESH_TOKEN` or `_KEY`. Each system's page or guide says where its vendor issues them.

## The environment variables to set

Set the lines of the systems you have; leave out the rest.

```bash
# clever
CLEVER_KEY=
# classlink
CLASSLINK_BASE_URL=
CLASSLINK_KEY=
# google-classroom
GOOGLE_CLASSROOM_CLIENT_ID=
GOOGLE_CLASSROOM_SECRET=
GOOGLE_CLASSROOM_REFRESH_TOKEN=
# infinite-campus
INFINITE_CAMPUS_BASE_URL=
INFINITE_CAMPUS_TOKEN_URL=
INFINITE_CAMPUS_CLIENT_ID=
INFINITE_CAMPUS_SECRET=
# skyward
SKYWARD_BASE_URL=
SKYWARD_CLIENT_ID=
SKYWARD_SECRET=
# schoology
SCHOOLOGY_CLIENT_ID=
SCHOOLOGY_SECRET=
# canvas
CANVAS_BASE_URL=
CANVAS_KEY=
# moodle
MOODLE_BASE_URL=
MOODLE_KEY=
# brightspace
BRIGHTSPACE_BASE_URL=
BRIGHTSPACE_CLIENT_ID=
BRIGHTSPACE_SECRET=
BRIGHTSPACE_REFRESH_TOKEN=
# blackboard
BLACKBOARD_BASE_URL=
BLACKBOARD_CLIENT_ID=
BLACKBOARD_SECRET=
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
node scripts/seed.mjs --sector k-12 --dry   # what would be sent, secrets hidden
ONTOLOGY_URL=https://ontology.example.com ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<session token> \
  node scripts/seed.mjs --sector k-12
```

It saves each system that has its credentials through the console's own save (replacing one of the same name), then creates or updates the server `k-12` and deploys it. A server already there keeps its sign-in, origins, hosts and toolsets and gains the new ones. `ONTOLOGY_TOKEN` must be the session token of a signed-in admin of the platform: `dm_token` in the browser's local storage for the console's address after signing in. A platform API key is refused by the console's management calls; it works only for agents calling a server. The session token expires, so this way suits a run by hand.

**3. At install, with no token.** Name the sector in the install's settings and the console seeds it in its own process each time it starts, for the platform it serves. See [seeding at install](/developer/guides/ontology-sectors#seeding-at-install).

```bash
ONTOLOGY_SEED_SECTORS=k-12
```

## Attach it to an agent

Once deployed, the server answers at `https://<host>/<platform>/k-12/mcp`. On os.ibl.ai, open the server in the console, press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent something only one of these systems can answer; the call shows under the server's **Activity** tab. Claude, Codex, Cursor and your own code connect to the same address: [connecting agents and clients](/developer/guides/ontology-connect-agents).
