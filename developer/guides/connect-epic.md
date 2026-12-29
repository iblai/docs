# How to connect Epic to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/epic.md`](https://github.com/iblai/ontology/blob/main/docs/systems/epic.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/epic.png" alt="Epic logo" width="56" height="56">

ibl.ai/ontology serves Epic as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Epic with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Epic tile picked under Systems, beside the HTTP API form it fills: name `epic`, a base URL of the shape `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/epic.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_capability_statement` | `GET /metadata` | Returns the server's CapabilityStatement: the Epic version, the resources and interactions it serves, the search parameters each takes and its OAuth endpoints. |
| `search_patients` | `GET /Patient` | Searches patients by name, birth date, sex, identifier (e.g. MRN), address or contact details; returns a Bundle of Patient resources. |
| `get_patient` | `GET /Patient/{id}` | Returns one patient: names, identifiers, birth date, sex, addresses, contacts and general practitioner. |
| `search_encounters` | `GET /Encounter` | Searches a patient's encounters (visits, admissions, telephone and other contacts) by date, class, status or type. |
| `get_encounter` | `GET /Encounter/{id}` | Returns one encounter: class, type, status, period, participants, reasons, diagnoses and location. |
| `search_observations` | `GET /Observation` | Searches a patient's observations, such as vital signs, lab results and social history, by category, code and date. |
| `get_observation` | `GET /Observation/{id}` | Returns one observation: code, value, units, reference range, interpretation and effective time. |
| `search_conditions` | `GET /Condition` | Searches a patient's conditions (problem list items, encounter diagnoses, health concerns) by category, clinical status, code or dates. |
| `search_medication_requests` | `GET /MedicationRequest` | Searches a patient's medication orders by status, intent, category or date. |
| `search_allergy_intolerances` | `GET /AllergyIntolerance` | Searches a patient's allergies and intolerances by clinical status, category or criticality. |
| `search_appointments` | `GET /Appointment` | Searches a patient's appointments by date, status, practitioner or location. |
| `search_immunizations` | `GET /Immunization` | Searches a patient's immunization records by date, status or vaccine code. |
| `search_procedures` | `GET /Procedure` | Searches a patient's procedures by date, category, code or status. |
| `search_diagnostic_reports` | `GET /DiagnosticReport` | Searches a patient's diagnostic reports (lab panels, imaging and other results) by category, code, date or status. |
| `search_document_references` | `GET /DocumentReference` | Searches a patient's documents, such as clinical notes, by category, type, date or encounter; each entry links to its content. |
| `get_practitioner` | `GET /Practitioner/{id}` | Returns one practitioner: names, identifiers such as the NPI, qualifications and contact details. |

In a deployment each tool's name starts with the system's, e.g. `epic_get_capability_statement`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `epic_get_capability_statement`

`GET /metadata` · reads

Returns the server's CapabilityStatement: the Epic version, the resources and interactions it serves, the search parameters each takes and its OAuth endpoints.

Sent on every call: `Accept: application/fhir+json`.

It takes no parameters.

### `epic_search_patients`

`GET /Patient` · reads

Searches patients by name, birth date, sex, identifier (e.g. MRN), address or contact details; returns a Bundle of Patient resources.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `identifier` | query | no | An identifier, as system\|value, e.g. an MRN with the organization's MRN system OID. |
| `family` | query | no | The family name. |
| `given` | query | no | A given name. |
| `name` | query | no | Text matched against any part of the name. |
| `birthdate` | query | no | A date, e.g. 1970-01-01. |
| `gender` | query | no | male, female, other or unknown. |
| `address-postalcode` | query | no | A postal code. |
| `telecom` | query | no | A phone number or email address. |
| `email` | query | no | An email address. |

### `epic_get_patient`

`GET /Patient/{id}` · reads

Returns one patient: names, identifiers, birth date, sex, addresses, contacts and general practitioner.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Patient's FHIR ID, as a search returns it in entry[].resource.id. |

### `epic_search_encounters`

`GET /Encounter` · reads

Searches a patient's encounters (visits, admissions, telephone and other contacts) by date, class, status or type.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `class` | query | no | The class's code, e.g. AMB, IMP or EMER. |
| `status` | query | no | planned, arrived, in-progress, finished or cancelled, among others. |
| `type` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `identifier` | query | no | — |
| `practitioner` | query | no | A participating practitioner, e.g. Practitioner/<FHIR ID>. |
| `location` | query | no | A location, e.g. Location/<FHIR ID>. |

### `epic_get_encounter`

`GET /Encounter/{id}` · reads

Returns one encounter: class, type, status, period, participants, reasons, diagnoses and location.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Encounter's FHIR ID, as a search returns it in entry[].resource.id. |

### `epic_search_observations`

`GET /Observation` · reads

