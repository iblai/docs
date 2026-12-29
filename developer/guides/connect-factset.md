# How to connect FactSet to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/factset.md`](https://github.com/iblai/ontology/blob/main/docs/systems/factset.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/factset.png" alt="FactSet logo" width="56" height="56">

ibl.ai/ontology serves FactSet as 13 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read FactSet with the credentials you gave the server, which stay on it.

**How it was checked:** Vendor sources only: built from the vendor's own documents; no tool has returned data from a live system yet. Details under [What was verified and how](#what-was-verified-and-how).

![The FactSet tile picked under Systems, beside the HTTP API form it fills: name `factset`, base URL `https://api.factset.com/content`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/factset.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `get_fundamentals` | `GET /factset-fundamentals/v2/fundamentals` | Returns FactSet Fundamentals values (e.g. FF_SALES, FF_EPS) for up to a few hundred securities over fiscal periods; ids are tickers, CUSIPs, SEDOLs, ISINs or FactSet IDs, periodicity ANN, QTR, SEMI, LTM and so on. |
| `list_metrics` | `GET /factset-fundamentals/v2/metrics` | Lists the available Fundamentals metrics and ratios with their codes, categories and data types; use it to find the metric codes get_fundamentals takes. |
| `get_segments` | `GET /factset-fundamentals/v2/segments` | Returns business or geographic segment data (e.g. sales by segment) for securities over fiscal periods. |
| `get_financial_statement` | `GET /factset-fundamentals/v2/company-reports/financial-statement` | Returns one company's balance sheet, income statement or cash flow statement as reported lines, by period. |
| `get_company_profile` | `GET /factset-fundamentals/v2/company-reports/profile` | Returns company profile information (name, description, sector, industry, address and key figures) for a list of identifiers. |
| `get_company_fundamentals` | `GET /factset-fundamentals/v2/company-reports/fundamentals` | Returns a standard set of company fundamentals (valuation, profitability and per-share figures) for a list of identifiers. |
| `get_prices` | `GET /factset-global-prices/v1/prices` | Returns end-of-day open, high, low, close, volume and related fields for securities between startDate and endDate at a chosen frequency. |
| `get_returns` | `GET /factset-global-prices/v1/returns` | Returns total returns for securities over a date range at a chosen frequency, with or without dividends reinvested. |
| `get_corporate_actions` | `GET /factset-global-prices/v1/corporate-actions` | Returns corporate actions (dividends, splits, spin-offs, rights issues and distributions) for securities between startDate and endDate. |
| `get_annualized_dividends` | `GET /factset-global-prices/v1/annualized-dividends` | Returns each security's indicated annualized dividend. |
| `get_shares_outstanding` | `GET /factset-global-prices/v1/security-shares` | Returns shares outstanding for securities between startDate and endDate. |
| `get_market_value` | `GET /factset-global-prices/v1/market-value` | Returns the current market value (capitalisation) of securities. |
| `get_corporate_action_calendar` | `GET /factset-global-prices/v1/calendar/corporate-actions` | Returns the event calendar of upcoming and past corporate actions for securities or exchanges between startDate and endDate. |

In a deployment each tool's name starts with the system's, e.g. `factset_get_fundamentals`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `factset_get_fundamentals`

`GET /factset-fundamentals/v2/fundamentals` · reads

Returns FactSet Fundamentals values (e.g. FF_SALES, FF_EPS) for up to a few hundred securities over fiscal periods; ids are tickers, CUSIPs, SEDOLs, ISINs or FactSet IDs, periodicity ANN, QTR, SEMI, LTM and so on.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | Returns a list of security identifiers. Accepted ID types include Market Tickers, SEDOLs, ISINs, CUSIPs, or FactSet Permanent Ids.
ids limit = 250 IDs per non-batch request (1 metric per ID, for 1 day) and 2000 IDs per batch request (1 metric per ID, for 1 day)
 *
Make note, GET Method URL re |
| `metrics` | query | no | Requested List of Financial Statement Items or Ratios. Use `/metrics` endpoint for a complete list of available FF_* metric items. 
*When requesting multiple metrics, you cannot mix metric data types (e.g. strings and floats). Please use /metrics endpoints for context on metric dataType to avoid n |
| `periodicity` | query | no | Periodicity or frequency of the fiscal periods, where * **ANN** = Annual - Original, * **ANN_R** = Annual - Latest - *Includes Restatements*, * **QTR** = Quarterly - Original, * **QTR_R** = Quarterly - Latest - *Includes Restatements*, * **SEMI** = Semi-Annual, * **SEMI_R** = Semi-Annual - Latest -  |
| `fiscalPeriodStart` | query | no | The fiscal period start expressed as YYYY-MM-DD. Calendar date that will fall back to the most recent completed period during resolution. |
| `fiscalPeriodEnd` | query | no | The fiscal period end expressed YYYY-MM-DD. Calendar date that will fall back to the most recently completed period during resolution. |
| `currency` | query | no | Currency code for currency values. For a list of currency ISO codes, visit Online Assistant Page [OA1470](https://my.apps.factset.com/oa/pages/1470). Giving input as `DOC` would give the values in reporting currency for the requested ids. |
| `updateType` | query | no | Update Status Flag: * **RP** = Include preliminary data, * **RF** = Only final data |

### `factset_list_metrics`

`GET /factset-fundamentals/v2/metrics` · reads

Lists the available Fundamentals metrics and ratios with their codes, categories and data types; use it to find the metric codes get_fundamentals takes.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `category` | query | no | Filters the list of FF_* metrics by major category - * **INCOME_STATEMENT** = Income Statement line items, such as Sales, Gross Profit, Net Income. * **BALANCE_SHEET** = Balance Sheet line items, such as Assets, Liabilities, and Shareholders Equity. * **CASH_FLOW** = Cash Flow Statement line items,  |
| `subcategory` | query | no | Sub-Category Filter for the Primary Category Requested. Choose a related sub-category for the Category requested- * **INCOME_STATEMENT** - INCOME_STATEMENT, NON-OPERATING, PER_SHARE, SUPPLEMENTAL, EXPENSES, OPERATING_COST, NON-RECURRING_ITEMS, REVENUES, OTHER * **BALANCE_SHEET** - ASSETS, BALANCE_SH |
| `metricDataType` | query | no | Returns general data type of the metrics like integer, float or strings. When left blank, metrics with all data types would be returned. |
| `pitDataItems` | query | no | Filters the list of metrics based on whether they are available for Point-in-Time (PIT) historical data. * `true` - Returns metrics that are available in PIT datasets. These metrics can be used in the `/point-in-time` endpoint. * `false` (default) - Returns metrics that are available in non-PIT data |

### `factset_get_segments`

`GET /factset-fundamentals/v2/segments` · reads

Returns business or geographic segment data (e.g. sales by segment) for securities over fiscal periods.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | Returns a list of security identifiers. Accepted ID types include Market Tickers, SEDOLs, ISINs, CUSIPs, or FactSet Permanent Ids.
ids limit = 250 IDs per non-batch request (1 metric per ID, for 1 day) and 2000 IDs per batch request (1 metric per ID, for 1 day)
 *
Make note, GET Method URL re |
| `metrics` | query | no | Metrics are the data items available for business and geographic segments, where * **SALES** = Sales/Revenue - Total revenues from the business line/geographic region, * **OPINC** = Operating Income/Loss - Operating income generated from the business line/geographic region, * **ASSETS** = Total asse |
| `segmentType` | query | no | Segment type for the metrics, where * **BUS** = Business, * **GEO** = Geographic |
| `periodicity` | query | no | Periodicity or frequency of the fiscal periods, where * **ANN** = Annual - Original, * **ANN_R** = Annual - Latest - *Includes Restatements* |
| `fiscalPeriodStart` | query | no | The fiscal period start expressed as YYYY-MM-DD. Calendar date that will fall back to the most recent completed period during resolution. |
| `fiscalPeriodEnd` | query | no | The fiscal period end expressed YYYY-MM-DD. Calendar date that will fall back to the most recently completed period during resolution. |

### `factset_get_financial_statement`

`GET /factset-fundamentals/v2/company-reports/financial-statement` · reads

Returns one company's balance sheet, income statement or cash flow statement as reported lines, by period.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `id` | query | no | The requested security identifier. Accepted ID types include Market Ticker, SEDOL, ISIN, CUSIP, or FactSet Permanent Id. |
| `statementType` | query | no | The type of financial statement being requested. |
| `periodicity` | query | no | Periodicity or frequency of the fiscal periods, where * **ANN** = Annual - Original, * **ANN_R** = Annual - Latest - *Includes Restatements*, * **QTR** = Quarterly - Original, * **QTR_R** = Quarterly - Latest - *Includes Restatements*, * **SEMI** = Semi-Annual, * **SEMI_R** = Semi-Annual - Latest -  |
| `currency` | query | no | Currency code for currency values. For a list of currency ISO codes, visit Online Assistant Page [OA1470](https://my.apps.factset.com/oa/pages/1470). Giving input as `DOC` would give the values in reporting currency for the requested ids. |
| `updateType` | query | no | Update Status Flag: * **RP** = Include preliminary data, * **RF** = Only final data |
| `limit` | query | no | The time period for the returned data. Within range of 1 to 100. If not specified default will be 4. |

### `factset_get_company_profile`

`GET /factset-fundamentals/v2/company-reports/profile` · reads

Returns company profile information (name, description, sector, industry, address and key figures) for a list of identifiers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent Ids. 
***ids limit** = 50 per request*
 |

### `factset_get_company_fundamentals`

`GET /factset-fundamentals/v2/company-reports/fundamentals` · reads

Returns a standard set of company fundamentals (valuation, profitability and per-share figures) for a list of identifiers.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent Ids. 
***ids limit** = 50 per request*
 |
| `currency` | query | no | Currency code for currency values. For a list of currency ISO codes, visit Online Assistant Page [OA1470](https://my.apps.factset.com/oa/pages/1470). Giving input as `DOC` would give the values in reporting currency for the requested ids. |
| `periodicity` | query | no | Periodicity or frequency of the fiscal periods. If omitted, will return the latest available data irrespective of the periodicity. * **ANN** = Annual - Original, * **QTR** = Quarterly - Original * **SEMI** = Semi-Annual |

### `factset_get_prices`

`GET /factset-global-prices/v1/prices` · reads

Returns end-of-day open, high, low, close, volume and related fields for securities between startDate and endDate at a chosen frequency.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent IDs. **IDs limit** = 500 per non-batch request / 2000 per batch request for a single day and 50 per multi-day request for both batch and non-batch. The number of unique cu |
| `fields` | query | no | Request available pricing data fields to be included in the response. Default is all fields. All responses will include the _fsymId_, _date_, and _currency_ fields. \|field\|description\| \|---\|---\| \|price\|Closing Price\| \|priceOpen\|Opening Price\| \|priceHigh\|High Price\| \|priceLow\|Low Price\| \|volume\|Volum |
| `startDate` | query | no | The start date requested for a given date range in **YYYY-MM-DD** format. The input start date must be before the input end date. Future dates (T+1) are not accepted in this endpoint. |
| `endDate` | query | no | The end date requested for a given date range in **YYYY-MM-DD** format. The input end date must be after the input start date. Future dates (T+1) are not accepted in this endpoint. |
| `frequency` | query | no | Controls the display frequency of the data returned. * **D** = Daily * **AD** = Actual Daily * **W** = Weekly, based on the last day of the week of the start date. * **M** = Monthly, based on the last trading day of the month. * **AM** = Monthly, based on the start date (e.g., if the start date is J |
| `calendar` | query | no | Calendar of data returned. SEVENDAY includes weekends. |
| `currency` | query | no | Currency code for adjusting prices. Default is Local. For a list of currency ISO codes, visit [Online Assistant Page 1470](https://oa.apps.factset.com/pages/1470). |
| `adjust` | query | no | Controls the split and spinoff adjustments for the prices. * **SPLIT** = Split ONLY Adjusted. This is used by default. * **SPLIT_SPINOFF** = Splits and Spinoff Adjusted. * **DIV_SPIN_SPLITS** = Dividend adjustments, Spinoff, and Splits combined. * **UNSPLIT** = No Adjustments. |
| `precision` | query | no | Specifies the number of decimal places for price fields in the response. |

### `factset_get_returns`

`GET /factset-global-prices/v1/returns` · reads

Returns total returns for securities over a date range at a chosen frequency, with or without dividends reinvested.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent IDs.
***IDs limit** = 50 per non-batch request and 1000 per batch request*
 *
Make note, GET Method URL request lines are also limited to a total length of 8192 byt |
| `startDate` | query | no | The start date requested for a given date range in **YYYY-MM-DD** format. The input start date must be before the input end date. Future dates (T+1) are not accepted in this endpoint. |
| `endDate` | query | no | The end date requested for a given date range in **YYYY-MM-DD** format. The input end date must be after the input start date. Future dates (T+1) are not accepted in this endpoint. |
| `frequency` | query | no | Controls the display frequency of the data returned. * **D** = Daily * **AD** = Actual Daily * **W** = Weekly, based on the last day of the week of the start date. * **M** = Monthly, based on the last trading day of the month. * **AM** = Monthly, based on the start date (e.g., if the start date is J |
| `currency` | query | no | Currency code for adjusting prices. Default is Local. For a list of currency ISO codes, visit [Online Assistant Page 1470](https://oa.apps.factset.com/pages/1470). |
| `dividendAdjust` | query | no | Controls the dividend reinvestment for the returns calculation. * **PRICE** = Price Change - Dividends Excluded. * **EXDATE** = Simple Return - Dividends Received on exdate but not reinvested. * **PAYDATE** = Simple Return - Dividends Received on paydate but not reinvested. * **EXDATE_C** = Compound |

### `factset_get_corporate_actions`

`GET /factset-global-prices/v1/corporate-actions` · reads

Returns corporate actions (dividends, splits, spin-offs, rights issues and distributions) for securities between startDate and endDate.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent IDs.
***IDs limit** = 50 per non-batch request and 1000 per batch request*
 *
Make note, GET Method URL request lines are also limited to a total length of 8192 byt |
| `eventCategory` | query | no | Selects the Event Category to include in the response. * **CASH_DIVS** = Cash Dividends * **STOCK_DIST** = Stock Distributions * **SPINOFFS** = Spin Offs * **RIGHTS** = Rights Issue * **SPLITS** = Splits * **ALL** = Returns all Event Types. If omitted, the service will default to ALL. |
| `fields` | query | no | Request available Corporate Actions data fields to be included in the response. Default is all fields. _fsymId_, _effectiveDate_, _eventTypeCode_ and _requestId_ are always included. \|field\|description\| \|---\|---\| \|fsymId\|Factset Regional Security Identifier\| \|eventTypeCode\|Character code that denote |
| `startDate` | query | no | The start date requested for a given date range in **YYYY-MM-DD** format. In the context of corporate actions, this filters the response to only include events within the date range. The frequency between the startDate and endDate is always set to the "event" frequency- meaning the service will retu |
| `endDate` | query | no | The end date requested for a given date range in **YYYY-MM-DD** format. In the context of corporate actions, this filters the response to only include events within the date range. The frequency between the startDate and endDate is always set to the "event" frequency- meaning the service will return |
| `currency` | query | no | Currency code for adjusting prices. Default is Local. For a list of currency ISO codes, visit [Online Assistant Page 1470](https://oa.apps.factset.com/pages/1470). |
| `cancelledDividend` | query | no | The cancelled dividend returns the dividend details whether they are cancelled or active. |

### `factset_get_annualized_dividends`

`GET /factset-global-prices/v1/annualized-dividends` · reads

Returns each security's indicated annualized dividend.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent IDs.
***IDs limit** = 50 per non-batch request and 1000 per batch request*
 *
Make note, GET Method URL request lines are also limited to a total length of 8192 byt |
| `currency` | query | no | Currency code for adjusting prices. Default is Local. For a list of currency ISO codes, visit [Online Assistant Page 1470](https://oa.apps.factset.com/pages/1470). |

### `factset_get_shares_outstanding`

`GET /factset-global-prices/v1/security-shares` · reads

Returns shares outstanding for securities between startDate and endDate.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent IDs.
***IDs limit** = 50 per non-batch request and 1000 per batch request*
 *
Make note, GET Method URL request lines are also limited to a total length of 8192 byt |
| `startDate` | query | no | The start date requested for a given date range in **YYYY-MM-DD** format. The input start date must be before the input end date. Future dates (T+1) are not accepted in this endpoint. |
| `endDate` | query | no | The end date requested for a given date range in **YYYY-MM-DD** format. The input end date must be after the input start date. Future dates (T+1) are not accepted in this endpoint. |
| `frequency` | query | no | Controls the display frequency of the data returned. * **D** = Daily * **AD** = Actual Daily * **W** = Weekly, based on the last day of the week of the start date. * **M** = Monthly, based on the last trading day of the month. * **AM** = Monthly, based on the start date (e.g., if the start date is J |
| `calendar` | query | no | Calendar of data returned. SEVENDAY includes weekends. |

### `factset_get_market_value`

`GET /factset-global-prices/v1/market-value` · reads

Returns the current market value (capitalisation) of securities.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent IDs.
***IDs limit** = 50 per non-batch request and 400 per batch request*
 *
Make note, GET Method URL request lines are also limited to a total length of 8192 byte |

### `factset_get_corporate_action_calendar`

`GET /factset-global-prices/v1/calendar/corporate-actions` · reads

Returns the event calendar of upcoming and past corporate actions for securities or exchanges between startDate and endDate.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `ids` | query | no | The requested list of security identifiers. Accepted ID types include Market Tickers, SEDOL, ISINs, CUSIPs, or FactSet Permanent IDs. If not specified, the data related to all the IDs is returned. |
| `startDate` | query | no | The start date requested for a given date range in **YYYY-MM-DD** format. If both start and end dates are omitted, the API will return data for the current week starting from Monday. |
| `endDate` | query | no | The end date requested for a given date range in **YYYY-MM-DD** format. The max date range is 1 year for up to 100 identifiers. If IDs are more than 100 or omitted, the max range is restricted to 90 days. |
| `eventCategories` | query | no | Select one or more Event Categories from the dropdown: - **CASH_DIVS:** Includes Dividends(DVC), Dividend with DRP Option(DVCD), Dividend Reinvestment(DRP) - **STOCK_DIST:** Includes Stock Dividend(DVS), Stock Dividend - Special(DVSS), Bonus(BNS), Bonus - Special(BNSS) - **SPINOFFS:** Includes Spin  |
| `exchanges` | query | no | One or more exchange codes for which data is to be requested. When omitted, the data from all the supported exchanges is returned. See `/meta/exchanges` for available values. |

## How does the server sign in?

One fixed header on every call: `Authorization: Basic <key>`.

What to have ready: An API key made in the FactSet Developer Portal for a machine or serial account entitled to Fundamentals and Global Prices, given as the Base64 of USERNAME-SERIAL:API-KEY.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Basic `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `FACTSET_API_KEY`; the stored definition keeps only `Authorization: Basic ${FACTSET_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `factset_get_fundamentals` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/factset/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"factset_get_fundamentals","arguments":{}}}'
```

The server makes `GET /factset-fundamentals/v2/fundamentals` on FactSet with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<FactSet's JSON answer, as text>"
      }
    ]
  }
}
```

The text is FactSet's own answer, its fields as the vendor documents them (see the sources at the end); this page names none it has not seen. A value in angle brackets is one you supply.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **Nothing for the address.** It is fixed: `https://api.factset.com/content`. The two APIs chosen sit under it: FactSet Fundamentals v2 (`/factset-fundamentals/v2/...`) and FactSet Global Prices v1 (`/factset-global-prices/v1/...`). These two were picked as the most used content APIs for company financials and market data; FactSet's other content APIs (Estimates, Ownership, People, Entity, Symbology and more) have their own OpenAPI documents in the same folder and can be added the same way.
- **A FactSet API key** for a FactSet user name and serial number (a machine account is usual) whose subscription includes Fundamentals and Global Prices. API keys are made in the FactSet Developer Portal; FactSet's README links the steps at https://developer.factset.com/learn/authentication-api-key (that page renders only with JavaScript and could not be read by a plain fetch).
- **The credential the host stores** is the Base64 of `USERNAME-SERIAL:API-KEY`, e.g. `printf 'ACME-123456:KEY' | base64`. The host sends it after `Authorization: Basic `.

## How sign-in works

- **HTTP Basic with the API key.** Every FactSet document declares a `FactSetApiKey` scheme of type `http`, scheme `basic`, and FactSet's generated SDK README shows the pair as `username='USERNAME-SERIAL'`, `password='API-KEY'` (https://github.com/factset/enterprise-sdk/blob/main/code/python/FactSetFundamentals/v2/README.md). This fits the host's fixed header.
- **FactSet's preferred OAuth 2.0 route does not fit.** The documents name a client-credentials flow at `https://auth.factset.com/as/token.oauth2`, but FactSet's own helper library authenticates with a signed JWT client assertion (`client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, an RSA JWK in `app-config.json`), i.e. private_key_jwt: https://github.com/factset/enterprise-sdk-utils-python (`src/fds/sdk/utils/authentication/confidential.py`, README). The host does not support signed client assertions, so the API key is used.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **FactSet** tile.
2. Enter the address (`https://api.factset.com/content` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "factset",
    "key": "${FACTSET_KEY}"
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

## Connect FactSet to Claude, ChatGPT, Gemini, Copilot and Grok

Once FactSet's tools are in a deployed server (here named `factset`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/factset/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `factset_get_fundamentals` and so on, only those in the toolsets the key reaches.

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

### How to connect FactSet to Claude

#### Claude Code

```bash
claude mcp add --transport http factset https://ontology.school.edu/<platform>/factset/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"factset": {"type": "http", "url": "https://ontology.school.edu/<platform>/factset/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `FactSet` and the URL `https://ontology.school.edu/<platform>/factset/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "factset": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/factset/mcp",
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
      "content": "Which tools do you have from FactSet?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/factset/mcp",
      "name": "factset",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "factset"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect FactSet to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect FactSet today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from FactSet?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "factset",
      "server_url": "https://ontology.school.edu/<platform>/factset/mcp",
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
[mcp_servers.factset]
url = "https://ontology.school.edu/<platform>/factset/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect FactSet to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "factset": {
      "httpUrl": "https://ontology.school.edu/<platform>/factset/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" factset https://ontology.school.edu/<platform>/factset/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from FactSet?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "factset",
      "url": "https://ontology.school.edu/<platform>/factset/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting FactSet that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect FactSet to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "factset": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/factset/mcp",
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
copilot mcp add --transport http factset https://ontology.school.edu/<platform>/factset/mcp \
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
    "factset": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/factset/mcp",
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
    "factset": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/factset/mcp",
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

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `FactSet`, a description and the URL `https://ontology.school.edu/<platform>/factset/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect FactSet to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from FactSet?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/factset/mcp",
      "server_label": "factset",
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
    server_url="https://ontology.school.edu/<platform>/factset/mcp",
    server_label="factset",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http factset https://ontology.school.edu/<platform>/factset/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.factset]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting FactSet that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect FactSet to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "factset": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/factset/mcp",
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
    "factset": {
      "url": "https://ontology.school.edu/<platform>/factset/mcp",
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

- **Identifiers** (`ids`) are tickers with a region (`AAPL-US`), CUSIPs, SEDOLs, ISINs or FactSet permanent IDs, comma-separated. The GET forms take a limited list; FactSet's documents offer POST forms and a `batch` mode for large lists, which were left out (batch answers asynchronously through batch-status and batch-result).
- **Metric codes**: `get_fundamentals` and `get_segments` need FactSet metric codes (e.g. `FF_SALES`); `list_metrics` lists them.
- **No writes**: both APIs are read-only content.
- **A call without credentials and without `Accept: application/json` is redirected (303) to FactSet's browser sign-in**, not refused with 401; with a JSON `Accept` or with any Basic header it answers 401 (see below).
- **Entitlement**: a key can only read the content its FactSet subscription covers; an unentitled API answers 403, per FactSet's documents' error responses (not observed).

## What was verified and how

- **Every path and query parameter** comes from FactSet's own OpenAPI documents in its GitHub organisation, read 2026-12-26:
  - https://raw.githubusercontent.com/factset/enterprise-sdk/main/specs/FactSetFundamentals.v2.yaml (version 2.5.0, server `https://api.factset.com/content/factset-fundamentals/v2`, so the pick file adds that prefix)
  - https://raw.githubusercontent.com/factset/enterprise-sdk/main/specs/FactSetGlobalPrices.v1.yaml (version 1.12.0, server `https://api.factset.com/content`)
- `node scripts/library.mjs factset --check` passes (13 endpoints).
- **Live, without a key, 2026-12-26:**
  - `GET https://api.factset.com/content/factset-global-prices/v1/prices?ids=AAPL-US` with `Accept: application/json` answered 401.
  - The same with a deliberately wrong Basic pair answered 401 "Authentication Failed": the host and path exist and want the key.
  - `GET https://api.factset.com/content/factset-fundamentals/v2/metrics` with no headers answered 303 to `auth.factset.com` (browser sign-in).

## Not verified

- **No call with a real key**, so no tool has returned data.
- The Developer Portal steps for making an API key (and whether a key is IP-restricted or expires) could not be read: the page needs JavaScript. Confirm with the customer's FactSet account team.
- Whether the gateway's requests carry `Accept: application/json`; with a Basic header present FactSet answered 401 rather than redirecting, so this should not matter.

## Free test access

FactSet's developer site says trials are requested through its contact form (https://developer.factset.com/contact; API catalog pages carry a "Try for Free" button leading there), after which FactSet's team sets up credentials. No self-service free account.

## Host support needed

None strictly: the Basic header fits, with the customer Base64-encoding `USERNAME-SERIAL:API-KEY` themselves. FactSet's preferred OAuth route needs private_key_jwt client assertions, which the host does not support.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/factset/enterprise-sdk/main/specs/FactSetFundamentals.v2.yaml (version 2.5.0)
- https://raw.githubusercontent.com/factset/enterprise-sdk/main/specs/FactSetGlobalPrices.v1.yaml (version 1.12.0)
