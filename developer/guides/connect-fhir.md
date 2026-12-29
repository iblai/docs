# How to connect HL7 FHIR R4 to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/fhir.md`](https://github.com/iblai/ontology/blob/main/docs/systems/fhir.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/fhir.png" alt="HL7 FHIR R4 logo" width="56" height="56">

ibl.ai/ontology serves HL7 FHIR R4 as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read HL7 FHIR R4 with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The HL7 FHIR R4 tile picked under Systems, beside the HTTP API form it fills: name `fhir`, a base URL of the shape `https://fhir.example-hospital.org/r4`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/fhir.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_capability_statement` | `GET /metadata` | Returns the server's CapabilityStatement: its FHIR version, the resources it serves, the search parameters each takes and its OAuth endpoints. |
| `search_patients` | `GET /Patient` | Searches patients by name, birth date, gender, identifier (e.g. MRN) or contact details; returns a Bundle of Patient resources. |
| `get_patient` | `GET /Patient/{id}` | Returns one patient: names, identifiers, birth date, gender, addresses, contacts and links. |
| `search_encounters` | `GET /Encounter` | Searches a patient's encounters (visits and admissions) by date, status, class or practitioner. |
| `get_encounter` | `GET /Encounter/{id}` | Returns one encounter: its class, type, status, period, participants, reasons, diagnoses and location. |
| `search_observations` | `GET /Observation` | Searches a patient's observations, such as vital signs, lab results and social history, by category, code and date. |
| `get_observation` | `GET /Observation/{id}` | Returns one observation: its code, value, units, reference range, interpretation and effective time. |
| `search_conditions` | `GET /Condition` | Searches a patient's conditions (problems and diagnoses) by clinical status, category, code or dates. |
| `get_condition` | `GET /Condition/{id}` | Returns one condition: its code, clinical and verification status, onset, abatement and severity. |
| `search_medication_requests` | `GET /MedicationRequest` | Searches a patient's medication orders and prescriptions by status, intent, medication or date written. |
| `get_medication_request` | `GET /MedicationRequest/{id}` | Returns one medication request: the medication, dosage instructions, status, intent, requester and dispense details. |
| `search_allergy_intolerances` | `GET /AllergyIntolerance` | Searches a patient's allergies and intolerances by clinical status, category, criticality or substance code. |
| `search_appointments` | `GET /Appointment` | Searches appointments by patient, practitioner, date, status or service type. |
| `search_practitioners` | `GET /Practitioner` | Searches practitioners by name or identifier, e.g. an NPI. |
| `get_practitioner` | `GET /Practitioner/{id}` | Returns one practitioner: names, identifiers such as the NPI, qualifications and contact details. |

In a deployment each tool's name starts with the system's, e.g. `fhir_get_capability_statement`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `fhir_get_capability_statement`

`GET /metadata` · reads

Returns the server's CapabilityStatement: its FHIR version, the resources it serves, the search parameters each takes and its OAuth endpoints.

Sent on every call: `Accept: application/fhir+json`.

It takes no parameters.

### `fhir_search_patients`

`GET /Patient` · reads

Searches patients by name, birth date, gender, identifier (e.g. MRN) or contact details; returns a Bundle of Patient resources.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `identifier` | query | no | An identifier, as system\|value or value, e.g. an MRN. |
| `name` | query | no | Text matched against any part of the name. |
| `family` | query | no | The family name, matched from its start. |
| `given` | query | no | A given name, matched from its start. |
| `birthdate` | query | no | A date, e.g. 1970-01-01, or with a prefix such as ge1970. |
| `gender` | query | no | male, female, other or unknown. |
| `address-postalcode` | query | no | — |
| `phone` | query | no | — |
| `email` | query | no | — |
| `active` | query | no | true or false. |
| `general-practitioner` | query | no | The patient's primary care practitioner, e.g. Practitioner/123. |

### `fhir_get_patient`

`GET /Patient/{id}` · reads

Returns one patient: names, identifiers, birth date, gender, addresses, contacts and links.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Patient's logical ID, as a search returns it in entry[].resource.id. |

### `fhir_search_encounters`

`GET /Encounter` · reads

Searches a patient's encounters (visits and admissions) by date, status, class or practitioner.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's logical ID, e.g. 123 or Patient/123. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01 or 2024-03; repeat for a range. |
| `status` | query | no | planned, arrived, triaged, in-progress, onleave, finished or cancelled, among others. |
| `class` | query | no | The class's code, e.g. AMB (ambulatory), IMP (inpatient) or EMER. |
| `type` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `practitioner` | query | no | A participating practitioner, e.g. Practitioner/123. |
| `location` | query | no | A location, e.g. Location/45. |
| `service-provider` | query | no | The organization responsible, e.g. Organization/7. |
| `identifier` | query | no | — |

### `fhir_get_encounter`

`GET /Encounter/{id}` · reads

Returns one encounter: its class, type, status, period, participants, reasons, diagnoses and location.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Encounter's logical ID, as a search returns it in entry[].resource.id. |

### `fhir_search_observations`

`GET /Observation` · reads

Searches a patient's observations, such as vital signs, lab results and social history, by category, code and date.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's logical ID, e.g. 123 or Patient/123. |
| `category` | query | no | vital-signs, laboratory, social-history, imaging, survey, exam or another category code. |
| `code` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01 or 2024-03; repeat for a range. |
| `status` | query | no | registered, preliminary, final, amended, corrected, cancelled or entered-in-error. |
| `encounter` | query | no | An encounter, e.g. Encounter/789. |
| `performer` | query | no | Who made the observation, e.g. Practitioner/123. |
| `value-quantity` | query | no | A value with an optional prefix and unit, e.g. gt100 or 5.4\|http://unitsofmeasure.org\|mg. |

### `fhir_get_observation`

`GET /Observation/{id}` · reads

Returns one observation: its code, value, units, reference range, interpretation and effective time.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Observation's logical ID, as a search returns it in entry[].resource.id. |

### `fhir_search_conditions`

`GET /Condition` · reads

Searches a patient's conditions (problems and diagnoses) by clinical status, category, code or dates.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's logical ID, e.g. 123 or Patient/123. |
| `clinical-status` | query | no | active, recurrence, relapse, inactive, remission or resolved. |
| `verification-status` | query | no | unconfirmed, provisional, differential, confirmed, refuted or entered-in-error. |
| `category` | query | no | problem-list-item or encounter-diagnosis. |
| `code` | query | no | A token, e.g. http://snomed.info/sct\|44054006 or an ICD-10-CM code. |
| `onset-date` | query | no | A date with an optional prefix, e.g. ge2024-01-01 or 2024-03; repeat for a range. |
| `recorded-date` | query | no | A date with an optional prefix, e.g. ge2024-01-01 or 2024-03; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/789. |

### `fhir_get_condition`

`GET /Condition/{id}` · reads

Returns one condition: its code, clinical and verification status, onset, abatement and severity.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Condition's logical ID, as a search returns it in entry[].resource.id. |

### `fhir_search_medication_requests`

`GET /MedicationRequest` · reads

Searches a patient's medication orders and prescriptions by status, intent, medication or date written.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's logical ID, e.g. 123 or Patient/123. |
| `status` | query | no | active, on-hold, cancelled, completed, entered-in-error, stopped, draft or unknown. |
| `intent` | query | no | proposal, plan, order, original-order, reflex-order, filler-order, instance-order or option. |
| `code` | query | no | The medication's code, e.g. http://www.nlm.nih.gov/research/umls/rxnorm\|197361. |
| `authoredon` | query | no | A date with an optional prefix, e.g. ge2024-01-01 or 2024-03; repeat for a range. |
| `encounter` | query | no | An encounter, e.g. Encounter/789. |
| `requester` | query | no | Who ordered it, e.g. Practitioner/123. |

### `fhir_get_medication_request`

`GET /MedicationRequest/{id}` · reads

Returns one medication request: the medication, dosage instructions, status, intent, requester and dispense details.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The MedicationRequest's logical ID, as a search returns it in entry[].resource.id. |

### `fhir_search_allergy_intolerances`

`GET /AllergyIntolerance` · reads

Searches a patient's allergies and intolerances by clinical status, category, criticality or substance code.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's logical ID, e.g. 123 or Patient/123. |
| `clinical-status` | query | no | active, inactive or resolved. |
| `verification-status` | query | no | unconfirmed, confirmed, refuted or entered-in-error. |
| `type` | query | no | allergy or intolerance. |
| `category` | query | no | food, medication, environment or biologic. |
| `criticality` | query | no | low, high or unable-to-assess. |
| `code` | query | no | The substance's code, e.g. an RxNorm or SNOMED CT code. |
| `date` | query | no | When the record was made, e.g. ge2024-01-01. |

### `fhir_search_appointments`

`GET /Appointment` · reads

Searches appointments by patient, practitioner, date, status or service type.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient's logical ID, e.g. 123 or Patient/123. |
| `practitioner` | query | no | A practitioner taking part, e.g. Practitioner/123. |
| `actor` | query | no | Any participant: patient, practitioner, location or device, e.g. Location/45. |
| `date` | query | no | A date with an optional prefix, e.g. ge2024-01-01 or 2024-03; repeat for a range. |
| `status` | query | no | proposed, pending, booked, arrived, fulfilled, cancelled, noshow, entered-in-error, checked-in or waitlist. |
| `service-type` | query | no | A token: code, or system\|code, e.g. http://loinc.org\|8867-4. |
| `location` | query | no | A location, e.g. Location/45. |
| `identifier` | query | no | An identifier, as system\|value or value. |

### `fhir_search_practitioners`

`GET /Practitioner` · reads

Searches practitioners by name or identifier, e.g. an NPI.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `identifier` | query | no | An identifier, e.g. http://hl7.org/fhir/sid/us-npi\|1234567893. |
| `name` | query | no | Text matched against any part of the name. |
| `family` | query | no | The family name, matched from its start. |
| `given` | query | no | A given name, matched from its start. |
| `active` | query | no | true or false. |

### `fhir_get_practitioner`

`GET /Practitioner/{id}` · reads

Returns one practitioner: names, identifiers such as the NPI, qualifications and contact details.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Practitioner's logical ID, as a search returns it in entry[].resource.id. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: The server's FHIR R4 base URL and a backend (system) client from the EHR's developer program, registered with read scopes for these resources; the host signs in with the client's ID and secret. Epic, Oracle Health (Cerner), athenahealth and MEDITECH each issue their own.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://fhir.example-hospital.org/oauth2/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `FHIR_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `system/Patient.read system/Encounter.read system/Observation.read system/Condition.read system/MedicationRequest.read system/AllergyIntolerance.read system/Appointment.read system/Practitioner.read`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `fhir_search_patients` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/fhir/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"fhir_search_patients","arguments":{"family":"smith","gender":"female","birthdate":"ge1950"}}}'
```

The server makes `GET /Patient` on HL7 FHIR R4 with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<HL7 FHIR R4's JSON answer, as text>"
      }
    ]
  }
}
```

