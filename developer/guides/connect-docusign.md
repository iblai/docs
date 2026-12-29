# How to connect DocuSign eSignature to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/docusign.md`](https://github.com/iblai/ontology/blob/main/docs/systems/docusign.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/docusign.png" alt="DocuSign eSignature logo" width="56" height="56">

ibl.ai/ontology serves DocuSign eSignature as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read DocuSign eSignature with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The DocuSign eSignature tile picked under Systems, beside the HTTP API form it fills: name `docusign`, a base URL of the shape `https://na3.docusign.net/restapi`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/docusign.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `list_envelopes` | `GET /v2.1/accounts/{accountId}/envelopes` | Lists envelopes whose status changed since from_date (required, ISO 8601); status narrows to e.g. sent,delivered,completed,declined,voided, and search_text is free text. |
| `get_envelope` | `GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}` | Returns one envelope: its status, subject, sender and the times it was sent, delivered and completed; include adds e.g. recipients,documents,custom_fields. |
| `list_recipients` | `GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/recipients` | Lists an envelope’s recipients and where each stands: sent, delivered, signed, declined, with times and any decline reason. |
| `list_documents` | `GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/documents` | Lists an envelope’s documents: their IDs, names and order. |
| `get_form_data` | `GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/form_data` | Returns the values recipients entered into an envelope’s fields. |
| `get_envelope_custom_fields` | `GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/custom_fields` | Returns an envelope’s custom fields: the sender’s own metadata, such as a contract or deal number. |
| `list_audit_events` | `GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/audit_events` | Lists an envelope’s history: who sent, viewed, signed or changed it, and when. |
| `list_templates` | `GET /v2.1/accounts/{accountId}/templates` | Lists the account’s templates; search_text matches a template’s name. |
| `get_template` | `GET /v2.1/accounts/{accountId}/templates/{templateId}` | Returns one template with its roles and documents. |
| `list_folders` | `GET /v2.1/accounts/{accountId}/folders` | Lists the account’s folders: inbox, sent items, drafts and the ones users made. |
| `list_users` | `GET /v2.1/accounts/{accountId}/users` | Lists the account’s users; email_substring matches part of an address. |
| `get_account` | `GET /v2.1/accounts/{accountId}` | Returns the account: its name, plan and envelope usage. |
| `create_envelope` | `POST /v2.1/accounts/{accountId}/envelopes` | Creates an envelope from a template; status created keeps it a draft, status sent emails it to the signers at once. Body: {"templateId", "templateRoles": [{"roleName", "name", "email"}], "emailSubject", "status": "created"}. |

In a deployment each tool's name starts with the system's, e.g. `docusign_list_envelopes`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `docusign_list_envelopes`

`GET /v2.1/accounts/{accountId}/envelopes` · reads

