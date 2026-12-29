# Nonprofit: the `nonprofit` MCP server

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/sectors/nonprofit.md`](https://github.com/iblai/ontology/blob/main/docs/sectors/nonprofit.md). This page is generated — edit it in the repository, not here.

Nonprofits and foundations: the donor CRM, fundraising email, accounting, online giving and the team's chat.

Seeding this sector saves each of its 8 systems that has its credentials, then saves and deploys one MCP server named `nonprofit` with their toolsets. Together the systems hold 113 tools. A system whose credentials are not set is skipped with a line saying which to set, so you seed only what you have.

## What the server contains

Tools that read are the system's GET calls. Other tools are POST, PUT, PATCH or DELETE calls; most change data, a few only ask a question (a search sent as a POST). By default the server gets each system's `-reads` toolset, and its `-writes` toolset only when every tool in it only asks a question. With writes asked for (`--writes`, or `ONTOLOGY_SEED_WRITES=1` at install) it gets every `-writes` toolset. The gateway treats any `-writes` toolset as writing: only a platform admin, or a grant that names it, reaches it ([permissions](/developer/guides/ontology-permissions)).

| System | Tools that read | Other tools | Toolsets by default | Environment variables |
| --- | ---: | ---: | --- | --- |
| [Blackbaud Raiser's Edge NXT](/developer/guides/connect-raisers-edge-nxt) | 15 | 0 | `raisers-edge-nxt-reads` | `RAISERS_EDGE_NXT_CLIENT_ID`, `RAISERS_EDGE_NXT_SECRET`, `RAISERS_EDGE_NXT_REFRESH_TOKEN`, `RAISERS_EDGE_NXT_KEY` |
| [Salesforce](/developer/guides/connect-salesforce) | 8 | 2 | `salesforce-reads` | `SALESFORCE_BASE_URL`, `SALESFORCE_CLIENT_ID`, `SALESFORCE_SECRET` |
| [HubSpot CRM](/developer/guides/connect-hubspot) | 9 | 5 | `hubspot-reads` | `HUBSPOT_KEY` |
| [Mailchimp](/developer/guides/connect-mailchimp) | 16 | 0 | `mailchimp-reads` | `MAILCHIMP_BASE_URL`, `MAILCHIMP_KEY` |
| [QuickBooks Online](/developer/guides/connect-quickbooks-online) | 12 | 0 | `quickbooks-online-reads` | `QUICKBOOKS_ONLINE_BASE_URL`, `QUICKBOOKS_ONLINE_CLIENT_ID`, `QUICKBOOKS_ONLINE_SECRET`, `QUICKBOOKS_ONLINE_REFRESH_TOKEN` |
| [Stripe](/developer/guides/connect-stripe) | 16 | 0 | `stripe-reads` | `STRIPE_KEY` |
| [PayPal](/developer/guides/connect-paypal) | 14 | 1 | `paypal-reads`, `paypal-writes` | `PAYPAL_CLIENT_ID`, `PAYPAL_SECRET` |
| [Slack](/developer/guides/connect-slack) | 12 | 3 | `slack-reads` | `SLACK_KEY` |

The names follow one rule: the system's id in capitals with `_` for `-`, then `_BASE_URL` (its address, when each customer has their own), `_TOKEN_URL`, `_CLIENT_ID`, `_SECRET`, `_REFRESH_TOKEN` or `_KEY`. Each system's page or guide says where its vendor issues them.

## The environment variables to set

Set the lines of the systems you have; leave out the rest.

```bash
# raisers-edge-nxt
RAISERS_EDGE_NXT_CLIENT_ID=
RAISERS_EDGE_NXT_SECRET=
RAISERS_EDGE_NXT_REFRESH_TOKEN=
RAISERS_EDGE_NXT_KEY=
# salesforce
SALESFORCE_BASE_URL=
SALESFORCE_CLIENT_ID=
SALESFORCE_SECRET=
# hubspot
HUBSPOT_KEY=
# mailchimp
MAILCHIMP_BASE_URL=
MAILCHIMP_KEY=
# quickbooks-online
QUICKBOOKS_ONLINE_BASE_URL=
QUICKBOOKS_ONLINE_CLIENT_ID=
QUICKBOOKS_ONLINE_SECRET=
QUICKBOOKS_ONLINE_REFRESH_TOKEN=
# stripe
STRIPE_KEY=
# paypal
PAYPAL_CLIENT_ID=
PAYPAL_SECRET=
# slack
SLACK_KEY=
```

## Three ways to get it

**1. In the console.** Open **Systems**, choose **HTTP API**, pick each system's tile and save it with what its vendor issued. Then make a server under **MCP servers**, tick the toolsets above and deploy it.

**2. With the seed script, against a running deployment.** Set the variables above in the shell, then:

```bash
node scripts/seed.mjs --sector nonprofit --dry   # what would be sent, secrets hidden
ONTOLOGY_URL=https://ontology.example.com ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<session token> \
  node scripts/seed.mjs --sector nonprofit
```

It saves each system that has its credentials through the console's own save (replacing one of the same name), then creates or updates the server `nonprofit` and deploys it. A server already there keeps its sign-in, origins, hosts and toolsets and gains the new ones. `ONTOLOGY_TOKEN` must be the session token of a signed-in admin of the platform: `dm_token` in the browser's local storage for the console's address after signing in. A platform API key is refused by the console's management calls; it works only for agents calling a server. The session token expires, so this way suits a run by hand.

**3. At install, with no token.** Name the sector in the install's settings and the console seeds it in its own process each time it starts, for the platform it serves. See [seeding at install](/developer/guides/ontology-sectors#seeding-at-install).

```bash
ONTOLOGY_SEED_SECTORS=nonprofit
```

## Attach it to an agent

Once deployed, the server answers at `https://<host>/<platform>/nonprofit/mcp`. On os.ibl.ai, open the server in the console, press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent something only one of these systems can answer; the call shows under the server's **Activity** tab. Claude, Codex, Cursor and your own code connect to the same address: [connecting agents and clients](/developer/guides/ontology-connect-agents).
