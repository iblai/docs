# How to connect Benchling to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/benchling.md`](https://github.com/iblai/ontology/blob/main/docs/systems/benchling.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/benchling.png" alt="Benchling logo" width="56" height="56">

ibl.ai/ontology serves Benchling as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Benchling with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Benchling tile picked under Systems, beside the HTTP API form it fills: name `benchling`, a base URL of the shape `https://acme.benchling.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/benchling.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_entries` | `GET /api/v3/entry/items` | Lists notebook entries, newest changes first by default; filter by project, name, display ID (e.g. EXP24001234), author, schema or modified date, and page with nextToken. |
| `get_entry` | `GET /api/v3/entry/{entry_id}` | Returns one notebook entry: name, display ID, project, folder, authors, review status, schema fields and dates. |
| `list_entry_parts` | `GET /api/v3/entry/{entry_id}/parts/items` | Lists the parts of a notebook entry (text, tables, results tables, registration tables and attachments), in the entry's order. |
| `list_projects` | `GET /api/v3/project/items` | Lists the projects the app can see; name.anyOf finds one by name. |
| `list_folders` | `GET /api/v3/folder/items` | Lists folders, with their project and parent folder. |
| `list_dna_sequences` | `GET /api/v3/dna-sequence/items` | Lists DNA sequences in the registry or in projects; filter by name, project, folder, registry, schema, registry ID or modified date. |
| `get_dna_sequence` | `GET /api/v3/dna-sequence/{dna_sequence_id}` | Returns one DNA sequence: bases, length, topology, registry ID, schema fields, folder and dates. |
| `list_aa_sequences` | `GET /api/v3/aa-sequence/items` | Lists amino-acid (protein) sequences; filter by name, project, folder, registry, schema, registry ID or modified date. |
| `list_custom_entities` | `GET /api/v3/custom-entity/items` | Lists custom entities (cell lines, strains, reagents and other tenant-defined types); filter by name, schema, project, registry or registry ID. |
| `get_custom_entity` | `GET /api/v3/custom-entity/{custom_entity_id}` | Returns one custom entity with its schema fields, registry ID, folder and dates. |
| `list_containers` | `GET /api/v3/container/items` | Lists inventory containers (tubes, vials and wells); filter by barcode, name, schema or the storage they sit in. |
| `get_container` | `GET /api/v3/container/{container_id}` | Returns one container: barcode, contents, quantity, volume, location and schema fields. |
| `list_results` | `GET /api/v3/result/items` | Lists assay results; filter by result schema, the entry or project they belong to, or created and modified date. |
| `list_workflow_tasks` | `GET /api/v3/workflow-task/items` | Lists workflow tasks; filter by workflow task schema or created and modified date. |
| `list_users` | `GET /api/v3/user/items` | Lists the tenant's users; find one by name, username or email. |
| `search` | `POST /api/v3/search` | Free-text search across the objects the app may view (entries, entities, inventory and more); body e.g. {"query": "GFP plasmid", "objectTypes": ["DnaSequence"], "pageSize": 20}, each hit carrying the object's v3 record in source. |

In a deployment each tool's name starts with the system's, e.g. `benchling_list_entries`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `benchling_list_entries`

`GET /api/v3/entry/items` · reads

Lists notebook entries, newest changes first by default; filter by project, name, display ID (e.g. EXP24001234), author, schema or modified date, and page with nextToken.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `project.eq` | query | no | ID of a project. Restricts results to those in the project. |
| `name.anyOf` | query | no | Restricts results to those that match any of the specified names. Case insensitive. Warning - this filter can be non-performant due to case insensitivity. Ensure only one name filter is used at a time. Comma-separated list. |
| `displayId.anyOf` | query | no | Restricts results to those matching any of the specified display IDs. Comma-separated list. |
| `authors.anyOf` | query | no | Restricts results to those whose author matches any of the specified user or author IDs. Comma-separated list. |
| `schema.eq` | query | no | Single schema ID. Restricts results to those that match the specified schema exactly. Use only one `schema` filter arg at a time. |
| `mentions.anyOf` | query | no | Restricts results to items that mention any of the specified IDs. Comma-separated list. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `modifiedAt.lte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or before the specified time. e.g. <= 2017-04-30. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `sort` | query | no | Method by which to order results. Valid sorts are: createdAt (created time, oldest first) and modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_get_entry`