Searches a patient's observations, such as vital signs, lab results and social history, by category, code and date.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `category` | query | no | vital-signs, laboratory, social-history, survey, exam or another category code. |
| `code` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `issued` | query | no | When the result was released, with an optional prefix, e.g. ge2024-01-01. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `status` | query | no | registered, preliminary, final, amended, corrected or cancelled. |

### `epic_get_observation`

`GET /Observation/{id}` · reads

Returns one observation: code, value, units, reference range, interpretation and effective time.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Observation's FHIR ID, as a search returns it in entry[].resource.id. |

### `epic_search_conditions`

`GET /Condition` · reads

Searches a patient's conditions (problem list items, encounter diagnoses, health concerns) by category, clinical status, code or dates.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `category` | query | no | problem-list-item, encounter-diagnosis or health-concern. |
| `clinical-status` | query | no | active, inactive or resolved, among others. |
| `verification-status` | query | no | unconfirmed, provisional, confirmed or refuted, among others. |
| `code` | query | no | A token, e.g. an ICD-10-CM or SNOMED CT code as system\|code. |
| `onset-date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `recorded-date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |

### `epic_search_medication_requests`

`GET /MedicationRequest` · reads

Searches a patient's medication orders by status, intent, category or date.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `status` | query | no | active, on-hold, cancelled, completed, stopped, draft or unknown. |
| `intent` | query | no | proposal, plan, order or another intent code. |
| `category` | query | no | inpatient, outpatient, community or discharge. |
| `authoredon` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |

### `epic_search_allergy_intolerances`

`GET /AllergyIntolerance` · reads

Searches a patient's allergies and intolerances by clinical status, category or criticality.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `clinical-status` | query | no | active, inactive or resolved. |
| `verification-status` | query | no | unconfirmed, confirmed, refuted or entered-in-error. |
| `category` | query | no | food, medication, environment or biologic. |
| `criticality` | query | no | low, high or unable-to-assess. |
| `code` | query | no | The substance's code as system\|code. |

### `epic_search_appointments`

`GET /Appointment` · reads

Searches a patient's appointments by date, status, practitioner or location.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `status` | query | no | proposed, pending, booked, arrived, fulfilled, cancelled, noshow or checked-in. |
| `practitioner` | query | no | A practitioner, e.g. Practitioner/<FHIR ID>. |
| `location` | query | no | A location, e.g. Location/<FHIR ID>. |
| `service-type` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `identifier` | query | no | — |

### `epic_search_immunizations`

`GET /Immunization` · reads

Searches a patient's immunization records by date, status or vaccine code.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `status` | query | no | completed, entered-in-error or not-done. |
| `vaccine-code` | query | no | A CVX code as system\|code, e.g. http://hl7.org/fhir/sid/cvx\|208. |

### `epic_search_procedures`

`GET /Procedure` · reads

Searches a patient's procedures by date, category, code or status.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `category` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `code` | query | no | A procedure code as system\|code, e.g. CPT or SNOMED CT. |
| `status` | query | no | preparation, in-progress, completed, stopped or entered-in-error, among others. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |

### `epic_search_diagnostic_reports`

`GET /DiagnosticReport` · reads

Searches a patient's diagnostic reports (lab panels, imaging and other results) by category, code, date or status.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `category` | query | no | A category code, e.g. LAB or RAD. |
| `code` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `status` | query | no | registered, partial, preliminary, final, amended or corrected, among others. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `issued` | query | no | When the report was released, with an optional prefix. |

### `epic_search_document_references`

`GET /DocumentReference` · reads

Searches a patient's documents, such as clinical notes, by category, type, date or encounter; each entry links to its content.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's FHIR ID, e.g. erXuFYUfucBZaryVksYEcMg3 or Patient/erXuFYUfucBZaryVksYEcMg3. |
| `category` | query | no | A category code, e.g. clinical-note. |
| `type` | query | no | A LOINC document type as system\|code, e.g. http://loinc.org\|11506-3. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01; repeat for a range. |
| `period` | query | no | When the documented service happened, with an optional prefix. |
| `encounter` | query | no | An encounter, e.g. Encounter/<FHIR ID>. |
| `status` | query | no | current, superseded or entered-in-error. |

### `epic_get_practitioner`

`GET /Practitioner/{id}` · reads

