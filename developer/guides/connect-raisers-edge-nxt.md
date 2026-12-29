# How to connect Blackbaud Raiser's Edge NXT to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/raisers-edge-nxt.md`](https://github.com/iblai/ontology/blob/main/docs/systems/raisers-edge-nxt.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/raisers-edge-nxt.png" alt="Blackbaud Raiser's Edge NXT logo" width="56" height="56">

ibl.ai/ontology serves Blackbaud Raiser's Edge NXT as 15 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read Blackbaud Raiser's Edge NXT with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The Blackbaud Raiser's Edge NXT tile picked under Systems, beside the HTTP API form it fills: name `raisers-edge-nxt`, base URL `https://api.sky.blackbaud.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/raisers-edge-nxt.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_constituents` | `GET /constituent/v1/constituents/search` | Finds constituents by name, email, phone or lookup ID. |
| `list_constituents` | `GET /constituent/v1/constituents` | Lists constituents; narrows by constituent code, list, postal code or change date. |
| `get_constituent` | `GET /constituent/v1/constituents/{constituent_id}` | Returns one constituent: name, type, primary address, email and phone. |
| `get_lifetime_giving` | `GET /constituent/v1/constituents/{constituent_id}/givingsummary/lifetimegiving` | Returns a constituent's lifetime giving totals. |
| `list_relationships` | `GET /constituent/v1/constituents/{constituent_id}/relationships` | Lists a constituent's relationships to people and organizations. |
| `list_educations` | `GET /constituent/v1/constituents/{constituent_id}/educations` | Lists a constituent's education records: schools, class years and degrees. |
| `list_constituent_codes` | `GET /constituent/v1/constituents/{constituent_id}/constituentcodes` | Lists a constituent's codes, such as Alumni, Parent or Board Member. |
| `list_notes` | `GET /constituent/v1/constituents/{constituent_id}/notes` | Lists the notes recorded on a constituent. |
| `list_actions` | `GET /constituent/v1/constituents/{constituent_id}/actions` | Lists a constituent's actions: calls, meetings, tasks and other contacts. |
| `list_gifts` | `GET /gift/v1/gifts` | Lists gifts; narrows by constituent, date, amount, type, fund, campaign or appeal. |
| `get_gift` | `GET /gift/v1/gifts/{gift_id}` | Returns one gift: amount, date, type, splits across funds, and soft credits. |
| `list_opportunities` | `GET /opportunity/v1/opportunities` | Lists major-gift opportunities; narrows to one constituent or by text. |
| `get_opportunity` | `GET /opportunity/v1/opportunities/{opportunity_id}` | Returns one opportunity: ask and expected amounts, status, purpose and fundraisers. |
| `list_campaigns` | `GET /fundraising/v1/campaigns` | Lists fundraising campaigns. |
| `list_funds` | `GET /fundraising/v1/funds` | Lists funds that gifts are designated to. |

In a deployment each tool's name starts with the system's, e.g. `raisers_edge_nxt_search_constituents`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `raisers_edge_nxt_search_constituents`

`GET /constituent/v1/constituents/search` · reads

Finds constituents by name, email, phone or lookup ID.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `search_text` | query | no | The text to search for. If the search_text is a lookup_id, set the search_field to "lookup_id". If the search_text is an email address, set the search_field to "email_address". |
| `search_field` | query | no | Represents a field to search on. Currently, it supports lookup_id and email_address. Set search_field to lookup_id or email_address and then set search_text to the lookup_id or email_address to find. By default, setting the search_field to email_address will return both constituent and non-constitue |
| `strict_search` | query | no | Set this parameter to "true" to exclude constituents whose names sound like the search text but are spelled differently. |
| `include_inactive` | query | no | Set this parameter to "true" to include inactive constituents in the response. |
| `fundraiser_status` | query | no | Represents a comma-separated list of fundraiser statuses. Returns constituents if any of the specified fundraiser statuses match the constituent's fundraiser status. For example, "fundraiser_status=Active,None" returns constituents whose fundraiser status that matches Active or None. Valid values fo |
| `limit` | query | no | Represents the number of records to return. The default is 500. The maximum is 5000. |
| `offset` | query | no | Represents the number of records to skip. For use with pagination. |

### `raisers_edge_nxt_list_constituents`