`GET /api/v3/entry/{entry_id}` · reads

Returns one notebook entry: name, display ID, project, folder, authors, review status, schema fields and dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `entry_id` | path | yes | ID of the Entry. |
| `returning` | query | no | Comma-separated list of top-level fields to include in each returned item. Cannot overlap with omit. |

### `benchling_list_entry_parts`

`GET /api/v3/entry/{entry_id}/parts/items` · reads

Lists the parts of a notebook entry (text, tables, results tables, registration tables and attachments), in the entry's order.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `entry_id` | path | yes | ID of the Entry. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_list_projects`

`GET /api/v3/project/items` · reads

Lists the projects the app can see; name.anyOf finds one by name.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name.anyOf` | query | no | Restricts results to those that match any of the specified names. Case insensitive. Warning - this filter can be non-performant due to case insensitivity. Ensure only one name filter is used at a time. Comma-separated list. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `sort` | query | no | Method by which to order results. Valid sorts are: modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_list_folders`

`GET /api/v3/folder/items` · reads

Lists folders, with their project and parent folder.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_list_dna_sequences`

`GET /api/v3/dna-sequence/items` · reads

Lists DNA sequences in the registry or in projects; filter by name, project, folder, registry, schema, registry ID or modified date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name.anyOf` | query | no | Restricts results to those that match any of the specified names. Case insensitive. Warning - this filter can be non-performant due to case insensitivity. Ensure only one name filter is used at a time. Comma-separated list. |
| `project.eq` | query | no | ID of a project. Restricts results to those in the project. |
| `folder.eq` | query | no | ID of a folder. Restricts results to its direct children. |
| `registry.eq` | query | no | ID of a registry. Restricts results to those registered in this registry. Specifying "null" returns unregistered items. |
| `schema.eq` | query | no | Single schema ID. Restricts results to those that match the specified schema exactly. Use only one `schema` filter arg at a time. |
| `entityRegistryIds.anyOf` | query | no | Restricts results to those that match any of the specified entity registry IDs. Comma-separated list. |
| `bases.anyOf` | query | no | Restricts results to those whose sequence exactly matches any of the specified DNA base sequences (case-insensitive, accounting for circular and reverse complement). Comma-separated list. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `sort` | query | no | Method by which to order results. Valid sorts are: createdAt (created time, oldest first) and modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_get_dna_sequence`

`GET /api/v3/dna-sequence/{dna_sequence_id}` · reads

Returns one DNA sequence: bases, length, topology, registry ID, schema fields, folder and dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `dna_sequence_id` | path | yes | ID of the DnaSequence. |
| `returning` | query | no | Comma-separated list of top-level fields to include in each returned item. Cannot overlap with omit. |

### `benchling_list_aa_sequences`

`GET /api/v3/aa-sequence/items` · reads

Lists amino-acid (protein) sequences; filter by name, project, folder, registry, schema, registry ID or modified date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name.anyOf` | query | no | Restricts results to those that match any of the specified names. Case insensitive. Warning - this filter can be non-performant due to case insensitivity. Ensure only one name filter is used at a time. Comma-separated list. |
| `project.eq` | query | no | ID of a project. Restricts results to those in the project. |
| `folder.eq` | query | no | ID of a folder. Restricts results to its direct children. |
| `registry.eq` | query | no | ID of a registry. Restricts results to those registered in this registry. Specifying "null" returns unregistered items. |
| `schema.eq` | query | no | Single schema ID. Restricts results to those that match the specified schema exactly. Use only one `schema` filter arg at a time. |
| `entityRegistryIds.anyOf` | query | no | Restricts results to those that match any of the specified entity registry IDs. Comma-separated list. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `sort` | query | no | Method by which to order results. Valid sorts are: createdAt (created time, oldest first) and modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_list_custom_entities`

`GET /api/v3/custom-entity/items` · reads

Lists custom entities (cell lines, strains, reagents and other tenant-defined types); filter by name, schema, project, registry or registry ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name.anyOf` | query | no | Restricts results to those that match any of the specified names. Case insensitive. Warning - this filter can be non-performant due to case insensitivity. Ensure only one name filter is used at a time. Comma-separated list. |
| `schema.eq` | query | no | Single schema ID. Restricts results to those that match the specified schema exactly. Use only one `schema` filter arg at a time. |
| `project.eq` | query | no | ID of a project. Restricts results to those in the project. |
| `folder.eq` | query | no | ID of a folder. Restricts results to its direct children. |
| `registry.eq` | query | no | ID of a registry. Restricts results to those registered in this registry. Specifying "null" returns unregistered items. |
| `entityRegistryIds.anyOf` | query | no | Restricts results to those that match any of the specified entity registry IDs. Comma-separated list. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `sort` | query | no | Method by which to order results. Valid sorts are: createdAt (created time, oldest first) and modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_get_custom_entity`

`GET /api/v3/custom-entity/{custom_entity_id}` · reads

Returns one custom entity with its schema fields, registry ID, folder and dates.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `custom_entity_id` | path | yes | ID of the CustomEntity. |
| `returning` | query | no | Comma-separated list of top-level fields to include in each returned item. Cannot overlap with omit. |

### `benchling_list_containers`

`GET /api/v3/container/items` · reads

Lists inventory containers (tubes, vials and wells); filter by barcode, name, schema or the storage they sit in.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `barcode.anyOf` | query | no | Restricts results to those matching any of the specified barcodes. Fails and reports any invalid barcodes. Comma-separated list. |
| `name.anyOf` | query | no | Restricts results to those that match any of the specified names. Case insensitive. Warning - this filter can be non-performant due to case insensitivity. Ensure only one name filter is used at a time. Comma-separated list. |
| `schema.eq` | query | no | Single schema ID. Restricts results to those that match the specified schema exactly. Use only one `schema` filter arg at a time. |
| `parentStorage.eq` | query | no | ID of a location. Restricts results to those located in the specified inventory. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `sort` | query | no | Method by which to order results. Valid sorts are: createdAt (created time, oldest first) and modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_get_container`