Returns one practitioner: names, identifiers such as the NPI, qualifications and contact details.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Practitioner's FHIR ID, as a search returns it in entry[].resource.id. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `the customer's own`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: The organization's Epic FHIR R4 base URL and its token URL (both in {base}/.well-known/smart-configuration), a clinician-facing confidential client from fhir.epic.com (Build Apps) with a client secret provisioned for that organization, and a refresh token from one standalone sign-in by the Epic user the agent acts as.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**: the customer's own, of the shape `https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `EPIC_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `EPIC_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `epic_get_capability_statement` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/epic/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"epic_get_capability_statement","arguments":{}}}'
```

The server makes `GET /metadata` on Epic with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Epic's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Epic's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The organization's Epic FHIR R4 base URL**, e.g. `https://<host>/<instance>/api/FHIR/R4` (Epic's own sandbox is `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4`). The organization's Epic team gives it; its token URL is in `{base}/.well-known/smart-configuration` (`token_endpoint`) and in the CapabilityStatement's `oauth-uris` extension.
- **A clinician-facing ("frontend") confidential client** built on fhir.epic.com (Build Apps), downloaded and activated by the organization, with a **client secret** provisioned for that organization ("Review & Manage Downloads" on the Build Apps tab), "Require Refresh Tokens" set, and the read APIs for Patient, Encounter, Observation, Condition, MedicationRequest, AllergyIntolerance, Appointment, Immunization, Procedure, DiagnosticReport, DocumentReference and Practitioner selected.
- **A refresh token**, obtained once outside the host by a standalone launch (authorization code grant) signed in as the Epic user the agent will act as. Every call then runs with that user's access.
- Source for all of the above: Epic's OAuth 2.0 specification page, https://fhir.epic.com/Documentation?docId=oauth2 (sections "Provisioning Client Credentials", "Standalone Launch", "Step 5: Use a Refresh Token to Obtain a New Access Token").

## How sign-in works