Lists envelopes whose status changed since from_date (required, ISO 8601); status narrows to e.g. sent,delivered,completed,declined,voided, and search_text is free text.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `from_date` | query | no | Specifies the date and time to start looking for status changes. This parameter is required unless `envelopeIds` or `transactionIds` are set. Although you can use any date format supported by the .NET system library's [`DateTime.Parse()`][msoft] function, Docusign recommends using [ISO 8601][] forma |
| `to_date` | query | no | Specifies the date and time to stop looking for status changes. The default is the current date and time. Although you can use any date format supported by the .NET system library's [`DateTime.Parse()`][msoft] function, Docusign recommends using [ISO 8601][] format dates with an explicit time zone o |
| `status` | query | no | A comma-separated list of current envelope statuses to be included in the response. Valid values: * `completed` * `created` * `declined` * `deleted` * `delivered` * `processing` * `sent` * `signed` * `timedout` * `voided` The `any` value is equivalent to any status. |
| `search_text` | query | no | Free text search criteria that you can use to filter the list of envelopes that is returned. |
| `folder_types` | query | no | Returns the envelopes from folders of a specific type. Enter as a comma-separated list of the following values: - `normal` - `inbox` - `sentitems` - `draft` - `templates` |
| `include` | query | no | Specifies additional information to return about the envelopes. Use a comma-separated list, such as `folders, recipients` to specify information. Valid values are: - `custom_fields`: The custom fields associated with the envelope. - `documents`: The documents associated with the envelope. - `attachm |
| `order` | query | no | Returns envelopes in either ascending (`asc`) or descending (`desc`) order. |
| `order_by` | query | no | Sorts results according to a specific property. Valid values: - `last_modified` - `action_required` - `created` - `completed` - `envelope_name` - `expire` - `sent` - `signer_list` - `status` - `subject` - `user_name` - `status_changed` - `last_modified` |
| `count` | query | no | The maximum number of results to return. The maximum value is 1000. To get the next or previous set of envelopes, use `nextUri` or `previousUri` from the response. |
| `start_position` | query | no | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |

### `docusign_get_envelope`

`GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}` · reads

Returns one envelope: its status, subject, sender and the times it was sent, delivered and completed; include adds e.g. recipients,documents,custom_fields.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `envelopeId` | path | yes | The envelope's GUID. Example: `93be49ab-xxxx-xxxx-xxxx-f752070d71ec` |
| `include` | query | no | Specifies additional information about the envelope to return. Enter a comma-separated list, such as `tabs,recipients`. Valid values are: - `custom_fields`: The custom fields associated with the envelope. - `documents`: The documents associated with the envelope. - `attachments`: The attachments ass |

### `docusign_list_recipients`

`GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/recipients` · reads

Lists an envelope’s recipients and where each stands: sent, delivered, signed, declined, with times and any decline reason.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `envelopeId` | path | yes | The envelope's GUID. Example: `93be49ab-xxxx-xxxx-xxxx-f752070d71ec` |
| `include_tabs` | query | no | When **true,** the tab information associated with the recipient is included in the response. |
| `include_extended` | query | no | When **true,** the extended properties are included in the response. |

### `docusign_list_documents`

`GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/documents` · reads

Lists an envelope’s documents: their IDs, names and order.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `envelopeId` | path | yes | The envelope's GUID. Example: `93be49ab-xxxx-xxxx-xxxx-f752070d71ec` |

### `docusign_get_form_data`

`GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/form_data` · reads

Returns the values recipients entered into an envelope’s fields.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `envelopeId` | path | yes | The envelope's GUID. Example: `93be49ab-xxxx-xxxx-xxxx-f752070d71ec` |

### `docusign_get_envelope_custom_fields`

`GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/custom_fields` · reads

Returns an envelope’s custom fields: the sender’s own metadata, such as a contract or deal number.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `envelopeId` | path | yes | The envelope's GUID. Example: `93be49ab-xxxx-xxxx-xxxx-f752070d71ec` |

### `docusign_list_audit_events`

`GET /v2.1/accounts/{accountId}/envelopes/{envelopeId}/audit_events` · reads

Lists an envelope’s history: who sent, viewed, signed or changed it, and when.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `envelopeId` | path | yes | The envelope's GUID. Example: `93be49ab-xxxx-xxxx-xxxx-f752070d71ec` |

### `docusign_list_templates`

`GET /v2.1/accounts/{accountId}/templates` · reads

Lists the account’s templates; search_text matches a template’s name.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `search_text` | query | no | The text to use to search the names of templates. Limit: 48 characters. |
| `folder_ids` | query | no | A comma-separated list of folder ID GUIDs. |
| `order` | query | no | Specifies the sort order of the search results. Valid values are: - `asc`: Ascending (A to Z) - `desc`: Descending (Z to A) |
| `order_by` | query | no | Specifies how the search results are listed. Valid values are: - `name`: template name - `modified`: date/time template was last modified - `used`: date/time the template was last used. |
| `count` | query | no | The maximum number of results to return. Use `start_position` to specify the number of results to skip. **Note:** If the `count` parameter is not used, `listTemplates` has a default limit of 2,000 templates. If the account has more than 2,000 templates, `listTemplates` will return the first 2,000 te |
| `start_position` | query | no | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |

### `docusign_get_template`

`GET /v2.1/accounts/{accountId}/templates/{templateId}` · reads

Returns one template with its roles and documents.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `templateId` | path | yes | The ID of the template. |
| `include` | query | no | A comma-separated list of additional template attributes to include in the response. Valid values are: - `powerforms`: Includes information about PowerForms. - `tabs`: Includes information about tabs. - `documents`: Includes information about documents. - `favorite_template_status`: : Includes the t |

### `docusign_list_folders`

`GET /v2.1/accounts/{accountId}/folders` · reads

Lists the account’s folders: inbox, sent items, drafts and the ones users made.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `include` | query | no | A comma-separated list of folder types to include in the response. Valid values are: - `envelope_folders`: Returns a list of envelope folders. (Default) - `template_folders`: Returns a list of template folders. - `shared_template_folders`: Returns a list of shared template folders. |
| `count` | query | no | The maximum number of results to return. |
| `start_position` | query | no | The zero-based index of the result from which to start returning results. The default value is `0`. |

### `docusign_list_users`

`GET /v2.1/accounts/{accountId}/users` · reads

Lists the account’s users; email_substring matches part of an address.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | (Required) The external account number (int) or account ID GUID. |
| `email` | query | no | Filters results based on the email address associated with the user that you want to return. **Note:** You can use either this parameter or the `email_substring` parameter, but not both. For older accounts, this parameter might return multiple users who are associated with a single email address. |
| `email_substring` | query | no | Filters results based on a fragment of an email address. For example, you could enter `gmail.com` to return all users who have Gmail addresses. **Note:** You do not use a wildcard character with this parameter. You can use either this parameter or the `email` parameter, but not both. |
| `status` | query | no | Filters results by user account status. A comma-separated list of any of the following: * `ActivationRequired` * `ActivationSent` * `Active` * `Closed` * `Disabled` |
| `count` | query | no | The maximum number of results to return. Use `start_position` to specify the number of results to skip. Valid values: `1` to `100` |
| `start_position` | query | no | The zero-based index of the result from which to start returning results. Use with `count` to limit the number of results. The default value is `0`. |

### `docusign_get_account`

`GET /v2.1/accounts/{accountId}` · reads

Returns the account: its name, plan and envelope usage.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |

### `docusign_create_envelope`

`POST /v2.1/accounts/{accountId}/envelopes` · writes: left unticked when the tile fills the form

Creates an envelope from a template; status created keeps it a draft, status sent emails it to the signers at once. Body: {"templateId", "templateRoles": [{"roleName", "name", "email"}], "emailSubject", "status": "created"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `accountId` | path | yes | The external account number (int) or account ID GUID. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `https://account.docusign.com/oauth/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it.