`GET /api/v3/container/{container_id}` · reads

Returns one container: barcode, contents, quantity, volume, location and schema fields.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `container_id` | path | yes | ID of the Container. |
| `returning` | query | no | Comma-separated list of top-level fields to include in each returned item. Cannot overlap with omit. |

### `benchling_list_results`

`GET /api/v3/result/items` · reads

Lists assay results; filter by result schema, the entry or project they belong to, or created and modified date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schema.eq` | query | no | Single schema ID. Restricts results to those that match the specified schema exactly. Use only one `schema` filter arg at a time. |
| `entry.eq` | query | no | Single entry ID. Restricts results to those in the specified entry. |
| `project.eq` | query | no | ID of a project. Restricts results to those in the project. |
| `createdAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those created at or after the specified time. e.g. >= 2017-04-30. |
| `createdAt.lte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those created at or before the specified time. e.g. <= 2017-04-30. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `sort` | query | no | Method by which to order results. Valid sorts are: createdAt (created time, oldest first) and modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_list_workflow_tasks`

`GET /api/v3/workflow-task/items` · reads

Lists workflow tasks; filter by workflow task schema or created and modified date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `schema.eq` | query | no | Single schema ID. Restricts results to those that match the specified schema exactly. Use only one `schema` filter arg at a time. |
| `createdAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those created at or after the specified time. e.g. >= 2017-04-30. |
| `modifiedAt.gte` | query | no | Datetime, in RFC 3339 format. Time zone defaults to UTC. Restricts results to those modified at or after the specified time. e.g. >= 2017-04-30. |
| `archived.anyOf` | query | no | If true, returns archived items. If false, returns unarchived items. If both true and false, returns archived and unarchived items. Comma-separated list. |
| `sort` | query | no | Method by which to order results. Valid sorts are: createdAt (created time, oldest first) and modifiedAt (modified time, oldest first). Use :asc or :desc to specify ascending or descending order. Default is modifiedAt:desc. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_list_users`