`GET /constituent/v1/constituents` · reads

Lists constituents; narrows by constituent code, list, postal code or change date.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_code` | query | no | Represents a list of constituent codes. Returns constituents if any of the specified constituent codes match any of their assigned constituent codes, even if the current date is not within the date range for that constituent code. For example, "constituent_code=Board Member&amp;constituent_code=Volu |
| `list_id` | query | no | Defines a list identifier used to filter the set of constituents to those included in the specified list. If this value is set, other specified filters will be ignored. |
| `postal_code` | query | no | Represents a comma-separated list of postal codes. Returns constituents if any of the specified postal codes match the postal code for their preferred address. For example, "postal_code=99577,14623" returns constituents whose preferred address has a postal code that matches or starts with 99577 or 1 |
| `include_inactive` | query | no | Set this parameter to "true" to include inactive constituents in the response. Default value is "false". |
| `include_deceased` | query | no | Set this parameter to "true" to include deceased constituents in the response. Default value is "false". |
| `date_added` | query | no | Represents a filter for results created on or after the specified date. Adds the sort_token parameter to the next_link URL to ensure that constituents are stably sorted. The filter respects time offsets from UTC per the ISO-8601 format: 2016-05-05T17:59:31.1600745-04:00. |
| `last_modified` | query | no | Represents a filter for results modified on or after the specified date. Adds the sort_token parameter to the next_link URL to ensure that constituents are stably sorted. The filter respects time offsets from UTC per the ISO-8601 format: 2016-05-05T17:59:31.1600745-04:00. |
| `sort_token` | query | no | Represents a token filter to provide the next stable-sorted list of results and to ensure that the order persists even if changes occur while working through a paginated list. The token is provided on the next_link collection response property when the request specifies the sort_token filter. The la |
| `sort` | query | no | Represents a list of fields to sort the results by. Returns a list that sorts constituents based on the supplied fields. Results are in ascending order by default, and a '-' sign denotes descending order. For example, "sort=date_added,-last" sorts constituents by the "date_added" field in ascending  |
| `limit` | query | no | Represents the number of records to return. The default is 500. The maximum is 5000. |
| `offset` | query | no | Represents the number of records to skip. For use with pagination. |

### `raisers_edge_nxt_get_constituent`

`GET /constituent/v1/constituents/{constituent_id}` · reads

Returns one constituent: name, type, primary address, email and phone.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | path | yes | The immutable system record ID of the constituent for whom information is to be retrieved. |

### `raisers_edge_nxt_get_lifetime_giving`

`GET /constituent/v1/constituents/{constituent_id}/givingsummary/lifetimegiving` · reads

Returns a constituent's lifetime giving totals.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | path | yes | The immutable system record ID of the constituent to retrieve the lifetime giving information for. |

### `raisers_edge_nxt_list_relationships`

`GET /constituent/v1/constituents/{constituent_id}/relationships` · reads

Lists a constituent's relationships to people and organizations.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | path | yes | The immutable system record ID of the constituent to retrieve the relationships for. |
| `limit` | query | no | Represents the number of relationship records to return. The default is 500. There is no maximum. |
| `offset` | query | no | Represents the number of relationship records to skip. |

### `raisers_edge_nxt_list_educations`

`GET /constituent/v1/constituents/{constituent_id}/educations` · reads

Lists a constituent's education records: schools, class years and degrees.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | path | yes | The immutable system record ID of the constituent to retrieve the education items for. |

### `raisers_edge_nxt_list_constituent_codes`

`GET /constituent/v1/constituents/{constituent_id}/constituentcodes` · reads

Lists a constituent's codes, such as Alumni, Parent or Board Member.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | path | yes | The immutable system record ID of the constituent to retrieve the constituent codes for. |

### `raisers_edge_nxt_list_notes`

`GET /constituent/v1/constituents/{constituent_id}/notes` · reads

Lists the notes recorded on a constituent.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | path | yes | The immutable system record ID of the constituent to retrieve the notes for. |

### `raisers_edge_nxt_list_actions`

`GET /constituent/v1/constituents/{constituent_id}/actions` · reads

Lists a constituent's actions: calls, meetings, tasks and other contacts.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | path | yes | The immutable system record ID of the constituent to retrieve the actions for. |

### `raisers_edge_nxt_list_gifts`

`GET /gift/v1/gifts` · reads

Lists gifts; narrows by constituent, date, amount, type, fund, campaign or appeal.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | query | no | Represents a list of constituent identifiers. Returns gifts if any of the specified constituent identifiers match any of their constituents. For example, "constituent_id=280&amp;constituent_id=1232" returns gifts with either "280" or "1232" constituent identifiers. |
| `start_gift_date` | query | no | Represents a filter for gifts with a gift date on or after the specified date. If used with end_gift_date, returns gifts with gift dates between both values. |
| `end_gift_date` | query | no | Represents a filter for gifts with a gift date on or before the specified date. If used with start_gift_date, returns gifts with gift dates between both values. |
| `start_gift_amount` | query | no | Represents a filter for gifts with an amount greater than or equal to the specified amount. If used with end_gift_amount, returns gifts with amounts between both values. |
| `end_gift_amount` | query | no | Represents a filter for gifts with an amount less than or equal to the specified amount. If used with start_gift_amount, returns gifts with amounts between both values. |
| `gift_type` | query | no | Represents a list of gift types. Returns gifts if their type matches any specified. For example, "gift_type=MatchingGiftPledge&amp;gift_type=RecurringGift" returns gifts of type MatchingGiftPledge or RecurringGift. Available values are Donation, GiftInKind, MatchingGiftPledge, < |
| `fund_id` | query | no | Represents a list of fund identifiers. Returns gifts if any of the specified fund identifiers match any of their funds. For example, "fund_id=280&amp;fund_id=1232" returns gifts with either "280" or "1232" fund identifiers. |
| `campaign_id` | query | no | Represents a list of campaign identifiers. Returns gifts if any of the specified campaign identifiers match any of their campaigns. For example, "campaign_id=280&amp;campaign_id=1232" returns gifts with either "280" or "1232" campaign identifiers. |
| `appeal_id` | query | no | Represents a list of appeal identifiers. Returns gifts if any of the specified appeal identifiers match any of their appeals. For example, "appeal_id=280&amp;appeal_id=1232" returns gifts with either "280" or "1232" appeal identifiers. |
| `list_id` | query | no | Defines a list identifier used to filter the set of gifts to those included in the specified list. If this value is set, other specified filters will be ignored. |
| `last_modified` | query | no | Represents a filter for gifts modified on or after the specified date. The filter respects time offsets from UTC per the ISO-8601 format: 2016-05-05T17:59:31.1600745-04:00. |
| `sort_token` | query | no | Represents a token filter to provide the next stable-sorted list of gifts. This will be provided on the next_link collection response property when last_modified or sort_token filters are specified on the request. |
| `sort` | query | no | Represents a list of fields to sort the results by. Returns a list that sorts gifts based on the supplied fields. Results are in ascending order by default, and a '-' sign denotes descending order. For example, "sort=date_added,-date" sorts gifts by the "date_added" field in ascending order and then |
| `limit` | query | no | Represents the number of records to return. The default is 500. The maximum is 5000. |
| `offset` | query | no | Represents the number of records to skip. For use with pagination. |

### `raisers_edge_nxt_get_gift`

`GET /gift/v1/gifts/{gift_id}` · reads

Returns one gift: amount, date, type, splits across funds, and soft credits.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `gift_id` | path | yes | The immutable system record ID of the gift to retrieve information for. |

### `raisers_edge_nxt_list_opportunities`

`GET /opportunity/v1/opportunities` · reads

Lists major-gift opportunities; narrows to one constituent or by text.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `constituent_id` | query | no | Represents a list of constituent identifiers. Returns opportunities if any of the specified constituent identifiers match any of their constituents. For example, "constituent_id=280&amp;constituent_id=1232" returns opportunities with either "280" or "1232" constituent identifiers. |
| `search_text` | query | no | Represents a filter for text value fields on each opportunity. |
| `include_inactive` | query | no | Set this parameter to "true" to include inactive opportunities in the response. |
| `list_id` | query | no | Defines a list identifier used to filter the set of opportunities to those included in the specified list. If this value is set, other specified filters will be ignored. |
| `last_modified` | query | no | Represents a filter for opportunities modified on or after the specified date. The filter respects time offsets from UTC per the ISO-8601 format: 2016-05-05T17:59:31.1600745-04:00. |
| `limit` | query | no | Represents the number of records to return. The default is 500. The maximum is 5000. |
| `offset` | query | no | Represents the number of records to skip. For use with pagination. |

### `raisers_edge_nxt_get_opportunity`

`GET /opportunity/v1/opportunities/{opportunity_id}` · reads

Returns one opportunity: ask and expected amounts, status, purpose and fundraisers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `opportunity_id` | path | yes | The immutable system record ID of the opportunity to retrieve information for. |

### `raisers_edge_nxt_list_campaigns`

`GET /fundraising/v1/campaigns` · reads

Lists fundraising campaigns.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `include_inactive` | query | no | Set this parameter to "true" to include inactive campaigns in the response. |
| `limit` | query | no | Represents the number of records to return. The default is 500. The maximum is 5000. |
| `offset` | query | no | Represents the number of records to skip. For use with pagination. |

### `raisers_edge_nxt_list_funds`

`GET /fundraising/v1/funds` · reads

Lists funds that gifts are designated to.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `include_inactive` | query | no | Set this parameter to "true" to include inactive funds in the response. |
| `limit` | query | no | Represents the number of records to return. The default is 500. The maximum is 5000. |
| `offset` | query | no | Represents the number of records to skip. For use with pagination. |

## How does the server sign in?

OAuth 2.0 with a refresh token the server keeps and renews; token address `https://oauth2.sky.blackbaud.com/token`; client details in the Basic header. The server signs in itself and renews the token; an agent never sees it. Every call also carries a second key, `Bb-Api-Subscription-Key: <key>`, from the server's secrets.