Recorded answer: a FHIR Bundle of 20 Patient entries from the public HAPI FHIR R4 test server, in the live read of 2026-12-26 recorded below.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The FHIR base URL** of the server, the address that `/metadata` and `/Patient` hang off, e.g. `https://fhir.example-hospital.org/r4`. Each EHR publishes its own per-organization base; the customer's EHR team or the vendor's endpoint directory gives it.
- **A backend (system-level) client** registered in the EHR vendor's developer program and approved by the customer's organization, with read access to Patient, Encounter, Observation, Condition, MedicationRequest, AllergyIntolerance, Appointment and Practitioner. The client ID, the secret (or key, see below) and the token endpoint come from that registration; the token endpoint is also advertised in the server's CapabilityStatement (`get_capability_statement`) and at `{base}/.well-known/smart-configuration`.
- **The scope** prefilled is SMART v1 syntax, `system/Patient.read …`. A server on SMART v2 syntax wants `system/Patient.rs` and so on; the customer edits the scope to match what the server advertises in `scopes_supported` in its smart-configuration.
- This is how Epic, Oracle Health (Cerner), athenahealth and MEDITECH are reached: each serves FHIR R4 at a per-customer base URL. Each vendor's registration steps differ and were not read for this definition.

## How sign-in works

- The definition uses the host's OAuth `client_credentials` grant with the client ID and secret sent by HTTP Basic to the token URL the customer enters, and the bearer token on every call.
- **SMART Backend Services, the HL7 profile for system-to-system FHIR access, does not use a client secret.** The client signs a one-time JWT with its private key and sends it as `client_assertion` with `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, `grant_type=client_credentials` and `scope`. Source: https://hl7.org/fhir/smart-app-launch/backend-services.html . A server that implements only that profile (Epic's backend services are an example the coordinator named; not checked here) will refuse a client secret. See "Host support needed".
- Honest fallback where the host cannot sign: a bearer token obtained outside the host, sent as a fixed header (`{"header": "Authorization: Bearer "}`); it expires (commonly within an hour) and must be replaced by hand.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **HL7 FHIR R4** tile.
2. Enter the address, of the shape `https://fhir.example-hospital.org/r4` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "fhir",
    "baseUrl": "https://fhir.example-hospital.org/r4",
    "tokenUrl": "https://fhir.example-hospital.org/oauth2/token",
    "clientId": "…",
    "clientSecret": "${FHIR_SECRET}"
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