What to have ready: An integration key and its secret, a refresh token granted with the signature and extended scopes, and the account’s ID and base URI (the base_uri from /oauth/userinfo, plus /restapi).

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `https://account.docusign.com/oauth/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `DOCUSIGN_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `DOCUSIGN_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header (optional)**: left empty.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `docusign_list_envelopes` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/docusign/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"docusign_list_envelopes","arguments":{"accountId":"<accountId>"}}}'
```

The server makes `GET /v2.1/accounts/{accountId}/envelopes` on DocuSign eSignature with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<DocuSign eSignature's JSON answer, as text>"
      }
    ]
  }
}
```

The text is DocuSign eSignature's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **An integration key (app) with a secret.** A DocuSign account administrator opens eSignature Settings, **Apps and Keys**, chooses **Add App and Integration Key**, adds a **secret key** and a **redirect URI**, and saves. Source: https://developers.docusign.com/platform/configure-app/
- **A refresh token from the Authorization Code grant**, granted by the DocuSign user the agent should act as, with the scopes `signature extended`:
  1. The user opens `https://account.docusign.com/oauth/auth?response_type=code&scope=signature%20extended&client_id=<integration key>&redirect_uri=<redirect URI>` and consents.
  2. The `code` DocuSign sends to the redirect URI is traded once for tokens: `POST https://account.docusign.com/oauth/token` with `Authorization: Basic base64(integration_key:secret)` and `grant_type=authorization_code&code=<code>`.
  3. The answer's `refresh_token` is what the customer hands over.
  - `extended` matters: with it each refresh token issued on renewal gets a full lifetime (typically about 30 days); without it the chain expires about 30 days after the first login.
  - Source: https://developers.docusign.com/platform/auth/confidential-authcode-get-token/