What to have ready: A SKY application's ID and secret, a refresh token from an environment admin's authorization of that app, and a SKY API subscription key, which the host sends as Bb-Api-Subscription-Key beside the token.

What the form asks for once the tile is picked:

- **Upstream Auth** set to **OAuth**, **Sign-in** set to **Refresh token**.
- **Token URL**, filled with `https://oauth2.sky.blackbaud.com/token`.
- **Client ID**: kept in the definition; it is not a secret.
- **Client Secret**: it goes to the platform's env file on the server (mode 0600) as `RAISERS_EDGE_NXT_OAUTH_CLIENT_SECRET`, which only the gateway reads, never the tool runtime.
- **Scope (optional)**.
- **Refresh Token**: required; it goes to the platform's env file on the server (mode 0600) as `RAISERS_EDGE_NXT_OAUTH_REFRESH_TOKEN`, read by the gateway alone, which renews it.
- **Credentials in the body** unticked: the client ID and secret go in a Basic header.
- **Second Key Header**, filled with `Bb-Api-Subscription-Key: `: add the key after it. It goes to the platform's env file on the server (mode 0600) as `RAISERS_EDGE_NXT_API_KEY`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `raisers_edge_nxt_search_constituents` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"raisers_edge_nxt_search_constituents","arguments":{}}}'
```

The server makes `GET /constituent/v1/constituents/search` on Blackbaud Raiser's Edge NXT with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<Blackbaud Raiser's Edge NXT's JSON answer, as text>"
      }
    ]
  }
}
```

