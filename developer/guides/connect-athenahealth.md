# How to connect athenahealth athenaOne to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/athenahealth.md`](https://github.com/iblai/ontology/blob/main/docs/systems/athenahealth.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/athenahealth.png" alt="athenahealth athenaOne logo" width="56" height="56">

ibl.ai/ontology serves athenahealth athenaOne as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read athenahealth athenaOne with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The athenahealth athenaOne tile picked under Systems, beside the HTTP API form it fills: name `athenahealth`, base URL `https://api.platform.athenahealth.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/athenahealth.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_capability_statement` | `GET /fhir/r4/metadata` | Returns athenahealth's FHIR R4 CapabilityStatement: the resources it serves, the search parameters each takes and its OAuth endpoints. |
| `search_patients` | `GET /fhir/r4/Patient` | Searches patients in a practice by name, birth date, gender, identifier or department; returns a Bundle of Patient resources. |
| `get_patient` | `GET /fhir/r4/Patient/{id}` | Returns one patient: names, identifiers, birth date, gender, addresses and contacts. |
| `search_encounters` | `GET /fhir/r4/Encounter` | Searches a patient's encounters by date, location, practitioner or service provider. |
| `get_encounter` | `GET /fhir/r4/Encounter/{id}` | Returns one encounter: class, type, status, period, participants, reasons and location. |
| `search_observations` | `GET /fhir/r4/Observation` | Searches a patient's observations, such as vital signs, lab results and social history, by category, code and issued date. |
| `get_observation` | `GET /fhir/r4/Observation/{id}` | Returns one observation: code, value, units, reference range, interpretation and effective time. |
| `search_conditions` | `GET /fhir/r4/Condition` | Searches a patient's conditions (problem list items, encounter diagnoses, health concerns) by category, code or encounter. |
| `search_medication_requests` | `GET /fhir/r4/MedicationRequest` | Searches a patient's medication orders by status, intent, code or date written. |
| `search_allergy_intolerances` | `GET /fhir/r4/AllergyIntolerance` | Searches a patient's allergies and intolerances, optionally by substance code. |
| `get_appointment` | `GET /fhir/r4/Appointment/{id}` | Returns one appointment: status, start and end, the patient, practitioner and location taking part, and the appointment type. |
| `search_immunizations` | `GET /fhir/r4/Immunization` | Searches a patient's immunization records by date, status or vaccine code. |
| `search_procedures` | `GET /fhir/r4/Procedure` | Searches a patient's procedures by date, encounter or performer. |
| `search_diagnostic_reports` | `GET /fhir/r4/DiagnosticReport` | Searches a patient's diagnostic reports (lab and imaging results) by category, code, date or encounter. |
| `search_document_references` | `GET /fhir/r4/DocumentReference` | Searches a patient's documents, such as clinical notes, by category, type, date or encounter; each entry links to its content. |
| `get_practitioner` | `GET /fhir/r4/Practitioner/{id}` | Returns one practitioner: names, identifiers such as the NPI, and contact details. |

In a deployment each tool's name starts with the system's, e.g. `athenahealth_get_capability_statement`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `athenahealth_get_capability_statement`

`GET /fhir/r4/metadata` · reads

Returns athenahealth's FHIR R4 CapabilityStatement: the resources it serves, the search parameters each takes and its OAuth endpoints.

Sent on every call: `Accept: application/fhir+json`.

It takes no parameters.

### `athenahealth_search_patients`

`GET /fhir/r4/Patient` · reads

Searches patients in a practice by name, birth date, gender, identifier or department; returns a Bundle of Patient resources.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `identifier` | query | no | A patient identifier, as system\|value or value. |
| `name` | query | no | Text matched against any part of the name. |
| `family` | query | no | A portion of the family name. |
| `given` | query | no | A given name. |
| `birthdate` | query | no | A date, e.g. 1970-01-01. |
| `gender` | query | no | male, female, other or unknown. |
| `ah-department` | query | no | A department, as Organization/a-<practice ID>.Department-<department ID>, e.g. Organization/a-195000.Department-1. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_get_patient`

`GET /fhir/r4/Patient/{id}` · reads

Returns one patient: names, identifiers, birth date, gender, addresses and contacts.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Patient's FHIR ID, as a search returns it in entry[].resource.id. |

### `athenahealth_search_encounters`

`GET /fhir/r4/Encounter` · reads

Searches a patient's encounters by date, location, practitioner or service provider.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `location` | query | no | A location, e.g. Location/<FHIR ID>. |
| `practitioner` | query | no | A practitioner, e.g. Practitioner/<FHIR ID>. |
| `service-provider` | query | no | An organization, e.g. Organization/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_get_encounter`

