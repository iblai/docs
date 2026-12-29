# How to connect Oracle Health Millennium to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/oracle-health.md`](https://github.com/iblai/ontology/blob/main/docs/systems/oracle-health.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/oracle-health.png" alt="Oracle Health Millennium logo" width="56" height="56">

ibl.ai/ontology serves Oracle Health Millennium as 16 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Oracle Health Millennium with the credentials you gave the server, which stay on it.

**How it was checked:** Live, every tool: every tool was called against a live system and answered. Details under [What was verified and how](#what-was-verified-and-how).

![The Oracle Health Millennium tile picked under Systems, beside the HTTP API form it fills: name `oracle-health`, a base URL of the shape `https://fhir-ehr-code.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/oracle-health.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_capability_statement` | `GET /metadata` | Returns the server's CapabilityStatement: the resources and interactions it serves, the search parameters each takes and its OAuth endpoints. |
| `search_patients` | `GET /Patient` | Searches patients by identifier (e.g. MRN), name, birth date, gender, postal code, phone or email; returns a Bundle of Patient resources. More than 1000 matches answers 422. |
| `search_encounters` | `GET /Encounter` | Searches a patient's encounters by date or status; returns a Bundle of Encounter resources. |
| `get_encounter` | `GET /Encounter/{ID}` | Returns one encounter: class, type, status, period, participants, reasons, diagnoses and location. |
| `search_observations` | `GET /Observation` | Searches a patient's observations, such as vital signs, labs and social history, by category, code and date. |
| `get_observation` | `GET /Observation/{ID}` | Returns one observation: code, value, units, reference range, interpretation and effective time. |
| `search_conditions` | `GET /Condition` | Searches a patient's conditions (problems, diagnoses, health concerns) by clinical status, category or encounter. |
| `search_medication_requests` | `GET /MedicationRequest` | Searches a patient's medication orders and prescriptions by status or intent. |
| `search_allergy_intolerances` | `GET /AllergyIntolerance` | Searches a patient's allergies and intolerances, optionally by clinical status. |
| `search_appointments` | `GET /Appointment` | Searches appointments by patient, practitioner or location within a date range, or by status. |
| `search_immunizations` | `GET /Immunization` | Searches a patient's immunization records by date or target disease. |
| `search_procedures` | `GET /Procedure` | Searches a patient's procedures, optionally by date. |
| `search_diagnostic_reports` | `GET /DiagnosticReport` | Searches a patient's diagnostic reports (labs, radiology, pathology) by category, code, date or encounter. |
| `search_document_references` | `GET /DocumentReference` | Searches a patient's documents, such as clinical notes, by category, type, date, period or encounter; each entry links to its content. |
| `get_practitioner` | `GET /Practitioner/{id}` | Returns one practitioner: names, identifiers such as the NPI, and contact details. |
| `get_patient` | `GET /Patient/{id}` | Returns one patient: names, identifiers, birth date, gender, addresses, contacts and links to merged records. |

In a deployment each tool's name starts with the system's, e.g. `oracle_health_get_capability_statement`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `oracle_health_get_capability_statement`

`GET /metadata` · reads

Returns the server's CapabilityStatement: the resources and interactions it serves, the search parameters each takes and its OAuth endpoints.

Sent on every call: `Accept: application/fhir+json`.

It takes no parameters.

### `oracle_health_search_patients`

`GET /Patient` · reads

Searches patients by identifier (e.g. MRN), name, birth date, gender, postal code, phone or email; returns a Bundle of Patient resources. More than 1000 matches answers 422.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `identifier` | query | no | 
A patient identifier.
 <ul> <li>May be provided once with a single value.</li> <li>Requires a code, but the system is optional. If the system is not provided, the search is performed across all systems supported by the Patient resource.</li> <li>Searches against the specific system, if it is p |
| `family` | query | no | 
The start of the family name of the patient. May be provided once with a single value.
 
The <code>:exact</code> modifier is supported and searches for current names based on the name's <code>period</code>.
 
Example: <code>family=Smith</code>
 |
| `given` | query | no | 
The start of the given name of the patient. May be provided once with a single value.
 
The <code>:exact</code> modifier is supported and searches for current names based on the name's <code>period</code>.
 
Searching by the given name requires the <code>family</code> parameter.
 
 |
| `name` | query | no | 
The start of the given name or the family name of the patient. May be provided once with a single value.
 
The <code>:exact</code> modifier is supported and searches for current names based on the name's <code>period</code>.
 
Example: <code>name=Riley</code>
 |
| `birthdate` | query | no | 
The patient's date of birth.
 <ul> <li>May be provided once using one of the following prefixes to imply a date range: <code>ge</code>, <code>le</code>, <code>gt</code>, <code>lt</code>, or <code>eq</code>.</li> <li>May be provided twice to indicate a date range and must contain one prefix eac |
| `gender` | query | no | 
The patient's gender. May be provided once with a single value.
 |
| `address-postalcode` | query | no | 
The postal code in the address details of the patient. May be provided once with a single value.
 
Example: <code>address-postalcode=12345</code>
 |
| `phone` | query | no | 
The patient's phone number. May be provided once with a single value.
 
Example: <code>phone=1234567891</code>
 |
| `email` | query | no | 
The patient's email. May be provided once with a single value.
 
Example: <code>email=example@example.com</code>
 |

### `oracle_health_search_encounters`

`GET /Encounter` · reads

Searches a patient's encounters by date or status; returns a Bundle of Encounter resources.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient present at the encounter. <ul> <li>This parameter is required if <code>subject</code>, <code>account</code>, <code>_id</code>, or <code>identifier</code> is not used.</li> <li><code>_count</code> and <code>status</code> must be provided with this parameter.</li> </ul> Example: <code>1234 |
| `date` | query | no | The date and time range that the encounter falls within. <ul> <li>Must be prefixed by <code>ge</code>, <code>gt</code>, <code>le</code>, or <code>lt</code>.</li> <li>May be provided: <ul> <li>Once with an appropriate prefix representing the earliest date and time or latest date and time. Examples: < |
| `status` | query | no | token: The status of the encounter. Valid statuses are <code>planned</code>, <code>in-progress</code>, <code>finished</code>, and <code>cancelled</code>.
 Example: <code>planned</code> |
| `identifier` | query | no | An encounter's identifier. <ul> <li>This parameter is required if <code>patient</code>, <code>subject</code>, <code>account</code>, or <code>_id</code> is not used.</li> <li>Code details are required. System is optional. If a system is not provided, the search is performed across all systems support |
| `account` | query | no | <ul> <li>The account associated with the encounters. This parameter is required if <code>patient</code>, <code>subject</code>, <code>_id</code>, or <code>identifier</code> is not used.</li> <li>The <code>account</code> query parameter is only supported for provider and system personas and is not ava |

### `oracle_health_get_encounter`

`GET /Encounter/{ID}` · reads

Returns one encounter: class, type, status, period, participants, reasons, diagnoses and location.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The logical resource ID. |

### `oracle_health_search_observations`

`GET /Observation` · reads

Searches a patient's observations, such as vital signs, labs and social history, by category, code and date.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The subject (patient) that the observation is about. This parameter is required if <code>_id</code> or <code>subject</code> is not used.
 Example: <code>patient=12345</code> |
| `category` | query | no | The category of observations.
 When included through the search parameter or a granular scope, the <code>code</code> parameter is ignored. 
 Example: <code>category=laboratory</code> |
| `code` | query | no | The code or component-code of the observation type. <ul> <li>May be a list of comma-separated values.</li> <li>Searches only <code>Observation.code</code>. For example, when fetching blood pressures, the resource is only returned when the search is based on <code>85354-9 (Systolic and Diastolic BP)< |
| `date` | query | no | The date range into which the observation falls. <ul> <li>May be provided up to two times, and must use the <code>eq</code>, <code>ge</code>, <code>gt</code>, <code>le</code>, or <code>lt</code> prefixes.</li> <li>When a value is provided without a prefix, an implied <code>eq</code> prefix is used.< |

### `oracle_health_get_observation`

`GET /Observation/{ID}` · reads

Returns one observation: code, value, units, reference range, interpretation and effective time.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ID` | path | yes | The logical resource ID. |

### `oracle_health_search_conditions`

`GET /Condition` · reads

Searches a patient's conditions (problems, diagnoses, health concerns) by clinical status, category or encounter.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | Who the condition is for. This parameter is required if <code>_id</code> or <code>subject</code> is not used.
Example: <code>12345</code> |
| `clinical-status` | query | no | The clinical status of the condition. 
Example: <code>active</code>, <code>inactive</code>, <code>resolved</code> |
| `category` | query | no | The category of the condition. Currently, the <code>problem-list-item</code>, <code>encounter-diagnosis</code>, <code>health-concern</code>, and <code>sdoh</code> categories are supported.
Example: <code>problem-list-item</code>, <code>encounter-diagnosis</code>, <code>health-concern</code>, <cod |
| `encounter` | query | no | The encounter IDs for the patient. Encounter-diagnosis conditions that match the encounter IDs and all problem-list-item conditions of the patient are returned. 
Example: <code>encounter=97733489</code> |

### `oracle_health_search_medication_requests`

`GET /MedicationRequest` · reads

Searches a patient's medication orders and prescriptions by status or intent.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The specific patient to return medication requests for. This parameter is required if the <code>_id</code> parameter is not used.
 Example:<code>patient=5678</code> |
| `status` | query | no | The status of the medication. May be a list separated by commas.
 Example: <code>status=active,completed</code> |
| `intent` | query | no | Whether the medication is an authorization or a medication reported by a patient.
 Example: <code>intent=order,plan</code> |

### `oracle_health_search_allergy_intolerances`

`GET /AllergyIntolerance` · reads

Searches a patient's allergies and intolerances, optionally by clinical status.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | Who the sensitivity is for. This parameter is required if the <code>_id</code> parameter is not used. 
Example: <code>patient=12345</code> |
| `clinical-status` | query | no | The clinical status of the allergy or intolerance. 
Example: <code>active</code>, <code>inactive</code>, <code>resolved</code> |

### `oracle_health_search_appointments`

`GET /Appointment` · reads

Searches appointments by patient, practitioner or location within a date range, or by status.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | 
The logical resource ID of the patient associated with the appointment. This parameter is required if the <code>_id</code>, <code>practitioner</code>, and <code>location</code> parameters are not used.
 
Example: <code>patient=12724066</code>
 |
| `practitioner` | query | no | 
The logical resource ID of the practitioner associated with the appointment. This parameter is required if the <code>_id</code>, <code>patient</code>, and <code>location</code> parameters are not used.
 
Example: <code>practitioner=593923</code>
 |
| `location` | query | no | 
The logical resource ID of the location associated with the appointment. This parameter is required if the <code>_id</code>, <code>patient</code>, and <code>practitioner</code> parameters are not used.
 
Example: <code>location=21304876</code>
 |
| `date` | query | no | 
The appointment start date and time with offset. This parameter or <code>-date-or-req-period</code> is required if the <code>patient</code>, <code>practitioner</code>, or <code>location</code> parameters are used.
 
This parameter returns appointments with a status other than <code>proposed< |
| `status` | query | no | 
The status of the appointment. See the AppointmentStatus definition for more details.
 
Example: <code>status=arrived</code>
 |

### `oracle_health_search_immunizations`

`GET /Immunization` · reads

Searches a patient's immunization records by date or target disease.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The patient for the vaccination record. <ul> <li>This parameter is required if the <code>_id</code> parameter is not used.</li> <li>May be provided with only a single reference. A comma-separated list is not supported.</li> </ul> Example: <code>12345</code> |
| `date` | query | no | The date range for the immunization administration or administrations. <ul> <li>For a single <code>date</code> occurrence:</li> <ul> <li>Must be provided with the <code>le</code> or <code>ge</code> prefix to search for vaccination record administrations earlier or later than the given date.</li> <li |
| `target-disease` | query | no | The target disease that the dose is being administered against. Searching by Millennium proprietary codes is not supported.
 Example: <pre><code>http://hl7.org/fhir/sid/cvx\|213</code></pre> |

### `oracle_health_search_procedures`

`GET /Procedure` · reads

Searches a patient's procedures, optionally by date.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | Who the procedure is for. This parameter is required if <code>_id</code> or <code>subject</code> is not used.
 Example: <code>12345</code> |
| `date` | query | no | The date range that the procedure's <code>performedPeriod</code> or <code>performedDateTime</code> falls within.
 <ul> <li>May be provided once with a prefix and time component to imply a date range.
 Example: <code>date=gt2015-09-24T00:00:00.000Z</code></li> <li>May otherwise be provided twic |

### `oracle_health_search_diagnostic_reports`

`GET /DiagnosticReport` · reads

Searches a patient's diagnostic reports (labs, radiology, pathology) by category, code, date or encounter.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The subject of the report if a patient. This parameter is required if the <code>_id</code> parameter is not used.
 Example: <code>patient=67890</code> |
| `category` | query | no | The diagnostic discipline or department that created the report.
 Example: <pre><code>category=http://terminology.hl7.org/CodeSystem/v2-0074\|LAB</code></pre> or <pre><code>category=http://loinc.org\|LP29684-5</code></pre> |
| `code` | query | no | The specific code for describing the report.
 Example: <pre><code>code=http://loinc.org\|24323-8</code></pre> |
| `date` | query | no | The date range that the diagnostic report falls within (effectiveDateTime). <ul> <li>May provide one or two dates and times.</li> <li>For a single <code>date</code> occurrence:</li> <ul> <li>May be provided with a prefix to imply a date range or without a prefix to search for reports last updated at |
| `encounter` | query | no | The encounter when the order was made. <ul> <li>Must represent an Encounter resource.</li> <li>Patient-level documents are filtered out from responses when the encounter ID is zero or blank.</li> <li>May include a single value or comma-separated list of references. Example: <code>encounter=12345,678 |

### `oracle_health_search_document_references`

`GET /DocumentReference` · reads

Searches a patient's documents, such as clinical notes, by category, type, date, period or encounter; each entry links to its content.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `patient` | query | no | The specific patient to return documents for. This parameter is required if the <code>_id</code> parameter is not used.
 Example: <code>12345</code> |
| `category` | query | no | The categorization of the document.
 Example: <pre><code>http://loinc.org\|11488-4</code></pre> |
| `type` | query | no | The type of document. May be a list separated by commas.
 Example: <pre><code>http://loinc.org\|11488-4</code></pre> |
| `date` | query | no | When this document reference was created. <ul> <li>For a single <code>date</code> occurrence:</li> <ul> <li>May be provided with a prefix to imply a date range or without a prefix to search for documents last updated at a specific date and time.</li> <li>The <code>time</code> component is optional.< |
| `period` | query | no | The time of service that is being documented. <ul> <li>Must be provided twice, once with the <code>ge</code> prefix, and once with the <code>lt</code> prefix.</li> <li>Date precision must be consistent.</li> <li>The <code>period</code> parameter may not be provided at the same time as either of the  |
| `encounter` | query | no | The encounters in which the document was created. <ul> <li>Patient-level documents are filtered out from responses when the encounter ID is blank.</li> <li>May be provided with a single reference or a comma-separated list of references. Example: <code>encounter=1234</code> or <code>encounter=1234,56 |

### `oracle_health_get_practitioner`

`GET /Practitioner/{id}` · reads

Returns one practitioner: names, identifiers such as the NPI, and contact details.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | 
The logical resource ID.
 |

### `oracle_health_get_patient`

`GET /Patient/{id}` · reads

Returns one patient: names, identifiers, birth date, gender, addresses, contacts and links to merged records.

Sent on every call: `Accept: application/fhir+json`.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | path | yes | The Patient's ID, as a search returns it in entry[].resource.id, e.g. 12724067. |

## How does the server sign in?

OAuth 2.0 client credentials; token address `the customer's own`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: The organization's Millennium FHIR R4 base URL (ending /r4/<tenant ID>) and its token URL (the token entry of the CapabilityStatement's oauth-uris, e.g. https://authorization.cerner.com/tenants/<tenant ID>/protocols/oauth2/profiles/smart-v1/token), with a system account's client ID and secret from Cerner Central System Account Management, created when the app is registered in Oracle Health's code Console and granted system read scopes by the organization.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Client credentials**.
- **Token URL**: the customer's own, of the shape `https://authorization.cerner.com/tenants/ec2458f2-1e24-41c8-b71b-0e701af7583d/protocols/oauth2/profiles/smart-v1/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `ORACLE_HEALTH_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**, filled with `system/Patient.read system/Encounter.read system/Observation.read system/Condition.read system/MedicationRequest.read system/AllergyIntolerance.read system/Appointment.read system/Immunization.read system/Procedure.read system/DiagnosticReport.read system/DocumentReference.read system/Practitioner.read`.
- **Refresh Token (optional)**: left empty for this sign-in.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `oracle_health_search_observations` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/oracle-health/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"oracle_health_search_observations","arguments":{"patient":"12724067","category":"vital-signs"}}}'
```

The server makes `GET /Observation` on Oracle Health Millennium with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Oracle Health Millennium's JSON answer, as text>"
      }
    ]
  }
}
```

Recorded answer: a FHIR Bundle of Observation entries from Oracle's open sandbox, called through the console's gateway (`tools/call`) on 2026-12-26.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **The organization's Millennium FHIR R4 base URL**, ending `/r4/<tenant ID>`. Oracle's documented examples use the tenant `ec2458f2-1e24-41c8-b71b-0e701af7583d` on `https://fhir-open.cerner.com` (open, no auth) and `https://fhir-ehr-code.cerner.com` (secured sandbox). The production host for an organization comes from the organization; it was not taken from an Oracle page.
- **The token URL**, the `token` entry of the `oauth-uris` extension in `{base}/metadata`. Oracle's example is `https://authorization.cerner.com/tenants/<tenant ID>/protocols/oauth2/profiles/smart-v1/token`; the secured sandbox's metadata advertises `https://authorization.cerner.com/tenants/ec2458f2-…/hosts/fhir-ehr-code.cerner.com/protocols/oauth2/profiles/smart-v1/token`.
- **A system account's client ID and secret.** Oracle: "Confidential client applications are issued customer secrets, which are managed through Cerner Central system accounts. This system account is automatically generated and available in Cerner Central after you register your application in code Console." The organization must grant the app's system scopes.
- Source: Oracle Health Millennium Platform Authorization Framework, https://docs.oracle.com/en/industries/health/millennium-platform-apis/millennium-authorization-framework/ (redirects to https://wiki.cerner.com/display/APIDoc/Oracle+Health+Millennium+Platform+Authorization+Framework ), sections "Registering a System Account" and "Requesting Authorization on Behalf of a System".

## How sign-in works

- OAuth 2.0 client credentials with the system account's ID and secret in a **Basic** header, which the host supports (`grant: client_credentials, clientAuth: basic`). Oracle's example: `POST /tenants/<tenant>/protocols/oauth2/profiles/smart-v1/token` on `authorization.cerner.com`, `Authorization: Basic base64(id:secret)`, body `grant_type=client_credentials&scope=system%2FObservation.read%20system%2FPatient.read`.
- The prefilled scope is SMART v1 `system/<Resource>.read` for the twelve resources the tools read. Oracle's R4 overview says both SMART v1 and v2 scopes are supported; a customer on v2 edits the scope to `system/Patient.rs` and so on.
- Oracle also offers JWT client authentication ("the appropriate mode of authentication for Bulk Data Access"), which the host does not need here.
- System access "is only supported on resources where explicitly indicated". Each operation used here says "This operation supports the following authorization types: Provider Patient System" (or "Patient Provider System") on its page, checked for Patient search and read, Encounter, Observation, Condition, Procedure, Appointment (HTML pages) and for MedicationRequest, AllergyIntolerance, Immunization, DiagnosticReport, DocumentReference and Practitioner (in the swagger descriptions).

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Oracle Health Millennium** tile.
2. Enter the address, of the shape `https://fhir-ehr-code.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "oracle-health",
    "baseUrl": "https://fhir-ehr-code.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d",
    "tokenUrl": "https://authorization.cerner.com/tenants/ec2458f2-1e24-41c8-b71b-0e701af7583d/protocols/oauth2/profiles/smart-v1/token",
    "clientId": "…",
    "clientSecret": "${ORACLE_HEALTH_SECRET}"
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

## Connect Oracle Health Millennium to Claude, ChatGPT, Gemini, Copilot and Grok

Once Oracle Health Millennium's tools are in a deployed server (here named `oracle-health`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/oracle-health/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `oracle_health_get_capability_statement` and so on, only those in the toolsets the key reaches.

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

### How to connect Oracle Health Millennium to Claude

#### Claude Code

```bash
claude mcp add --transport http oracle-health https://ontology.school.edu/<platform>/oracle-health/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"oracle-health": {"type": "http", "url": "https://ontology.school.edu/<platform>/oracle-health/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Oracle Health Millennium` and the URL `https://ontology.school.edu/<platform>/oracle-health/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "oracle-health": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/oracle-health/mcp",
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
      "content": "Which tools do you have from Oracle Health Millennium?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
      "name": "oracle-health",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "oracle-health"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Oracle Health Millennium to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Oracle Health Millennium today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Oracle Health Millennium?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "oracle_health",
      "server_url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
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
[mcp_servers.oracle_health]
url = "https://ontology.school.edu/<platform>/oracle-health/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Oracle Health Millennium to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "oracle-health": {
      "httpUrl": "https://ontology.school.edu/<platform>/oracle-health/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" oracle-health https://ontology.school.edu/<platform>/oracle-health/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Oracle Health Millennium?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "oracle_health",
      "url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Oracle Health Millennium that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Oracle Health Millennium to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "oracle-health": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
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
copilot mcp add --transport http oracle-health https://ontology.school.edu/<platform>/oracle-health/mcp \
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
    "oracle-health": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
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
    "oracle-health": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Oracle Health Millennium`, a description and the URL `https://ontology.school.edu/<platform>/oracle-health/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Oracle Health Millennium to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Oracle Health Millennium?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
      "server_label": "oracle_health",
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
    server_url="https://ontology.school.edu/<platform>/oracle-health/mcp",
    server_label="oracle_health",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http oracle-health https://ontology.school.edu/<platform>/oracle-health/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.oracle_health]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Oracle Health Millennium that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Oracle Health Millennium to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "oracle-health": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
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
    "oracle-health": {
      "url": "https://ontology.school.edu/<platform>/oracle-health/mcp",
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

- **An Accept header is required.** The open sandbox answered **406** to `GET /Patient/12724067` with no Accept header and with `Accept: */*`; it answered 200 to `application/fhir+json`, `application/json` and `application/json, */*`, and to `?_format=json`. Oracle's R4 overview says a media type other than JSON returns 406. Every live call below sent `Accept: application/fhir+json`. The definition therefore sends `Accept: application/fhir+json` itself, as a fixed header on every tool.
- **Oracle's own document has a typo**: get-patient is written `GET /Patient{ID}` (no slash) in the swagger. `get_patient` is hand-written as `/Patient/{id}`, which answered 200.
- **Required combinations.** Most searches need `patient` (or `_id`, which the host cannot pass). Appointment needs `patient`, `practitioner` or `location`, and with them a `date` **with a time**: `date=ge2020-01-01` answered 400 "date: must have a time"; `date=ge2020-01-01T00:00:00Z&date=lt2021-01-01T00:00:00Z` answered 200. Patient search returns 422 when more than 1000 patients match; `given` requires `family`.
- **Slow, unpaged searches.** `Condition?patient=12724067` timed out with 504 twice; adding `clinical-status=active` answered 200 (389 entries). `Immunization?patient=12724067` took 45 s and returned 2,057 entries in one Bundle; one earlier attempt returned 504. Narrow searches by status, category or date.
- **No `_`-prefixed parameters** (`_id`, `_count`, `_lastUpdated`, `_revinclude`) and no following `next` links (Oracle's links carry `pageContext=…&direction=NEXT`), as for `fhir`.
- **IDs** are numeric strings (`12724067`), some prefixed (`VS-209160486`, `M206099108`, Condition `d…`/`p…`).
- **How it relates to `fhir`:** same FHIR R4 paths and the same client-credentials-with-Basic sign-in; this definition restricts parameters to those Oracle documents per operation (Oracle supports far fewer than the full R4 set) and carries Oracle's own parameter notes.

## What was verified and how

- **Through the console's own path, 2026-12-26:** `lib/library/live.e2e.test.ts` with `LIVE_SYSTEM=oracle-health LIVE_OPEN=1` saved the definition against the open sandbox with no sign-in, deployed a server and called 13 of the 16 tools through the gateway (`get_capability_statement`, `search_patients`, `get_patient`, and the searches for encounters, observations, conditions, medication requests, allergies, immunizations, procedures, diagnostic reports and document references). Each answered 2xx with JSON, with the fixed `Accept` header the definition sends. `search_procedures` without a date timed out at the runtime's limit and answered once `date=ge2024-01-01` was added. Not called through the gateway: `get_encounter`, `get_observation`, `get_practitioner`, `search_appointments` (curl only, below).

- **Source document:** Oracle's own Swagger 2 document, https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/swagger.json (info.version 2026.04.23, 89 paths), linked from the reference pages at https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/ . Fifteen tools are picked from it; `get_patient` is hand-written because of the typo above and checked against https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/op-patientid-get.html .
- The open sandbox address is confirmed by Oracle's R4 overview, https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/r4_overview.html (`curl -i -H "Accept: application/fhir+json" https://fhir-open.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d/metadata`).
- `node scripts/library.mjs oracle-health --check` passes (16 endpoints).
- **Live reads against the open sandbox, no credentials, `Accept: application/fhir+json`, 2026-12-26 — 16 of 16 tools returned data:**
  - `get_capability_statement`: `GET /metadata` answered a CapabilityStatement (FHIR 4.0.1).
  - `search_patients`: `family=smart&given=joe` answered 10 Patients.
  - `get_patient`: `Patient/12724067` answered 200.
  - `search_encounters`: `patient=12724067` answered 10.
  - `get_encounter`: `Encounter/97959225` answered 200 (participants include `Practitioner/12732062`).
  - `search_observations`: `patient=12724067&category=vital-signs` answered 50.
  - `get_observation`: `Observation/VS-209160486` answered 200.
  - `search_conditions`: `patient=12724067&clinical-status=active` answered 389 (without the status: 504).
  - `search_medication_requests`: `patient=12724067` answered 25; with `status=active`, 25.
  - `search_allergy_intolerances`: `patient=12724067` answered 84.
  - `search_appointments`: see "Example call".
  - `search_immunizations`: `patient=12724067` answered 2,057 (45 s; one attempt 504).
  - `search_procedures`: `patient=12724067` answered 1,020.
  - `search_diagnostic_reports`: `patient=12724067` answered 10.
  - `search_document_references`: `patient=12724067` answered 10.
  - `get_practitioner`: `Practitioner/12732062` answered 200 (`PWCrisp, PCP`).
- The secured sandbox answered **401** to `GET https://fhir-ehr-code.cerner.com/r4/ec2458f2-…/Patient/12724067` without a token, and its `/metadata` advertised the token URL above.

## Not verified

- No system-account token was obtained; the secured endpoint and the client-credentials request were not exercised. Only the open (read-only, no-auth) sandbox returned data.
- The tools through the console's gateway against the secured sandbox (the live reads above were made with curl, sending the same Accept header the definition sends).
- Parameters not exercised live: Patient `identifier`, `name`, `birthdate`, `gender`, `address-postalcode`, `phone`, `email`; Encounter `date`, `status`, `identifier`, `account`; Observation `code`, `date`; Condition `category`, `encounter`; MedicationRequest `intent`; Appointment `practitioner`, `location`, `status`; Immunization `date`, `target-disease`; Procedure `date`; DiagnosticReport `category`, `code`, `date`, `encounter`; DocumentReference `category`, `type`, `date`, `period`, `encounter`.
- The production FHIR host name for an organization.
- Whether the host can send one query parameter twice (a `ge`/`lt` date range); the gateway run sent single values only. An open-ended `Appointment?patient=12724067&date=ge2020-01-01T00:00:00Z` answered 504 (timed out) in the sandbox, so a closed range may be needed in practice.

## Free test access

- No account needed for reads: `https://fhir-open.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d` (Oracle's open sandbox, test data).
- Oracle's authorization page says a system account is generated in Cerner Central after registering an application in code Console; the secured sandbox is `https://fhir-ehr-code.cerner.com/r4/ec2458f2-1e24-41c8-b71b-0e701af7583d`. Registration terms were not read and no account was created.

## Host support needed

1. **Query names starting with `_`** (`_id`, `_count`, `_lastUpdated`) and **following a Bundle's `next` link**, as for `fhir`.

## Vendor documents the tools were cut from

- https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/swagger.json (version 2026.04.23)