- **The account ID and base URI.** `GET https://account.docusign.com/oauth/userinfo` with the access token returns `accounts[]`, each with `account_id` and `base_uri`. The tool base URL is `base_uri` plus `/restapi`, e.g. `https://na3.docusign.net/restapi`; every tool takes the `account_id` as `accountId`. Same source.
- **Least privilege.** DocuSign scopes are not read-only: `signature` reaches the whole eSignature API with the consenting user's rights. Use a dedicated DocuSign user whose permission profile allows only what the agent should do (for example, no sending, if the customer does not want `create_envelope` used).

## How sign-in works

- **OAuth 2.0 refresh-token grant**, which the host supports:

  ```
  POST https://account.docusign.com/oauth/token
  Authorization: Basic base64(INTEGRATION_KEY:SECRET)
  Content-Type: application/x-www-form-urlencoded

  grant_type=refresh_token&refresh_token=<refresh token>
  ```

- The answer carries `access_token`, `expires_in` (the example shows 28800 seconds, 8 hours) and a **new** `refresh_token`; the host keeps the new one for next time.
- For the developer (demo) environment the token URL is `https://account-d.docusign.com/oauth/token` and base URIs are `https://demo.docusign.net/restapi`; the customer must change the definition's token URL.
- Sources: https://developers.docusign.com/platform/auth/confidential-authcode-get-token/ and https://developers.docusign.com/platform/auth/reference/obtain-access-token/

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **DocuSign eSignature** tile.
2. Enter the address, of the shape `https://na3.docusign.net/restapi` and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "docusign",
    "baseUrl": "https://na3.docusign.net/restapi",
    "clientId": "…",
    "clientSecret": "${DOCUSIGN_SECRET}",
    "refreshToken": "${DOCUSIGN_REFRESH_TOKEN}"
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

## Connect DocuSign eSignature to Claude, ChatGPT, Gemini, Copilot and Grok

Once DocuSign eSignature's tools are in a deployed server (here named `docusign`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/docusign/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `docusign_list_envelopes` and so on, only those in the toolsets the key reaches.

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

### How to connect DocuSign eSignature to Claude

#### Claude Code