`GET /api/v3/user/items` · reads

Lists the tenant's users; find one by name, username or email.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `name.anyOf` | query | no | Restricts results to those that match any of the specified names. Case insensitive. Warning - this filter can be non-performant due to case insensitivity. Ensure only one name filter is used at a time. Comma-separated list. |
| `username.anyOf` | query | no | Restricts results to those matching any of the specified usernames (handles) exactly. Case insensitive. Comma-separated list. |
| `email.anyOf` | query | no | Restricts results to those matching any of the specified email addresses exactly. Case insensitive. Comma-separated list. |
| `pageSize` | query | no | Number of results to return. Defaults to 50, maximum of 100. |
| `nextToken` | query | no | Token for pagination |

### `benchling_search`

`POST /api/v3/search` · reads (a question sent as a POST, ticked as a read)

Free-text search across the objects the app may view (entries, entities, inventory and more); body e.g. {"query": "GFP plasmid", "objectTypes": ["DnaSequence"], "pageSize": 20}, each hit carrying the object's v3 record in source.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `/oauth/token`; client details in the form body. The server signs in itself and renews the token; an agent never sees it.

What to have ready: Your tenant's address and the client ID and secret of a Benchling App made in the Developer Console, installed on the tenant and given read access to the projects the agent needs.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `/oauth/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `BENCHLING_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** ticked: the client ID and secret go in the form body.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `benchling_list_entries` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/benchling/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"benchling_list_entries","arguments":{}}}'
```

The server makes `GET /api/v3/entry/items` on Benchling with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Benchling's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Benchling's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The tenant's address**, e.g. `https://acme.benchling.com`. The tools' paths start with `/api/v3/...`, so the base URL is the bare tenant origin, with no `/api/v2` or `/api/v3` after it.
- **The client ID and client secret of a Benchling App**, made like this (source: https://docs.benchling.com/docs/getting-started-benchling-apps):
  1. A user with the "Developer Platform" capability (a tenant admin grants it in Capability Management) opens user menu > Feature Settings > Developer Console > Apps and clicks Create, "From scratch", Private.
  2. On the app's settings page, copy the client ID and generate the client secret. Benchling shows the secret once; generating a new one deletes the old one.
  3. Install the app: click "Install" on a version in the Version History tab. An app that is not installed cannot call the API.
  4. Give it data: a new app can see nothing. Add it as a collaborator on the projects it needs (project > Manage collaborators), or to an organization or team through its APPS tab. Read access is enough for every tool except `search`, which also only reads.

## How sign-in works

- **OAuth 2.0 client credentials, client ID and secret in the form body.** The host POSTs `grant_type=client_credentials&client_id=…&client_secret=…` to `https://{tenant}.benchling.com/oauth/token` and sends the answer as `Authorization: Bearer …`. Tokens last 15 minutes (`expires_in: 900`) and no refresh token is issued, so the host asks again. Source: https://docs.benchling.com/docs/authentication and the `/oauth/token` operation in Benchling's OpenAPI document ("available at the absolute URL `/oauth/token` (not relative to the versioned API base path)"). The definition's `tokenUrl` is `/oauth/token`, which the host resolves on the base URL's origin.
- **Why not the personal API key.** Benchling also accepts a user's API key as HTTP Basic user name with an empty password (`curl -u sk_KEY: …`). That fits the host's fixed header only if the customer enters the Base64 of `sk_KEY:` (key, then a colon) after `Authorization: Basic `, as the Jira definition does. It was not chosen because the same page says "API keys created after August 7, 2026 expire 30 days after they are created", so the integration would stop every month, and because a key acts as the person who made it. A customer who still prefers it can switch the form's sign-in to the header `Authorization: Basic ` and enter `printf 'sk_KEY:' | base64`.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Benchling** tile.
2. Enter the address, of the shape `https://acme.benchling.com` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "benchling",
    "baseUrl": "https://acme.benchling.com",
    "clientId": "…",
    "clientSecret": "${BENCHLING_SECRET}"
  }
]
```

```bash
ONTOLOGY_URL=https://ontology.school.edu ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<admin token> \
  node scripts/seed.mjs systems.json