The text is Blackbaud Raiser's Edge NXT's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

Four things: an application ID, its secret, a refresh token, and a SKY API subscription key.

1. A SKY Developer account at https://developer.blackbaud.com/skyapi (sign in with a Blackbaud ID). Blackbaud's docs say access to a Blackbaud environment is required to sign up for an API subscription.
2. A subscription to SKY API's standard APIs: the developer account's "My subscriptions" page shows a primary and a secondary subscription key. Either works; Blackbaud recommends rotating them at least every 90 days.
3. An application registered under "My applications" (https://developer.blackbaud.com/skyapi/docs/applications/createapp). It gives an application ID (the OAuth client ID) and an application secret, and holds the redirect URI used once to sign in.
4. An environment administrator connects the application to the Raiser's Edge NXT environment: Blackbaud Marketplace, Manage (https://app.blackbaud.com/marketplace/manage), "Connect app", enter the application ID, "Connect".
5. A user of that environment signs in once through the authorization code flow (https://oauth2.sky.blackbaud.com/authorization, then the token endpoint) to produce the first refresh token. Docs: https://developer.blackbaud.com/skyapi/docs/authorization/auth-code-flow/confidential-application. The calls then run with that user's Raiser's Edge NXT rights, so a user with read-only rights is the right choice.

## How sign-in works

Renewal, which the host does:

```
POST https://oauth2.sky.blackbaud.com/token
Authorization: Basic base64(application_id:application_secret)
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=<refresh token>
```

The answer holds an access token (60 minutes) and a new refresh token. Each call then needs two headers:

```
GET https://api.sky.blackbaud.com/constituent/v1/constituents/search?search_text=Rivera
Authorization: Bearer <access token>
Bb-Api-Subscription-Key: <subscription key>
```

The pick file says `oauth` with grant `refresh_token` and `clientAuth: basic`, which covers the first header. The second is the pick file's `oauth.header`, a second key header the host sends beside the token on every call.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **Blackbaud Raiser's Edge NXT** tile.
2. Enter the address (`https://api.sky.blackbaud.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "raisers-edge-nxt",
    "clientId": "…",
    "clientSecret": "${RAISERS_EDGE_NXT_SECRET}",
    "refreshToken": "${RAISERS_EDGE_NXT_REFRESH_TOKEN}",
    "key": "${RAISERS_EDGE_NXT_KEY}"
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

## Connect Blackbaud Raiser's Edge NXT to Claude, ChatGPT, Gemini, Copilot and Grok

Once Blackbaud Raiser's Edge NXT's tools are in a deployed server (here named `raisers-edge-nxt`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/raisers-edge-nxt/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `raisers_edge_nxt_search_constituents` and so on, only those in the toolsets the key reaches.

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

### How to connect Blackbaud Raiser's Edge NXT to Claude

#### Claude Code

```bash
claude mcp add --transport http raisers-edge-nxt https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"raisers-edge-nxt": {"type": "http", "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `Blackbaud Raiser's Edge NXT` and the URL `https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "raisers-edge-nxt": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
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
      "content": "Which tools do you have from Blackbaud Raiser's Edge NXT?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
      "name": "raisers-edge-nxt",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "raisers-edge-nxt"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect Blackbaud Raiser's Edge NXT to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect Blackbaud Raiser's Edge NXT today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Blackbaud Raiser's Edge NXT?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "raisers_edge_nxt",
      "server_url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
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
[mcp_servers.raisers_edge_nxt]
url = "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect Blackbaud Raiser's Edge NXT to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "raisers-edge-nxt": {
      "httpUrl": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" raisers-edge-nxt https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Blackbaud Raiser's Edge NXT?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "raisers_edge_nxt",
      "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting Blackbaud Raiser's Edge NXT that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect Blackbaud Raiser's Edge NXT to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "raisers-edge-nxt": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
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
copilot mcp add --transport http raisers-edge-nxt https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp \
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
    "raisers-edge-nxt": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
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
    "raisers-edge-nxt": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `Blackbaud Raiser's Edge NXT`, a description and the URL `https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect Blackbaud Raiser's Edge NXT to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from Blackbaud Raiser's Edge NXT?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
      "server_label": "raisers_edge_nxt",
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
    server_url="https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
    server_label="raisers_edge_nxt",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http raisers-edge-nxt https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.raisers_edge_nxt]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting Blackbaud Raiser's Edge NXT that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect Blackbaud Raiser's Edge NXT to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "raisers-edge-nxt": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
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
    "raisers-edge-nxt": {
      "url": "https://ontology.school.edu/<platform>/raisers-edge-nxt/mcp",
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

- Base address `https://api.sky.blackbaud.com`; each API sits under its own prefix with a version: `/constituent/v1`, `/gift/v1`, `/fundraising/v1`, `/opportunity/v1`. The pick file joins each document's paths to its prefix, as the documents' own `servers` entries say.
- Paging is `limit` and `offset`. On `GET /constituents` the default limit is 500 and the maximum 5000 (the parameter's own description in the Constituent document). List answers carry `count`, `value` and `next_link` (the collection schemas in the documents).
- `last_modified` plus `sort_token` is the documented way to page through changes in a stable order: with `last_modified` (or `sort_token`) set, the answer's `next_link` carries a `sort_token`, which the next request passes as `sort_token` (on `list_constituents` and `list_gifts`). A tool cannot follow `next_link` itself; the agent reads `offset` or `sort_token` out of it.
- Rate limit: 10 calls per second; over it, 429 with a wait in the body. A daily quota per subscription tier resets at 0:00 UTC, not on a rolling window.
- Refresh tokens are single-use with a sliding expiry (365 days per Blackbaud's 2019 changelog); every renewal returns a new one, which must replace the old. The host's refresh_token grant keeps the newest one.
- Blackbaud states it may change its OpenAPI definitions without treating that as a breaking change; a rebuild of this definition can shift names in the documents.
- `search_field` takes only `lookup_id` or `email_address`; without it `search_text` matches names, email, phone, address or lookup ID, including sound-alike names.

## What was verified and how

- **Routes, with a real subscription key, 2026-12-26.** With a SKY developer account's free-tier subscription key in `Bb-Api-Subscription-Key` and a dummy bearer token, all 15 tool routes on `https://api.sky.blackbaud.com` answered 401 (the token was refused), while a made-up path under the same API answered 404. `search_constituents` answers 404 without `search_text` and 401 with it, so the route exists and the parameter is required. No record was read: that needs an environment, and the SKY Developer Sandbox request for Raiser's Edge NXT was pending Blackbaud's review on that date.

- The four OpenAPI 3 documents and every path and query parameter in the pick file: fetched from Blackbaud's own API Management export, the address the developer portal's own code uses (`https://bbapiprod.developer.azure-api.net/developer/apis/<api id>?export=true&format=openapi%2Bjson&api-version=2022-04-01-preview`; Constituent 56b76470069a0509c8f1c5b3, Gift 58bdd5edd7dcde06046081d6, Fundraising 58bdd6c8d7dcde06046081d7, Opportunity 58e3b2597c1af25c58b9c4e3). `node scripts/library.mjs raisers-edge-nxt --check` resolves every picked operation and parameter against them.
- Server addresses and the `Bb-Api-Subscription-Key` header (or `subscription-key` query parameter): the `servers` and `securitySchemes` of those same documents.
- Token endpoint, Basic client authentication on renewal, single-use refresh tokens, the 365-day sliding expiry, the 10-calls-per-second limit, the 0:00 UTC quota reset, limit/offset paging, the primary/secondary keys and the Marketplace "Connect app" step: the text of Blackbaud's developer documentation at https://developer.blackbaud.com/skyapi (read from the documentation site's own published bundle, since the pages render in the browser).
- Response fields named in tool descriptions (gift splits and soft credits, opportunity ask and expected amounts): the GiftRead and OpportunityRead schemas in the documents.
- No live read was made: no credentials were used.

## Not verified

- That the four documents' paths answer as written on a live environment.
- The exact daily quota of each subscription tier.
- Whether `next_link` is filled on every page of every list operation picked.

## Free test access

A SKY Developer account is free at https://developer.blackbaud.com/skyapi. Blackbaud runs SKY Developer Cohort sandbox environments, Raiser's Edge NXT among them, for developers without an environment of their own; access is requested by email to the SKY Developer team, as the developer documentation's changelog describes. Nothing was signed up for here.

## Host support needed

Uses the host's second key header beside OAuth (`auth.oauth.header`: `Bb-Api-Subscription-Key: `), its key kept in the server's env file and sent with the refresh-token grant's bearer token on every call.

## Vendor documents the tools were cut from

- https://bbapiprod.developer.azure-api.net/developer/apis/56b76470069a0509c8f1c5b3?export=true&format=openapi%2Bjson&api-version=2022-04-01-preview (version 1.0)
- https://bbapiprod.developer.azure-api.net/developer/apis/58bdd5edd7dcde06046081d6?export=true&format=openapi%2Bjson&api-version=2022-04-01-preview (version 1.0)
- https://bbapiprod.developer.azure-api.net/developer/apis/58bdd6c8d7dcde06046081d7?export=true&format=openapi%2Bjson&api-version=2022-04-01-preview (version 1.0)
- https://bbapiprod.developer.azure-api.net/developer/apis/58e3b2597c1af25c58b9c4e3?export=true&format=openapi%2Bjson&api-version=2022-04-01-preview (version 1.0)
