# Sectors: ready-made MCP servers

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/README.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/README.md). This page is generated — edit it in the repository, not here.

A sector is a set of ready-made systems for one kind of organisation and one MCP server, named after the sector, that holds their toolsets. Each is defined in `seeds/<sector>.json`: a list of seed items, one per system, in which every value a customer has of their own is written `${NAME}` and read from the environment. The pages below are written by `node scripts/sector-docs.mjs` from those files and `lib/library/`.

| Sector | Server | Systems | Tools | Systems that need no key |
| --- | --- | ---: | ---: | --- |
| [Cybersecurity](/developer/guides/ontology-sector-cybersecurity) | `cybersecurity` | 10 | 127 | none |
| [Enterprise](/developer/guides/ontology-sector-enterprise) | `enterprise` | 29 | 388 | none |
| [Financial services](/developer/guides/ontology-sector-financial-services) | `financial-services` | 4 | 48 | none |
| [Government](/developer/guides/ontology-sector-government) | `government` | 5 | 38 | `usaspending` |
| [Healthcare and life sciences](/developer/guides/ontology-sector-healthcare-life-sciences) | `healthcare-life-sciences` | 10 | 135 | `clinicaltrials-gov`, `pubmed` |
| [Higher education](/developer/guides/ontology-sector-higher-education) | `higher-education` | 12 | 177 | none |
| [K-12](/developer/guides/ontology-sector-k-12) | `k-12` | 11 | 168 | none |
| [Legal](/developer/guides/ontology-sector-legal) | `legal` | 5 | 66 | none |
| [Manufacturing](/developer/guides/ontology-sector-manufacturing) | `manufacturing` | 8 | 103 | none |
| [Nonprofit](/developer/guides/ontology-sector-nonprofit) | `nonprofit` | 8 | 113 | none |
| [Small business](/developer/guides/ontology-sector-small-business) | `small-business` | 8 | 117 | none |

`node scripts/seed.mjs --list` prints each sector's systems and the names each needs.

## What seeding does

For each system of the sector whose names are all set, it makes the same save the console's form makes: the address is checked, an OAuth system signs in once, the secrets go to the platform's env file (mode 0600) and the system to `apis.yaml`. A system whose names are not all set is skipped with a line naming them; one whose vendor refuses or does not answer is skipped with the vendor's reason. Then the sector's server is saved and deployed with the toolsets of the systems that are saved, reads by default. No line printed holds a secret.

## Seeding with the script

`node scripts/seed.mjs --sector <sector>` does this against a running deployment, through the console's own calls (`POST /api/host/apis`, then `PUT /api/host/servers/<sector>` with `start: true`). `--dry` prints what would be sent with secrets hidden; `--writes` gives the server each system's writes too.

Which token it needs: `ONTOLOGY_TOKEN` is the session token of a signed-in admin of the platform, `dm_token` in the browser's local storage for the console's address. The console's management calls take `Authorization: Token <session token>` only; a platform API key is refused there (401), whatever the scheme, though agents use one to call a server's `/mcp`. A session token expires, so the script suits a run by hand, not an unattended install.

## Seeding at install

An install needs no token: the console seeds when it starts, in its own process, for the one platform it serves (`ONTOLOGY_PLATFORM`). It runs as the server itself, the way a console call runs once ibl.ai has confirmed its caller, on the authority of whoever set the install's settings; no ibl.ai user is involved and nothing is asked of ibl.ai. It goes through the same checks as a save from the form. The start never waits for it and never fails because of it: a missing credential or an unreachable vendor is a line in the log, and an engine still coming up is waited for, up to ten minutes.

It reads three settings:

- `ONTOLOGY_SEED_SECTORS`: the sectors, separated by commas or spaces, such as `higher-education` or `k-12,enterprise`.
- `ONTOLOGY_SEED_WRITES=1`: each server gets its systems' writes too.
- Each system's credentials, by the names on the sector's page.

It runs at every start and is safe to: a system already saved is kept as it is (an admin may have changed it in the console), a server keeps what it has and only gains toolsets it lacks, and nothing is redeployed when nothing changed. To add a system later, set its names and restart the console.

**Built from source and run by systemd** ([install.md](/developer/guides/ontology-install)): add the lines to `/opt/iblai-ontology/.env`, which the service reads, then `sudo systemctl restart iblai-ontology`.

```bash
sudo tee -a /opt/iblai-ontology/.env <<'EOF'
ONTOLOGY_SEED_SECTORS=higher-education
MOODLE_BASE_URL=https://moodle.example.edu
MOODLE_KEY=<web service token>
EOF
sudo systemctl restart iblai-ontology
sudo journalctl -u iblai-ontology | grep '\[seed\]'
```

**In Docker** ([install_docker_local.md](/developer/guides/ontology-install-docker-local), or `install.sh`): `compose.yaml` passes no env file to the console, so these lines go in `/opt/iblai-ontology/seed/env`, which is mounted read-only at `/seed/env`. The image runs as uid 1000, which must be able to read it.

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

The values are kept in that file and, once saved, in the platform's env file under the console's data; in no other file. Each start prints one line per system and per server, beginning `[seed]`.