```

It then shows under **Systems** beside every other system. More in [seeding systems](/developer/guides/ontology-systems#seeding-systems-into-a-deployment).

## Connect an agent on os.ibl.ai

Open the deployed server in the console and press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent a question only this system can answer. The call shows under the server's **Activity** tab. Steps, and the same from the agent's own settings: [connecting agents](/developer/guides/ontology-connect-agents).

![A deployed server's page, the demo's `institution` server: its endpoint, its tool count and the Connect tab's snippets](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/_deployed-server.png)

![A tool run in the demo server's Playground, with the same sign-in a client would use](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/_playground.png)

## Connect Benchling to Claude, ChatGPT, Gemini, Copilot and Grok

Once Benchling's tools are in a deployed server (here named `benchling`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/benchling/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `benchling_list_entries` and so on, only those in the toolsets the key reaches.

The examples use the host `ontology.school.edu`; put your own host, platform and key in their place, and keep the key in an environment variable where the client allows it. Each statement about an assistant is from its vendor's public documentation, linked beside it; the local run of this repository was proven with a real client in [connecting opencode](/developer/guides/ontology-connect-opencode).

| Assistant | Product | Sends the key | Reaches a localhost server | Fits |
| --- | --- | --- | --- | --- |
| Claude | Claude Code | yes, any header | yes | yes |
| Claude | claude.ai, Claude Desktop and mobile (custom connector) | yes, as an API key | no: Anthropic's cloud connects | yes, on a public HTTPS address on port 443 |
| Claude | Claude Desktop (local config, through `mcp-remote`) | yes | yes | yes |
| Claude | Claude API (MCP connector) | a token only, no custom header | no | yes, with the key as the token |
| ChatGPT | ChatGPT (custom MCP server) | no: OAuth or no sign-in only | no | no |
| ChatGPT | OpenAI Responses API (`mcp` tool) | yes, in `headers` | no: OpenAI connects | yes, on a public HTTPS address |
| ChatGPT | Codex CLI | yes, in `http_headers` | yes | yes |
| Gemini | Gemini CLI | yes, in `headers` | yes | yes |
| Gemini | Gemini API (`mcp_server` tool) | yes, in `headers` | no: Google connects | yes, on a public HTTPS address |
| Gemini | Gemini app (custom app) | not documented: dynamic registration or credentials | no | not confirmed |
| Gemini | Gemini Enterprise (custom MCP data store) | no: OAuth 2.0 or no sign-in only | no | no |
| Copilot | GitHub Copilot in VS Code, Copilot CLI | yes, in `headers` | yes | yes |
| Copilot | GitHub Copilot coding agent | yes, from a `COPILOT_MCP_` secret | no: GitHub connects | yes, on a public HTTPS address |
| Copilot | Microsoft Copilot Studio, and Microsoft 365 Copilot through it | yes, as an API key in a header you name | no: Microsoft connects | yes, on a public HTTPS address |
| Copilot | Microsoft 365 Copilot (declarative-agent MCP plugin) | no: OAuth, Entra SSO or none | no | no |
| Grok | xAI API (remote MCP tool) | yes, in `headers` | no: xAI connects | yes, on a public HTTPS address |
| Grok | Grok Build CLI | yes, `--header` | yes | yes |
| Grok | grok.com (custom connector) | not documented | no | not confirmed |

### How to connect Benchling to Claude

#### Claude Code

```bash
claude mcp add --transport http benchling https://ontology.school.edu/<platform>/benchling/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"benchling": {"type": "http", "url": "https://ontology.school.edu/<platform>/benchling/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Benchling` and the URL `https://ontology.school.edu/<platform>/benchling/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "benchling": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/benchling/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Source: https://github.com/geelen/mcp-remote