## Connect HL7 FHIR R4 to Claude, ChatGPT, Gemini, Copilot and Grok

Once HL7 FHIR R4's tools are in a deployed server (here named `fhir`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/fhir/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `fhir_get_capability_statement` and so on, only those in the toolsets the key reaches.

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

### How to connect HL7 FHIR R4 to Claude

#### Claude Code

```bash
claude mcp add --transport http fhir https://ontology.school.edu/<platform>/fhir/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"fhir": {"type": "http", "url": "https://ontology.school.edu/<platform>/fhir/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `HL7 FHIR R4` and the URL `https://ontology.school.edu/<platform>/fhir/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "fhir": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/fhir/mcp",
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
      "content": "Which tools do you have from HL7 FHIR R4?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/fhir/mcp",
      "name": "fhir",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "fhir"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect HL7 FHIR R4 to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect HL7 FHIR R4 today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from HL7 FHIR R4?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "fhir",
      "server_url": "https://ontology.school.edu/<platform>/fhir/mcp",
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
[mcp_servers.fhir]
url = "https://ontology.school.edu/<platform>/fhir/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect HL7 FHIR R4 to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "fhir": {
      "httpUrl": "https://ontology.school.edu/<platform>/fhir/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" fhir https://ontology.school.edu/<platform>/fhir/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from HL7 FHIR R4?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "fhir",
      "url": "https://ontology.school.edu/<platform>/fhir/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting HL7 FHIR R4 that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect HL7 FHIR R4 to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "fhir": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/fhir/mcp",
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
copilot mcp add --transport http fhir https://ontology.school.edu/<platform>/fhir/mcp \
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
    "fhir": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/fhir/mcp",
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
    "fhir": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/fhir/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `HL7 FHIR R4`, a description and the URL `https://ontology.school.edu/<platform>/fhir/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect HL7 FHIR R4 to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from HL7 FHIR R4?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/fhir/mcp",
      "server_label": "fhir",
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
    server_url="https://ontology.school.edu/<platform>/fhir/mcp",
    server_label="fhir",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http fhir https://ontology.school.edu/<platform>/fhir/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.fhir]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting HL7 FHIR R4 that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect HL7 FHIR R4 to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "fhir": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/fhir/mcp",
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
    "fhir": {
      "url": "https://ontology.school.edu/<platform>/fhir/mcp",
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

- **Searches return a Bundle.** Matches are in `entry[].resource`; `total` may be absent (HAPI omitted it on larger searches). The next page is a full URL in `link[relation=next]` (on HAPI, `…?_getpages=…`), which no tool here can follow; see "Host support needed".
- **No `_`-prefixed parameters.** FHIR's common parameters `_id`, `_count`, `_lastUpdated`, `_sort`, `_include`, `_revinclude`, `_elements` and `_format` start with an underscore, which the host's parameter-name rule (`^\$?[A-Za-z]…`) rejects, so no tool takes them. Without `_count` the server's default page size applies (HAPI: 20).
- **No `$everything`.** `Patient/{id}/$everything` would return a patient's whole record, but `$` is not allowed in a path segment by the host.
- **Reference parameters** (`patient`, `practitioner`, `encounter`) take an ID (`123`) or `Patient/123`; token parameters take `system|code`; date parameters take prefixes such as `ge`, `le`, `gt`, `lt`. Source: https://hl7.org/fhir/R4/search.html
- **Format.** HAPI answered `application/fhir+json` to a request with `Accept: */*`. Some servers default to XML when no FHIR JSON type is asked for; so the definition sends `Accept: application/fhir+json` itself, as a fixed header on every tool. Oracle Health's open sandbox answers 406 without a JSON Accept type and 200 with this one (see `oracle-health`).
- **Server-specific support.** Not every server supports every standard search parameter; `get_capability_statement` lists which ones each resource takes on that server.

## What was verified and how

- **No vendor OpenAPI document.** HL7 publishes the R4 search parameters as a machine-readable bundle, https://hl7.org/fhir/R4/search-parameters.json . Every query parameter in the definition was checked present there for its resource. Value sets in the notes (statuses, intents, categories, criticality) are R4's.
- `node scripts/library.mjs fhir --check` passes.
- **Live reads, no credentials, against the public HAPI FHIR R4 test server https://hapi.fhir.org/baseR4, 2026-12-26 — 15 of 15 tools returned data:**
  - `get_capability_statement`: `GET /metadata` answered a CapabilityStatement.
  - `search_patients`: `GET /Patient?family=smith&gender=female&birthdate=ge1950` answered a Bundle of 20; `identifier=P10001` answered 2.
  - `get_patient`: `GET /Patient/38032` answered 200.
  - `search_encounters`: `GET /Encounter?patient=15045` answered 1.
  - `get_encounter`: `GET /Encounter/15049` answered 200.
  - `search_observations`: `GET /Observation?patient=nhanes-112200&category=vital-signs` answered 10; `code=http://loinc.org|8867-4&value-quantity=gt100` answered 20.
  - `get_observation`: `GET /Observation/nhanes-112200-8867-4` answered 200.
  - `search_conditions`: `GET /Condition?patient=14766&clinical-status=active` answered 2.
  - `get_condition`: `GET /Condition/14785` answered 200.
  - `search_medication_requests`: `GET /MedicationRequest?patient=15121` answered 15.
  - `get_medication_request`: `GET /MedicationRequest/15129` answered 200.
  - `search_allergy_intolerances`: `GET /AllergyIntolerance?patient=15948` answered 1; `criticality=high` answered 20.
  - `search_appointments`: `GET /Appointment?date=ge2020-01-01` answered 20.
  - `search_practitioners`: `GET /Practitioner?identifier=http://hl7.org/fhir/sid/us-npi|1234567893` answered 12.
  - `get_practitioner`: `GET /Practitioner/38079` answered 200.
  - Unknown IDs answer 404 with an OperationOutcome (`Patient/15945`).

## Not verified

- No call with a token, and no call to any EHR vendor's server (Epic, Oracle Health, athenahealth, MEDITECH). Which of them accept a client secret for backend access, and their registration steps, were not checked.
- Whether each EHR supports each search parameter in the definition.
- Parameters not exercised live: `name`, `given`, `address-postalcode`, `phone`, `email`, `active`, `general-practitioner`, Encounter `date`, `class`, `type`, `practitioner`, `location`, `service-provider`; Observation `date`, `status`, `encounter`, `performer`; Condition `verification-status`, `category`, `code`, `onset-date`, `recorded-date`, `encounter`; MedicationRequest `status`, `intent`, `code`, `authoredon`, `encounter`, `requester`; AllergyIntolerance `clinical-status`, `verification-status`, `type`, `category`, `code`, `date`; Appointment `patient`, `practitioner`, `actor`, `status`, `service-type`, `location`, `identifier`; Practitioner `name`, `given`, `active`.

## Free test access

- Public, no account: https://hapi.fhir.org/baseR4 (HAPI FHIR R4; test data only, anyone can write to it).
- Vendor sandboxes (Epic on FHIR, Oracle Health code console, athenahealth developer portal) need sign-up; their URLs and terms were not checked.

## Host support needed

1. **SMART Backend Services sign-in:** a `client_credentials` grant whose client authenticates with a private-key-signed JWT (`client_assertion`; the SMART asymmetric profile, https://hl7.org/fhir/smart-app-launch/client-confidential-asymmetric.html, requires clients to support both RS384 and ES384) instead of a secret, with the key held by the host. Without it, only servers that accept a client secret work, or a hand-pasted bearer token.
2. **Query names starting with `_`** (`_count`, `_id`, `_lastUpdated`, `_sort`, `_include`, `_revinclude`, `_elements`), in the parameter-name rule and in `fixed`.
3. **`$` in a path segment**, for operations such as `Patient/{id}/$everything` and `Observation/$lastn`.
4. **Following a Bundle's `next` link** (a full URL on the same host), or a tool that takes one.