`GET /fhir/r4/Encounter/{id}` · reads

Returns one encounter: class, type, status, period, participants, reasons and location.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Encounter's FHIR ID, as a search returns it in entry[].resource.id. |

### `athenahealth_search_observations`

`GET /fhir/r4/Observation` · reads

Searches a patient's observations, such as vital signs, lab results and social history, by category, code and issued date.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `category` | query | no | vital-signs, laboratory, social-history or another category code. |
| `code` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `date` | query | no | When the observation was issued, with an optional prefix, e.g. ge2024-01-01. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_get_observation`

`GET /fhir/r4/Observation/{id}` · reads

Returns one observation: code, value, units, reference range, interpretation and effective time.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Observation's FHIR ID, as a search returns it in entry[].resource.id. |

### `athenahealth_search_conditions`

`GET /fhir/r4/Condition` · reads

Searches a patient's conditions (problem list items, encounter diagnoses, health concerns) by category, code or encounter.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `category` | query | no | problem-list-item, encounter-diagnosis or health-concern. |
| `code` | query | no | A condition code as system\|code, e.g. ICD-10-CM or SNOMED CT. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_search_medication_requests`

`GET /fhir/r4/MedicationRequest` · reads

Searches a patient's medication orders by status, intent, code or date written.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `status` | query | no | active, on-hold, cancelled, completed, stopped, draft or unknown. |
| `intent` | query | no | proposal, plan, order or another intent code. |
| `code` | query | no | The medication's code, e.g. an RxNorm code as system\|code. |
| `authoredon` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_search_allergy_intolerances`

`GET /fhir/r4/AllergyIntolerance` · reads

Searches a patient's allergies and intolerances, optionally by substance code.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `code` | query | no | The substance's code as system\|code. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_get_appointment`

`GET /fhir/r4/Appointment/{id}` · reads

Returns one appointment: status, start and end, the patient, practitioner and location taking part, and the appointment type.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Appointment's FHIR ID, as a search returns it in entry[].resource.id. |

### `athenahealth_search_immunizations`

`GET /fhir/r4/Immunization` · reads

Searches a patient's immunization records by date, status or vaccine code.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `status` | query | no | completed, entered-in-error or not-done. |
| `vaccine-code` | query | no | A CVX code as system\|code, e.g. http://hl7.org/fhir/sid/cvx\|208. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_search_procedures`

`GET /fhir/r4/Procedure` · reads

Searches a patient's procedures by date, encounter or performer.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `performer` | query | no | Who performed it, e.g. Practitioner/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_search_diagnostic_reports`

`GET /fhir/r4/DiagnosticReport` · reads

Searches a patient's diagnostic reports (lab and imaging results) by category, code, date or encounter.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `category` | query | no | A category code, e.g. LAB. |
| `code` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_search_document_references`

`GET /fhir/r4/DocumentReference` · reads

Searches a patient's documents, such as clinical notes, by category, type, date or encounter; each entry links to its content.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ah-practice` | query | no | The athenaOne practice, as Organization/a-1.Practice-<practice ID>, e.g. Organization/a-1.Practice-195000. |
| `patient` | query | no | The patient's FHIR ID, as Patient/<id> or <id>, from search_patients. |
| `category` | query | no | A category code, e.g. clinical-note. |
| `type` | query | no | A LOINC document type as system\|code, e.g. http://loinc.org\|11506-3. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `cursor` | query | no | Where the next page starts, as the previous Bundle's next link gives it. |

### `athenahealth_get_practitioner`

`GET /fhir/r4/Practitioner/{id}` · reads

Returns one practitioner: names, identifiers such as the NPI, and contact details.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Practitioner's FHIR ID, as a search returns it in entry[].resource.id. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `/oauth2/v1/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: A 2-legged (system) app's client ID and secret from the athenahealth Developer Portal, with system read scopes for these FHIR R4 resources and access to the practice; for the Preview (sandbox) environment use https://api.preview.platform.athenahealth.com instead.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**, filled with `/oauth2/v1/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `ATHENAHEALTH_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `system/Patient.read system/Encounter.read system/Observation.read system/Condition.read system/MedicationRequest.read system/AllergyIntolerance.read system/Appointment.read system/Immunization.read system/Procedure.read system/DiagnosticReport.read system/DocumentReference.read system/Practitioner.read`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `athenahealth_get_capability_statement` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/athenahealth/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"athenahealth_get_capability_statement","arguments":{}}}'
```

The server makes `GET /fhir/r4/metadata` on athenahealth athenaOne with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<athenahealth athenaOne's JSON answer, as text>"
      }
    ]
  }
}
```