#### Claude API (the Messages API's MCP connector)

The connector takes one `authorization_token` and no custom headers, and the server must be public. Anthropic documents the token as an OAuth token and does not say how it is put on the wire; this server accepts the key as a bearer token, so pass the key alone. Send one beta header, `anthropic-beta: mcp-client-2026-11-21`:

```json
{
  "model": "<model>",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Which tools do you have from Benchling?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/benchling/mcp",
      "name": "benchling",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "benchling"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Benchling to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Benchling today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Benchling?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "benchling",
      "server_url": "https://ontology.school.edu/<platform>/benchling/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      },
      "require_approval": "always"
    }
  ]
}
```

`require_approval` is `always` by default; `never`, or a list of tool names, relaxes it, and `allowed_tools` keeps the model to some tools. Sources: https://developers.openai.com/api/docs/guides/tools-connectors-mcp and https://developers.openai.com/api/reference/resources/responses/methods/create

#### Codex CLI

`~/.codex/config.toml`, or `.codex/config.toml` in a trusted project. `env_http_headers` names the environment variable that holds a header's whole value, so set `ONTOLOGY_AUTH` to `Api-Token <key>`. It runs on your machine, so a localhost server works:

```toml
[mcp_servers.benchling]
url = "https://ontology.school.edu/<platform>/benchling/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Benchling to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "benchling": {
      "httpUrl": "https://ontology.school.edu/<platform>/benchling/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" benchling https://ontology.school.edu/<platform>/benchling/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Benchling?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "benchling",
      "url": "https://ontology.school.edu/<platform>/benchling/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Benchling that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Benchling to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "benchling": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/benchling/mcp",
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
copilot mcp add --transport http benchling https://ontology.school.edu/<platform>/benchling/mcp \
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
    "benchling": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/benchling/mcp",
      "headers": {
        "Authorization": "Api-Token ${input:ontology-token}"
      }
    }
  }
}
```

Sources: https://code.visualstudio.com/docs/agents/reference/mcp-configuration and https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers

#### GitHub Copilot coding agent

In the repository: **Settings > Copilot > MCP servers**, the **MCP configuration** JSON. Add an Agents secret named `COPILOT_MCP_ONTOLOGY_AUTH` holding `Api-Token <key>`. The coding agent does not support OAuth servers, so a header is the fit; it runs tools without asking, so issue the key for read toolsets only. GitHub makes the call, so the server must be public:

```json
{
  "mcpServers": {
    "benchling": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/benchling/mcp",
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

#### Microsoft Copilot Studio and Microsoft 365 Copilot

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Benchling`, a description and the URL `https://ontology.school.edu/<platform>/benchling/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Benchling to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Benchling?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/benchling/mcp",
      "server_label": "benchling",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

With the `xai-sdk` Python package the same tool is:

```python
import os
from xai_sdk.tools import mcp