- **Epic backend (system) apps cannot use this host.** Epic's page says of client credentials: "For backend apps or frontend confidential client apps, Epic recommends using a JWK Set URL (JKU) but you may upload a public key or client secret (frontend confidential client apps only)." A Backend Systems app therefore authenticates with a signed JWT assertion (`client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, RS384 preferred), which the host does not support. See "Host support needed".
- **What the definition uses instead:** the host's `refresh_token` grant with `clientAuth: basic`. Epic documents exactly this request for a confidential client using a client secret: `POST {token URL}` with `Authorization: Basic base64(client_id:client_secret)` and body `grant_type=refresh_token&refresh_token=…`, with no `client_id` in the body (same page, "Use a Refresh Token to Obtain a New Access Token"). The host sends that form and no `scope` (the scope field is left empty).
- **This is user-context access, not system access.** The token carries the signed-in user's rights and the `user/…` or `patient/…` scopes granted at launch. It is the honest fit the host has for Epic; it is not Epic's backend services profile.
- The sandbox's smart-configuration (fetched 2026-12-26) lists `token_endpoint_auth_methods_supported: client_secret_post, client_secret_basic, private_key_jwt` and `grant_types_supported: authorization_code, refresh_token, client_credentials, urn:ietf:params:oauth:grant-type:jwt-bearer, urn:ietf:params:oauth:grant-type:token-exchange`.
- **The refresh token expires.** Its lifetime is set per app and by the user's choice of access duration at sign-in (Epic's page mentions "your app's refresh-token lifetime and the persistent access duration selected by a user during authorization"); when it lapses the customer repeats the standalone launch.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Epic** tile.
2. Enter the address, of the shape `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "epic",
    "baseUrl": "https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4",
    "tokenUrl": "https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token",
    "clientId": "…",
    "clientSecret": "${EPIC_SECRET}",
    "refreshToken": "${EPIC_REFRESH_TOKEN}"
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

## Connect Epic to Claude, ChatGPT, Gemini, Copilot and Grok

Once Epic's tools are in a deployed server (here named `epic`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/epic/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `epic_get_capability_statement` and so on, only those in the toolsets the key reaches.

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

### How to connect Epic to Claude

#### Claude Code

```bash
claude mcp add --transport http epic https://ontology.school.edu/<platform>/epic/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"epic": {"type": "http", "url": "https://ontology.school.edu/<platform>/epic/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Epic` and the URL `https://ontology.school.edu/<platform>/epic/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "epic": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/epic/mcp",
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
      "content": "Which tools do you have from Epic?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/epic/mcp",
      "name": "epic",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "epic"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Epic to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Epic today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Epic?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "epic",
      "server_url": "https://ontology.school.edu/<platform>/epic/mcp",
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
[mcp_servers.epic]
url = "https://ontology.school.edu/<platform>/epic/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Epic to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "epic": {
      "httpUrl": "https://ontology.school.edu/<platform>/epic/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" epic https://ontology.school.edu/<platform>/epic/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Epic?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "epic",
      "url": "https://ontology.school.edu/<platform>/epic/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Epic that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Epic to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "epic": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/epic/mcp",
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
copilot mcp add --transport http epic https://ontology.school.edu/<platform>/epic/mcp \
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
    "epic": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/epic/mcp",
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
    "epic": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/epic/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Epic`, a description and the URL `https://ontology.school.edu/<platform>/epic/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Epic to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Epic?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/epic/mcp",
      "server_label": "epic",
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
    server_url="https://ontology.school.edu/<platform>/epic/mcp",
    server_label="epic",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http epic https://ontology.school.edu/<platform>/epic/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.epic]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Epic that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Epic to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "epic": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/epic/mcp",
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
    "epic": {
      "url": "https://ontology.school.edu/<platform>/epic/mcp",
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

- **How Epic relates to the generic `fhir` system.** `scripts/library/fhir.json` is plain HL7 FHIR R4 with a client-credentials secret, and its notes already flag that SMART Backend Services servers refuse a secret. Epic is that case: its backend apps use JWT assertions only, so the `fhir` tile cannot reach an Epic backend app. This `epic` system differs from `fhir` in three ways: it signs in with a refresh token from a clinician-facing client, its search parameters are restricted to those Epic's own CapabilityStatement declares (e.g. `telecom`, `issued`, `vaccine-code`, Condition `health-concern` category), and it adds Immunization, Procedure, DiagnosticReport and DocumentReference searches. Paths are the same FHIR R4 paths.
- **XML by default.** `GET /metadata` with no Accept header answered XML (`<CapabilityStatement xmlns="http://hl7.org/fhir">`); with `Accept: application/fhir+json` it answered JSON. The definition therefore sends `Accept: application/fhir+json` itself, as a fixed header on every tool. Whether resource reads also default to XML was not tested (they need a token).
- **IDs are Epic FHIR IDs**, long opaque strings (e.g. the sandbox's `erXuFYUfucBZaryVksYEcMg3`), not MRNs. An MRN is searched with `identifier=<organization's MRN OID>|<MRN>`; the OID differs per organization (Epic's RPM section on the OAuth page gives the sandbox's as `urn:oid:1.2.840.114350.1.13.0.1.7.5.737384.14`).
- **No `_`-prefixed parameters** (`_count`, `_id`, `_lastUpdated`), as for `fhir`: the host's parameter rule rejects them. Paging links (`link[relation=next]`) cannot be followed.
- **Epic splits some resources into separate APIs by category** on its specifications site (e.g. Observation for labs, vital signs, social history), each selected on the app. A search for a category the app was not given answers with an authorization error or an OperationOutcome warning. The specifications site is rendered by JavaScript and was not read; this is from the OAuth page's troubleshooting notes on sub-resources.
- **Rights follow the user.** A search returns only what the signed-in Epic user may see.

## What was verified and how

- Sign-in facts: Epic's OAuth 2.0 specification page, https://fhir.epic.com/Documentation?docId=oauth2 , fetched 2026-12-26 (the quotes above).
- Paths and query parameters: Epic's own CapabilityStatement from its public sandbox, `GET https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/metadata` with `Accept: application/fhir+json`, answered 200, software "Epic", version "November 2026", FHIR 4.0.1. Every query parameter of every tool was checked present in that statement's `searchParam` list for its resource (scripted comparison, no misses), and every resource has `read` and `search-type` interactions there.
- `GET {sandbox}/.well-known/smart-configuration` answered 200 with the token endpoint `https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token` and the auth methods quoted above.
- Without a token, `GET {sandbox}/Patient?family=Lin` and `GET {sandbox}/Patient/erXuFYUfucBZaryVksYEcMg3` answered **401** with `WWW-Authenticate: Bearer`, confirming host and path.
- `node scripts/library.mjs epic --check` passes (16 endpoints).
- `get_capability_statement` is the only tool that returned data live (the `/metadata` call above). 1 of 16.

## Not verified

- No token was obtained and no clinical read was made: 15 of 16 tools are unverified live.
- That a refresh token issued to a clinician-facing confidential client is accepted with Basic auth in the sandbox or at a customer (documented, not exercised).
- Whether each organization enables every search parameter, Epic's per-category API split for each resource, and required parameter combinations (e.g. whether Observation search requires `category`).
- Value lists in the notes (statuses, classes) are FHIR R4's, not read from Epic per resource.

## Free test access

Epic's pages say developers can register on fhir.epic.com (Epic on FHIR) and build apps against the sandbox, with "Sandbox" (non-production) client IDs; the sandbox base is `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4`. No account was created. The sandbox's `/metadata` and `/.well-known/smart-configuration` answer without credentials; every resource read needs a token.

## Host support needed

1. **SMART Backend Services sign-in** (private-key-signed JWT client assertion, RS384/ES384, key held by the host). This is what Epic Backend Systems apps require and what would give true system access instead of a user's refresh token. Same item as `fhir` #1.
2. **Query names starting with `_`** and **following a Bundle's `next` link**, as for `fhir`.