The text is athenahealth athenaOne's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A 2-legged OAuth app's client ID and secret** from the athenahealth Developer Portal, with system read scopes for the twelve FHIR R4 resources the tools read, and access to the athenaOne practice(s) the agent will read. athenahealth's own repository says: "See athenahealth API Onboarding Overview (https://docs.athenahealth.com/api/guides/onboarding-overview) for details on how to register a new athenahealth Developer Portal account and get an OAuth client ID and secret pair", and "Currently only 2-Legged OAuth apps are permitted…" for its event APIs. Source: https://github.com/athenahealth/aone-fhir-subscriptions (README, section 2.2).
- **The practice ID**, which most searches take as `ah-practice=Organization/a-1.Practice-<practice ID>` (format from the same README, e.g. `a-1.Practice-195000`).
- **The environment.** The base URL is prefilled with production, `https://api.platform.athenahealth.com`; the Preview (sandbox) environment is `https://api.preview.platform.athenahealth.com`. The FHIR paths sit under `/fhir/r4` on either (README: "Preview: https://api.preview.platform.athenahealth.com/fhir/r4, Production: https://api.platform.athenahealth.com/fhir/r4").

## How sign-in works

- OAuth 2.0 **client credentials with the client ID and secret in a Basic header**, which the host supports (`grant: client_credentials, clientAuth: basic`, `tokenUrl: /oauth2/v1/token` relative to the base URL).
- Confirmed from athenahealth's own sample code: `samplecode/java/src/main/resources/application.yaml` sets `iam.host: https://api.preview.platform.athenahealth.com/oauth2/v1/token`, `grantType: client_credentials` and `scopes: athena/service/Athenanet.MDP.* system/Patient.read`; `IAMServiceImpl.java` sends `Authorization: Basic base64(clientId:clientSecret)`, `Content-Type: application/x-www-form-urlencoded`, and `grant_type` and `scope` in the form. https://github.com/athenahealth/aone-fhir-subscriptions/tree/main/samplecode/java
- The production smart-configuration (`GET https://api.platform.athenahealth.com/fhir/r4/.well-known/smart-configuration`, 2026-12-26) lists `token_endpoint: https://api.platform.athenahealth.com/oauth2/v1/token`, `grant_types_supported: authorization_code, client_credentials` and `token_endpoint_auth_methods_supported: client_secret_basic, client_secret_post, client_secret_jwt, private_key_jwt, none`.
- The prefilled scope is `system/<Resource>.read` for the twelve resources. Whether athenahealth refuses a token request naming a scope the app was not granted was not tested; the customer trims the scope to what the portal granted.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **athenahealth athenaOne** tile.
2. Enter the address (`https://api.platform.athenahealth.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "athenahealth",
    "clientId": "…",
    "clientSecret": "${ATHENAHEALTH_SECRET}"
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

## Connect athenahealth athenaOne to Claude, ChatGPT, Gemini, Copilot and Grok

Once athenahealth athenaOne's tools are in a deployed server (here named `athenahealth`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/athenahealth/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `athenahealth_get_capability_statement` and so on, only those in the toolsets the key reaches.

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

### How to connect athenahealth athenaOne to Claude

#### Claude Code

```bash
claude mcp add --transport http athenahealth https://ontology.school.edu/<platform>/athenahealth/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"athenahealth": {"type": "http", "url": "https://ontology.school.edu/<platform>/athenahealth/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `athenahealth athenaOne` and the URL `https://ontology.school.edu/<platform>/athenahealth/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "athenahealth": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/athenahealth/mcp",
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
      "content": "Which tools do you have from athenahealth athenaOne?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
      "name": "athenahealth",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "athenahealth"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect athenahealth athenaOne to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect athenahealth athenaOne today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from athenahealth athenaOne?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "athenahealth",
      "server_url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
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
[mcp_servers.athenahealth]
url = "https://ontology.school.edu/<platform>/athenahealth/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect athenahealth athenaOne to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "athenahealth": {
      "httpUrl": "https://ontology.school.edu/<platform>/athenahealth/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" athenahealth https://ontology.school.edu/<platform>/athenahealth/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from athenahealth athenaOne?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "athenahealth",
      "url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting athenahealth athenaOne that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect athenahealth athenaOne to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "athenahealth": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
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
copilot mcp add --transport http athenahealth https://ontology.school.edu/<platform>/athenahealth/mcp \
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
    "athenahealth": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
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
    "athenahealth": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `athenahealth athenaOne`, a description and the URL `https://ontology.school.edu/<platform>/athenahealth/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect athenahealth athenaOne to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from athenahealth athenaOne?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
      "server_label": "athenahealth",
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
    server_url="https://ontology.school.edu/<platform>/athenahealth/mcp",
    server_label="athenahealth",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http athenahealth https://ontology.school.edu/<platform>/athenahealth/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.athenahealth]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting athenahealth athenaOne that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect athenahealth athenaOne to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "athenahealth": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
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
    "athenahealth": {
      "url": "https://ontology.school.edu/<platform>/athenahealth/mcp",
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

- **FHIR R4 only.** athenaOne's proprietary REST API (`/v1/{practiceid}/…`) is documented at docs.athenahealth.com, a JavaScript-rendered portal whose pages return an empty shell to a plain fetch (checked: `/api/`, `/api/guides/authorization-overview`). Only two proprietary paths appear in athenahealth's GitHub sample (`/v1/{practiceid}/appointments/{id}`, `/v1/{practiceid}/patients/{patientid}/documents/order/{id}`), too few to build on, so no proprietary endpoint is included.
- **`ah-practice` on searches.** athenahealth's CapabilityStatement lists `ah-practice` ("Search by Athena Practice…") on every resource used; for a 2-legged app that may span several practices it is the practice filter. Whether a search without it is refused was not tested.
- **No Appointment search.** athenahealth's Appointment search takes only `_id`, `_query`, `base-appointment-id`, `group-appointment-id`, `ah-practice` and `_security`; `_`-prefixed names are not allowed by the host, so only `get_appointment` (read by ID) is offered.
- **Paging by `cursor`.** athenahealth's searches take a `cursor` token ("An identifier for the first resource to return"); the tools expose it so an agent can pass the value from the previous Bundle's `next` link.
- **Search parameters are narrower than R4.** Patient search has no address or phone parameter; Observation `date` searches `Observation.issued` (per the CapabilityStatement).
- **How it relates to `fhir`:** same FHIR R4 paths under `/fhir/r4`, same client-credentials-with-Basic sign-in; this definition fixes athenahealth's host and token URL and uses only parameters athenahealth declares, plus its `ah-practice`, `ah-department` and `cursor`.
- **Unauthenticated answers.** FHIR paths answer 401 with an OperationOutcome (`"details":"Not Authorized","code":"login"`); proprietary `/v1/…` paths answer 401 `{"error":"Access Token Missing"}`.

## What was verified and how

- The definition sends `Accept: application/fhir+json` as a fixed header on every tool; athenahealth's answer to it with a token was not tested.

- Paths and query parameters: athenahealth's own CapabilityStatement, `GET https://api.platform.athenahealth.com/fhir/r4/metadata` (and the same on the Preview host), answered 200 without credentials: "athenahealth FHIR Server", instantiating US Core 3.1.1 and 6.1.0. Every query parameter of every tool was checked present in its resource's `searchParam` list (scripted comparison, no misses); each resource has `read` and `search-type`.
- Sign-in: athenahealth's GitHub sample (above) and the production smart-configuration.
- Without a token, `GET {prod or preview}/fhir/r4/Patient/123` answered **401** and `GET {prod or preview}/v1/195900/patients/1` answered **401**, confirming hosts and paths.
- `node scripts/library.mjs athenahealth --check` passes (16 endpoints).
- `get_capability_statement` is the only tool that returned data live. 1 of 16.

## Not verified

- No token was obtained and no clinical read was made: 15 of 16 tools are unverified live.
- docs.athenahealth.com could not be read (client-rendered); nothing here was taken from it. Rate limits, required parameter combinations, the scope names the portal grants, and the meaning of `ah-chart-sharing-group` were not confirmed.
- Whether `ah-practice` is required on each search, and the FHIR ID format of patients and other resources (only Organization/practice and department ID formats appear in athenahealth's README).
- Whether the token endpoint accepts the prefilled scope list unchanged.

## Free test access

athenahealth's README points to the Developer Portal onboarding guide (https://docs.athenahealth.com/api/guides/onboarding-overview) for registering an account and getting a client ID and secret, and names the Preview environment `https://api.preview.platform.athenahealth.com`. The guide itself is client-rendered and was not read; whether a Preview account is free was not confirmed. No account was created.

## Host support needed

1. **Query names starting with `_`**, for Appointment search (`_query`), `_id`, `_count` and `_lastUpdated`.