tool = mcp(
    server_url="https://ontology.school.edu/<platform>/benchling/mcp",
    server_label="benchling",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http benchling https://ontology.school.edu/<platform>/benchling/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.benchling]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Benchling that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Benchling to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "benchling": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/benchling/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Api-Token {env:ONTOLOGY_TOKEN}"
        }
      }
    }
  }
}
```

Source: https://opencode.ai/docs/mcp-servers/

#### Cursor

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (this project):

```json
{
  "mcpServers": {
    "benchling": {
      "url": "https://ontology.school.edu/<platform>/benchling/mcp",
      "headers": {
        "Authorization": "Api-Token ${env:ONTOLOGY_TOKEN}"
      }
    }
  }
}
```

Source: https://cursor.com/docs/mcp

More, with ibl.ai agents and your own code: [connecting agents and clients](/developer/guides/ontology-connect-agents).
A worked run with a real client, with screenshots: [connecting opencode](/developer/guides/ontology-connect-opencode).

## Quirks

- **API v3, not v2.** The authentication page says to use v3 for new development, and the same token works on both. The tools use Benchling's v3 document, https://docs.benchling.com/openapi/benchling-api.yaml (servers: `https://{tenant_name}.benchling.com`). The older v2 document is at https://benchling.com/api/v2/openapi.yaml.
- **Filters are dotted query names:** `project.eq`, `name.anyOf`, `modifiedAt.gte` and so on, as the v3 document writes them. `anyOf` takes a comma-separated list.
- **Paging** is `pageSize` (at most 100 on search; list defaults per the document) and an opaque `nextToken` from the previous answer.
- **IDs are Benchling's own** (e.g. `etr_…` entries, `seq_…` sequences, `bfi_…` custom entities, `con_…` containers); registry IDs such as `PL001` are matched with `entityRegistryIds.anyOf`, not as path IDs.
- **`search` is a POST that only reads**, so it is listed in `ask`. Its matching runs on an eventually consistent index (the document says recent changes may not show at once). The document's search operation accepts an optional `EARLY-ACCESS` header for beta object types; the host does not send it, so only stable types are searched.
- **No writes** were included. Benchling is often a regulated (GxP) record; creating entries, entities or results from an agent is left out on purpose.
- **Rate limits:** answers 429 with a `TooManyRequestsError` body, per the document; no figure was confirmed.

## What was verified and how

- **Every path and query parameter** comes from Benchling's own v3 OpenAPI document, https://docs.benchling.com/openapi/benchling-api.yaml (read 2026-12-26), and `node scripts/library.mjs benchling --check` passes against it (16 endpoints).
- **The sign-in** (token URL, body client auth, 15-minute token, no refresh token) and the API-key Basic form and 30-day expiry: https://docs.benchling.com/docs/authentication, read 2026-12-26.
- **App creation, install and project access:** https://docs.benchling.com/docs/getting-started-benchling-apps, read 2026-12-26.
- **Live, unauthenticated, 2026-12-26** (a made-up tenant such as `acme.benchling.com` does not resolve in DNS, so `benchling.com`, which serves the same API, was used):
  - `GET https://benchling.com/api/v3/project/items` and `GET https://benchling.com/api/v3/entry/items` answered 401 `{"error": {"type": "authentication_error", "message": "Failed to authenticate"}}`: the paths exist and want a token.
  - `POST https://benchling.com/oauth/token` with `grant_type=client_credentials` and no client answered 401 `{"error": {"type": "invalid_client", …}}`: the token address is where the document says.

## Not verified

- **No authenticated call** was made: no tool has returned data, and the shape of a real token answer was taken from the docs page, not seen.
- The token endpoint's error answer puts `error` as an object, not a string; the host then shows only the status code in its refusal message. Not a blocker, but the customer will see "refused the sign-in (401)" without Benchling's words.
- Whether every tenant has all v3 object types used here (results, workflow tasks) depends on its Benchling modules; not checked.

## Free test access

None found on Benchling's own pages. Benchling's help centre says API access and Benchling Apps are for enterprise tenants (https://help.benchling.com/hc/en-us/articles/9714802977805-Access-the-Benchling-Developer-Platform). Benchling's academic plan is free, but its own pages describe that offer for Benchling AI (https://www.benchling.com/ai), not the Developer Platform. Ask Benchling whether a sandbox tenant comes with the customer's contract.

## Host support needed

None. Client credentials with the secret in the body is supported. (The personal-key route would need the customer to Base64-encode `key:` themselves; a host field that builds a Basic header from a user name and an empty password would remove that step.)

## Vendor documents the tools were cut from

- https://docs.benchling.com/openapi/benchling-api.yaml (version 1.0.0)
