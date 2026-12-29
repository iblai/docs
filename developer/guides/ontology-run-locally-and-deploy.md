# Guide: run the app and the connectors locally, then deploy them live

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/run-locally-and-deploy.md`](https://github.com/iblai/ontology/blob/main/docs/guides/run-locally-and-deploy.md). This page is generated — edit it in the repository, not here.

One path from an empty machine to a live MCP server that Claude, ChatGPT, Gemini, Copilot or Grok
can call. Each step links the page that holds its full detail; this guide is the order to do them
in, the commands, and what to check before moving on.

| Stage                                                                                | Where                     | What you have at the end                                   |
| ------------------------------------------------------------------------------------ | ------------------------- | ---------------------------------------------------------- |
| [1. Look at it](#1-look-at-it-with-no-account-demo-mode)                             | your machine, demo mode   | the console with sample data, no account, no engine        |
| [2. Run it for real, locally](#2-run-the-real-app-on-your-machine)                   | your machine              | the console and NVIDIA's engine at `http://localhost:3000` |
| [3. Add connectors](#3-add-connectors-ready-made-systems)                            | your machine              | ready-made systems saved, by the form or seeded at start   |
| [4. Deploy an MCP server and call it](#4-deploy-an-mcp-server-and-call-it)           | your machine              | a server answering `tools/list` and `tools/call`           |
| [5. Connect a local client](#5-connect-a-client-on-the-same-machine)                 | your machine              | a real assistant calling the tools                         |
| [6. Deploy to a live system](#6-deploy-to-a-live-system)                             | a server with a host name | the same thing on `https://<host>`                         |
| [7. Seed the connectors there](#7-seed-the-connectors-on-the-live-system)            | the server                | a sector's systems and server in place at start            |
| [8. Connect assistants to the live server](#8-connect-assistants-to-the-live-server) | anywhere                  | Claude, ChatGPT, Gemini, Copilot, Grok, ibl.ai agents      |
| [9. Look after it](#9-look-after-it)                                                 | the server                | upgrades, backups, taking access away                      |

The words used here: a **system** (a connector) is one outside service the console can call, such
as Salesforce or Moodle; a **ready-made system** is one whose form is already filled in from
`lib/library/` ([the list](/developer/guides/ontology-systems)); an **MCP server** is a set of toolsets from
saved systems, deployed under a name, that agents call at `/<platform>/<server>/mcp`; a **sector**
is a ready-made list of systems and one server for them ([the list](/developer/guides/ontology-sectors)).

## 1. Look at it with no account (demo mode)

Demo mode needs Node.js and pnpm only (the versions in [`.tool-versions`](https://github.com/iblai/ontology/blob/main/.tool-versions);
`mise install` brings both). It shows every page with sample data and calls nothing outside.

```bash
git clone https://github.com/iblai/ontology.git
cd ontology
pnpm install
NEXT_PUBLIC_DEMO=1 pnpm dev
```

Open `http://localhost:3000`. **Systems** shows every ready-made tile; opening one shows the form
a real install would fill in. Nothing can be deployed or called in demo mode: it is for looking.

## 2. Run the real app on your machine

The real app needs NVIDIA's auto-ontology engine beside it, an ibl.ai platform key, and an
administrator of that platform to sign in. [dev_local.md](/developer/guides/ontology-dev-local) is the whole procedure,
with Docker (four blocks) or without it (five). With Docker, from the checkout:

```bash
tee deploy/.env <<EOF
ONTOLOGY_PLATFORM=example-company
COMPOSE_PROFILES=all-in-one
ONTOLOGY_LOCAL_ROOT=$HOME
EOF
chmod 600 deploy/.env

sudo docker build -t public.ecr.aws/ibleducation/iblai-ontology:local .
(cd deploy && sudo docker compose up -d --scale proxy=0)
curl -fsS --retry 30 --retry-delay 1 --retry-connrefused http://127.0.0.1:3000/api/host/health; echo
```

The last line prints `{"ok":true}`. Open `http://localhost:3000` and sign in with an ibl.ai
account that administers the platform.

What a local run is and is not ([more](/developer/guides/ontology-dev-local#what-is-different-from-a-server)):

- It answers on this machine only. Plain `http` from another machine is refused.
- It still needs the internet: sign-in and every MCP call are checked with ibl.ai.
- Assistants that connect from their vendor's cloud (claude.ai connectors, the OpenAI and xAI
  APIs, Copilot Studio) cannot reach it. Clients that run on this machine can: Claude Code, Gemini
  CLI, VS Code with Copilot, opencode, Cursor.
- After a change to the source, build the image and start Compose again (the last three lines).

The blocks are written for Linux on x86-64. NVIDIA's engine images are x86-64, so a Mac with Apple
silicon needs a Docker engine that runs x86-64 containers; this repository's own local test ran
that way and is not a supported install.

## 3. Add connectors (ready-made systems)

Two ways, and they can be mixed.

**By the form.** **Systems**, choose a tile, fill in what its vendor issued (the address, and a
key or an OAuth client), **Save**. The save checks the address and signs in once, so a wrong
credential is refused there and then. Each system's page says where its credentials come from and
which permissions to grant: [docs/systems](/developer/guides/ontology-systems).

**Seeded at start.** Name one or more sectors and give the credentials you have; the console adds
those systems and deploys the sector's server as it starts. Systems with no credential are skipped
and named in the log. With the local Docker run, the file is `deploy/seed/env` in the checkout
(git ignores it):

```bash
mkdir -p deploy/seed
tee deploy/seed/env <<'EOF'
ONTOLOGY_SEED_SECTORS=government,healthcare-life-sciences
EOF
chmod 600 deploy/seed/env
(cd deploy && sudo docker compose up -d --scale proxy=0 --force-recreate --no-deps ontology)
(cd deploy && sudo docker compose logs ontology | grep '\[seed\]')
```

Those two sectors hold three systems that need no key (USAspending.gov, ClinicalTrials.gov,
PubMed), so this works on a fresh machine with nothing to sign up for. The log then holds one
`[seed]` line per system and one per server, such as `server government deployed, revision 1, 13
tools in 2 toolsets`. Add a system later by adding its names to the file and recreating the
container again. Each sector's page lists its systems and the exact names each one reads:
[docs/sectors](/developer/guides/ontology-sectors).

Without Docker, put the same lines in `.dev/console.env` and start the dev server again.

`node scripts/seed.mjs --list` prints every sector with its systems and names;
`node scripts/seed.mjs --sector <id> --dry` prints what would be saved, secrets hidden.

## 4. Deploy an MCP server and call it

A seeded sector is already deployed. To build one by hand: **MCP Servers**, **New**, name it, tick
the toolsets of the saved systems (reads only, or reads and writes), **Deploy**. Then, on the
server, **Tokens & Origins**, **Issue Token**: that makes a platform API key, shown once. Issue it
for **Only the ticked toolsets** when it is for someone else.

Keep the key out of the shell history and out of any file in the checkout:

```bash
read -rs ONTOLOGY_TOKEN && export ONTOLOGY_TOKEN     # paste the key, press Enter
```

List the tools, then call one (here on the seeded `government` server):

```bash
URL=http://localhost:3000/example-company/government/mcp

curl -sS -X POST "$URL" \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

curl -sS -X POST "$URL" \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"usaspending_get_agency","arguments":{"toptier_code":"091"}}}'
```

What to check before going on:

- Without the header the answer is `401 {"error":"Authentication required."}`. That is correct.
- `tools/list` names the tools of the ticked toolsets, each prefixed with its system.
- The call shows on the server's **Activity** tab with its caller, tool and status.
- A tool the key does not reach is not listed and is refused if called.

Each system's page gives one example call with real arguments, under **Example**.

## 5. Connect a client on the same machine

Any client that can send the header reaches the local server. The shortest is Claude Code:

```bash
claude mcp add --transport http government \
  http://localhost:3000/example-company/government/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN"
```

The others, each with its own config file and its limits:
[Claude](/developer/guides/ontology-connect-claude), [ChatGPT and the OpenAI API](/developer/guides/ontology-connect-chatgpt),
[Gemini](/developer/guides/ontology-connect-gemini), [Microsoft and GitHub Copilot](/developer/guides/ontology-connect-copilot),
[Grok](/developer/guides/ontology-connect-grok), and [opencode, with screenshots of a real run](/developer/guides/ontology-connect-opencode).

## 6. Deploy to a live system

A live system is an Ubuntu server (22.04, 24.04 or 26.04, x86-64, 4 GB of memory, 15 GB free)
with a host name that points to it and ports 80 and 443 open. It serves one ibl.ai platform. Pick
one of three installs; never two on one server.

| Install                           | The console runs as                           | Follow                                                    |
| --------------------------------- | --------------------------------------------- | --------------------------------------------------------- |
| Built from source                 | a systemd service, engine and Caddy in Docker | [install.md](/developer/guides/ontology-install)                               |
| Docker, image built on the server | a container beside the engine and Caddy       | [install_docker_local.md](/developer/guides/ontology-install-docker-local)     |
| Docker, ibl.ai's prebuilt image   | the same, pulled instead of built             | [operations.md](/developer/guides/ontology-operations#the-console-as-an-image) |

Each begins the same way, with the platform and the host name:

```bash
sudo mkdir -p /opt/iblai-ontology
sudo tee /opt/iblai-ontology/.env <<'EOF'
ONTOLOGY_PLATFORM=example-company
ONTOLOGY_HOST=ontology.example.com
EOF
sudo chmod 600 /opt/iblai-ontology/.env
```

and ends with the same check, then the sign-in at `https://ontology.example.com/`:

```bash
curl -fsS --retry 30 --retry-delay 1 --retry-connrefused http://127.0.0.1:3000/api/host/health; echo
```

Caddy gets the HTTPS certificate by itself once the DNS record resolves to the server. What is
open to the internet, what the server calls out to, and a hardening checklist are in
[network.md](/developer/guides/ontology-network).

## 7. Seed the connectors on the live system

The same seeding as step 3, with the customer's real credentials. It needs no token, runs at
every start, keeps a system an admin has changed, and never stops the console from starting.

Built from source (the service reads `/opt/iblai-ontology/.env`):

```bash
sudo tee -a /opt/iblai-ontology/.env <<'EOF'
ONTOLOGY_SEED_SECTORS=higher-education
MOODLE_BASE_URL=https://moodle.example.edu
MOODLE_KEY=<web service token>
EOF
sudo systemctl restart iblai-ontology
sudo journalctl -u iblai-ontology | grep '\[seed\]'
```

In Docker (the file is mounted read-only at `/seed/env`; uid 1000 must be able to read it):

```bash
sudo mkdir -p /opt/iblai-ontology/seed
sudo tee /opt/iblai-ontology/seed/env <<'EOF'
ONTOLOGY_SEED_SECTORS=higher-education
MOODLE_BASE_URL=https://moodle.example.edu
MOODLE_KEY=<web service token>
EOF
sudo chown 1000 /opt/iblai-ontology/seed/env && sudo chmod 600 /opt/iblai-ontology/seed/env
cd /opt/iblai-ontology && sudo docker compose up -d --force-recreate ontology
sudo docker compose logs ontology | grep '\[seed\]'
```

Add `ONTOLOGY_SEED_WRITES=1` for the server to carry each system's writes as well as its reads.
The detail, and what each line of the log means: [docs/sectors](/developer/guides/ontology-sectors#seeding-at-install).

Then repeat the checks of step 4 against `https://ontology.example.com/<platform>/<server>/mcp`,
from another machine, with a key issued on that server.

`scripts/seed.mjs` can seed a running deployment from outside instead. It needs the session token
of a signed-in admin, which expires; a platform API key is refused by the console's management
calls. It suits a run by hand, not an unattended install.

## 8. Connect assistants to the live server

On a public HTTPS address, every assistant that can send a header can connect, including the ones
that call from their vendor's cloud. One guide per assistant, each with the exact steps, the
limits and the vendor's own documentation:

| Assistant                                                                   | Guide                                                  |
| --------------------------------------------------------------------------- | ------------------------------------------------------ |
| ibl.ai agents on os.ibl.ai, on any model                                    | [connect-agents.md](/developer/guides/ontology-connect-agents#iblai-os-agents) |
| Claude: Claude Code, Claude Desktop, claude.ai, the Claude API              | [connect-claude.md](/developer/guides/ontology-connect-claude)                 |
| ChatGPT and the OpenAI API, Codex                                           | [connect-chatgpt.md](/developer/guides/ontology-connect-chatgpt)               |
| Gemini: Gemini CLI, the Gemini API                                          | [connect-gemini.md](/developer/guides/ontology-connect-gemini)                 |
| Copilot: GitHub Copilot, Microsoft Copilot Studio and Microsoft 365 Copilot | [connect-copilot.md](/developer/guides/ontology-connect-copilot)               |
| Grok: the xAI API                                                           | [connect-grok.md](/developer/guides/ontology-connect-grok)                     |

Every system's own page repeats these with that system's server name and tools filled in, so
"connect Salesforce to ChatGPT" is one section of [salesforce.md](/developer/guides/connect-salesforce).

Issue one key per assistant, each for only the toolsets it needs, so that one can be taken away
without touching the others. A browser-based client's origin must be on the server's **Allowed
Origins**.

## 9. Look after it

All in [operations.md](/developer/guides/ontology-operations):

- **Upgrade**: take the newest source and build again; a new release's ready-made systems arrive
  with it, and seeding adds the ones a sector gained at the next start.
- **Back up**: `/opt/iblai-ontology/.env` (and `seed/env`), `/var/lib/ontology` and the Docker
  volumes, stopped first.
- **Take access away**: delete the key on the server's **Tokens & Origins** tab, or in the
  platform; the next call with it is refused.
- **When something stops**: `sudo journalctl -u iblai-ontology -n 30`, or
  `sudo docker compose logs --tail 30 ontology`.

## If something does not work

| What you see                                          | Why                                                                   | What to do                                                                              |
| ----------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `401 Authentication required.`                        | no header reached the server                                          | send `Authorization: Api-Token <key>`; check the variable is set in this shell          |
| `401`, the platform refused the token                 | the key is of another platform, expired or deleted                    | issue a new one on this server                                                          |
| A cloud assistant cannot connect to a local run       | it calls from its vendor's cloud and cannot reach `localhost`         | use a client on the same machine, or the live system                                    |
| A credential refused over `http` from another machine | the gateway takes one only over HTTPS or from the machine itself      | call it through the host name, over HTTPS                                               |
| A seeded system is missing                            | one of its names is not set, or its vendor refused the sign-in        | read the `[seed]` line that names it                                                    |
| A tool is missing from `tools/list`                   | its toolset is not ticked on the server, or the key does not reach it | tick it and deploy; issue the key for it                                                |
| The health check never prints `{"ok":true}`           | the console did not start                                             | the log line above says why; see [operations.md](/developer/guides/ontology-operations#when-something-stops) |