```bash
claude mcp add --transport http docusign https://ontology.school.edu/<platform>/docusign/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"docusign": {"type": "http", "url": "https://ontology.school.edu/<platform>/docusign/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `DocuSign eSignature` and the URL `https://ontology.school.edu/<platform>/docusign/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "docusign": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/docusign/mcp",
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
      "content": "Which tools do you have from DocuSign eSignature?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/docusign/mcp",
      "name": "docusign",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "docusign"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect DocuSign eSignature to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect DocuSign eSignature today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from DocuSign eSignature?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "docusign",
      "server_url": "https://ontology.school.edu/<platform>/docusign/mcp",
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
[mcp_servers.docusign]
url = "https://ontology.school.edu/<platform>/docusign/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect DocuSign eSignature to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "docusign": {
      "httpUrl": "https://ontology.school.edu/<platform>/docusign/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" docusign https://ontology.school.edu/<platform>/docusign/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from DocuSign eSignature?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "docusign",
      "url": "https://ontology.school.edu/<platform>/docusign/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting DocuSign eSignature that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect DocuSign eSignature to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "docusign": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/docusign/mcp",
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
copilot mcp add --transport http docusign https://ontology.school.edu/<platform>/docusign/mcp \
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
    "docusign": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/docusign/mcp",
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
    "docusign": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/docusign/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `DocuSign eSignature`, a description and the URL `https://ontology.school.edu/<platform>/docusign/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect DocuSign eSignature to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from DocuSign eSignature?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/docusign/mcp",
      "server_label": "docusign",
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
    server_url="https://ontology.school.edu/<platform>/docusign/mcp",
    server_label="docusign",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http docusign https://ontology.school.edu/<platform>/docusign/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.docusign]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting DocuSign eSignature that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect DocuSign eSignature to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "docusign": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/docusign/mcp",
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
    "docusign": {
      "url": "https://ontology.school.edu/<platform>/docusign/mcp",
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

- **Paging.** Lists take `count` and `start_position` (zero-based); `list_envelopes` allows `count` up to 1000 and returns `nextUri`. `from_date` is required on `list_envelopes` unless envelope or transaction IDs are given. Source: the parameter descriptions in the OpenAPI document.
- **Rate limits.** 3,000 API calls per hour per account by default (all integrations together), resetting on the hour; a burst cap of 500 calls per 30 seconds in production (200 in the developer environment); and **one status GET per envelope per 15 minutes** per app. Document downloads have their own small caps. Source: https://developers.docusign.com/docs/esign-rest-api/esign101/rules-and-limits/
- **Version** is in the path (`/v2.1/`). The OpenAPI document's version is `v2.1`.
- **Refresh-token expiry.** If no call is made for the refresh token's lifetime (about 30 days), it expires and the user must consent again. JWT Grant avoids this; see "Host support needed".

## What was verified and how

- **Every path and query parameter** comes from DocuSign's published OpenAPI (Swagger 2) document, https://raw.githubusercontent.com/docusign/OpenAPI-Specifications/master/esignature.rest.swagger-v2.1.json, read by `node scripts/library.mjs docusign --check`, which passes.
- **12 of 13 tools read.** `create_envelope` writes: with `status: "sent"` it emails signers. The task did not require eSignature to be read-only; remove that tool if the customer wants no writes.
- **Token requests, scopes, userinfo:** https://developers.docusign.com/platform/auth/confidential-authcode-get-token/
- **Refresh token lifetime and renewal:** https://developers.docusign.com/platform/auth/reference/obtain-access-token/
- **Limits:** https://developers.docusign.com/docs/esign-rest-api/esign101/rules-and-limits/
- **No live read was made.**

## Not verified

- **No live call.** The Apps and Keys steps are as the configure-app page names them; the page was not fetched for this note.
- **The example base URI** `na3.docusign.net` is illustrative; each account's comes from userinfo.

## Free test access

- **Free developer account** with a demo environment (envelopes there are not legally binding), sign-up at https://developers.docusign.com/ ("Create Developer Account"; the form is at https://go.docusign.com/o/sandbox/). Demo token host `account-d.docusign.com`, API host `demo.docusign.net`.

## Host support needed

- **Optional, for unattended use: JWT Grant.** DocuSign's recommended sign-in for a service acting as a user is the JWT Grant: the integration holds an RSA key pair, signs a JWT (`iss` integration key, `sub` user ID, `aud` `account.docusign.com`, `scope` `signature impersonation`) with RS256, and posts it as `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer&assertion=<jwt>` to `/oauth/token`. It needs no refresh token and does not lapse after 30 days idle. The host does not support signing a JWT today, so this definition uses the refresh-token grant instead. Source: https://developers.docusign.com/platform/auth/jwt-get-token/ (not fetched for this note; the grant type is the one named on https://developers.docusign.com/platform/auth/reference/obtain-access-token/).

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/docusign/OpenAPI-Specifications/master/esignature.rest.swagger-v2.1.json (version v2.1)
