# /iblai-vibe-agent-lti

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/agents/iblai-vibe-agent-lti/SKILL.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-agent-lti/SKILL.md). This page is generated — edit it in the repository, not here.

Add the agent **LTI tab** -- let an LMS (Canvas, Brightspace, Blackboard,
Moodle) launch the agent inside a course with LTI 1.3. **Scope: mixed.** The
switch and the **Links** sub-tab belong to this agent; **Keys** and **Tools**
are shared by the whole organization; **Tool Endpoints** are fixed for the
organization. This is one tab in the agent-settings family indexed by
`/iblai-vibe-agent`; it shares the `AgentSettingsProvider` wrapper with every
other tab.

**Links** -- the switch (the agent's `is_lti_accessible` setting; while off,
the sub-tabs stay visible but grayed out) and the agent's LTI link: Name,
Target Link URI (with copy), Status and an edit action. An agent has one
link: **Create LTI Link** shows only while there is none. A new link builds
in the background -- Pending or Building with a spinner and a **Refresh**
button, then Ready or Failed (with **Retry**).

![LTI tab -- Links](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-1-links.png)

**Edit LTI Link** -- one field, the name shown when a teacher picks this
agent during deep linking. Only Ready links can be edited.

![LTI tab -- Edit LTI Link](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-2-link-edit.png)

**Keys** -- the organization's RSA signing keys (name and public key), with
**Create LTI Key** (name only; the key pair is generated) and an
Edit / Delete menu per row.

![LTI tab -- Keys](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-3-keys.png)

**LTI Key** -- rename the key and copy its **Public Key (PEM)** or **Public
JWK**. A key still used by a tool cannot be deleted.

![LTI tab -- LTI Key](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-4-key-detail.png)

**Tools** -- the organization's LMS registrations (Name, Issuer, Client ID)
with **Create LTI Tool** and an edit action.

![LTI tab -- Tools](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-5-tools.png)

**Create LTI Tool** -- the values the LMS gives you: Name, Issuer, Client
ID, Auth Login URL, Auth Token URL, Auth Audience (optional), the LMS public
keys (a **JWKS URL**, recommended, or **Raw JWKS JSON**), a **Signing Key**
from the Keys sub-tab, and **Deployment IDs** (one per line or
comma-separated).

![LTI tab -- Create LTI Tool](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-6-tool-create.png)

**Is the LMS approved?** (`@iblai/iblai-js` 4.8.0 and later) -- users can
open an agent only from a website ibl.ai has approved. Once typing in
**Issuer** pauses, the popup checks the Issuer's host and says under the
field whether users can open this agent from that LMS. Nothing shows while
the address isn't a host yet or while the check runs. An approved site
reads "Users can open this agent from this LMS." and **Create** works as
before.

![LTI tab -- Create LTI Tool with an approved Issuer](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-8-tool-approved.png)

A site that isn't approved reads "Users can't open this agent from this LMS
yet, so this tool can't be saved." and **Create** stays off.
**Contact support to approve it.** opens a pre-filled email naming the
website, the agent and the organization. It goes to the organization's
support address (`support_email` in the organization metadata,
`/iblai-vibe-org-metadata`), or to ibl.ai support when there is none. The
tab cannot approve a website itself.

![LTI tab -- Create LTI Tool with an Issuer that isn't approved](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-9-tool-not-approved.png)

**Shared Issuers** -- cloud Canvas (`canvas.instructure.com`, and its
`canvas.beta` / `canvas.test` hosts), Blackboard (`blackboard.com`) and
Schoology (`schoology.schoology.com`) give every school the same Issuer.
For those the Issuer says "Other schools use this same Issuer, so enter
your LMS Website below to check it.", and an **LMS Website** field appears
under it: the address where the school's users open their courses. That
site is checked instead. LMS Website is required for a new tool, and it is
used only for the check: it is never saved with the tool.

![LTI tab -- a shared Canvas Issuer with the LMS Website field](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-10-shared-issuer.png)

**Editing a tool** -- while its Issuer is unchanged, the check never blocks
**Save** and LMS Website is optional, so it never has to be typed again. A site
that isn't approved still says so ("Users can't open this agent from this
LMS yet."), without the "can't be saved" part. Changing the Issuer makes
the edit wait for an approved site, as a new tool does.

![LTI tab -- Edit LTI Tool for an Issuer that isn't approved](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-11-tool-edit.png)

**When the check can't answer** -- if the request fails, the line reads
"We couldn't check this address." with **Try Again**, and saving is not
blocked, so an outage of the check can't stop LTI saves.

![LTI tab -- the website check failed](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-12-check-failed.png)

**Tool Endpoints** -- the four URLs to paste into the LMS, each with copy:
Redirect URI, Login Initiations Endpoint, Deep Linking Endpoint and JWKS
Endpoint. They are built from `lmsDomain` (Step 2).

![LTI tab -- Tool Endpoints](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-lti/iblai-vibe-agent-lti-7-endpoints.png)

> **Common setup (brand, conventions, env files, verification):** see [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## Prerequisites

- Auth set up (`/iblai-vibe-auth`, or vibe-starter).
- `AgentSettingsProvider` wraps the route (`/iblai-vibe-agent` §1).
- `@iblai/iblai-js@^4.3.0` (resolves `@iblai/web-containers` 3.3.0). Check with
  `pnpm why @iblai/web-containers`.
- For the website check in the tool popup, `@iblai/iblai-js` 4.8.0 or later
  (`@iblai/web-containers` 3.8.0). vibe-starter's lockfile still installs
  4.3.0, which has the tab without the check: upgrade with
  `/iblai-vibe-ops-upgrade`.
- A real agent UUID. Ask the user; never invent one.
- An organization admin signed in: Links, Keys and Tools are admin-only, so
  an agent's owners and editors get 403 here.
- The organization's edX LMS host for `lmsDomain`. vibe-starter has it as
  `config.legacyLmsUrl()`; elsewhere ask the user, never invent one.

## Step 1: Check Environment

Look for `iblai.env` in the project root with `PLATFORM`, `DOMAIN`, and
`TOKEN`. If it is missing, tell the user:
"You need an `iblai.env` with your platform configuration. Download the
template and fill in your values:
`curl -o iblai.env https://raw.githubusercontent.com/iblai/base/refs/heads/main/iblai.env`"

## Step 2: Mount `AgentLtiTab`

```tsx
// app/(app)/agents/[mentorId]/lti/page.tsx
"use client";

import { AgentLtiTab } from "@iblai/iblai-js/web-containers/next";
import config from "@/lib/iblai/config";

export default function AgentLtiPage() {
  return (
    <div className="flex h-full flex-col bg-white">
      <AgentLtiTab lmsDomain={config.legacyLmsUrl()} />
    </div>
  );
}
```

The tab reads `tenantKey`, `mentorId` and `username` from
`AgentSettingsProvider` (each can be passed as a prop instead) and does its
own fetching and saving. Pass `lmsDomain` -- the edX LMS host (`learn.*`),
not the API base: without it the Tool Endpoints are bare paths. The JWKS
endpoint uses the organization's code from the platform info; pass
`orgShortName` to override it.

## Step 3: Customize Labels (Optional)

The tab renders with the default agent-facing copy (`AGENT_LTI_TAB_LABELS`,
localized through the SDK's i18n). Pass a partial `labels` object to change
any string:

```tsx
import { AgentLtiTab } from "@iblai/iblai-js/web-containers/next";
import config from "@/lib/iblai/config";

<AgentLtiTab
  lmsDomain={config.legacyLmsUrl()}
  labels={{
    header: { title: "LMS integration" },
    subTabs: { agentLinks: "Launch link" },
  }}
/>;
```

Label groups (`LtiTabLabels`): `header` (`title`, `description`),
`capability` (the switch and its toasts), `subTabs` (`agentLinks`, `keys`,
`tools`, `toolEndpoints`), `common` (shared buttons, column headings and form copy),
`links` (the links table, status badges, refresh and retry, the link
dialog), `keys` (the keys table, create, detail and delete dialogs),
`tools` (the tools table and the tool dialog fields), `endpoints` (the four
endpoint names and descriptions), and `toasts`.

From 4.8.0, `tools.modal` also holds the website-check copy:
`websiteApproved`, `websiteNotApproved`, `websiteNotApprovedEditing`,
`sharedIssuerNote`, and `lmsWebsiteLabel` / `lmsWebsitePlaceholder` /
`lmsWebsiteHint`. "Contact support to approve it.", "We couldn't check this
address." and "Try Again" come from the SDK's i18n catalog
(`websiteApprovalStatus.*`), so `labels` doesn't change them.

## Step 4: Use MCP Tools for Customization

```
get_component_info("AgentLtiTab")
get_component_info("AgentSettingsProvider")
```

## `<AgentLtiTab>` Props

Import from `@iblai/iblai-js/web-containers/next`.

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `lmsDomain` | `string` | Recommended | The edX LMS host the Tool Endpoints are built on, e.g. `config.legacyLmsUrl()` |
| `orgShortName` | `string` | No | Organization code in the JWKS URL. Defaults to the platform info's `org`, then the organization key |
| `labels` | `DeepPartial<LtiTabLabels>` | No | Override user-visible strings |
| `tenantKey` | `string` | No | Organization key; defaults to `AgentSettingsProvider` |
| `mentorId` | `string` | No | Agent UUID; defaults to `AgentSettingsProvider` |
| `username` | `string` | No | Signed-in username; defaults to `AgentSettingsProvider` |
| `enableRBAC` | `boolean` | No | Accepted for parity; SDK 2.36.2 gates no LTI control on it |

## Related Exports

From `@iblai/iblai-js/web-containers/next`:

- `AGENT_LTI_TAB_LABELS` -- the default label bundle.
- `AgentLtiTabProps`, `LtiTabLabels` -- types.

From `@iblai/iblai-js/web-containers` (not `/next`), 4.8.0 and later, for a
website field of your own:

- `WebsiteApprovalStatus` -- the line the popup shows. Props: `url` (a full
  URL or a bare host), `labels` (partial: `approved`, `notApproved`,
  `contactSupport`, `failed`, `retry`), `supportEmail` (where Contact support
  writes to), `tenantKey` / `agentId` (named in that email; default to the
  surrounding `AgentSettingsProvider`), `className`.
- `useWebsiteApproval(url)` -- `{ host, state, retry }` for a form that gates
  on the answer; `state` is `idle`, `checking`, `approved`, `not-approved` or
  `failed`.
- `WebsiteApproval`, `WebsiteApprovalState`, `WebsiteApprovalStatusProps`,
  `WebsiteApprovalStatusLabels` -- types.

## How it saves

| Action | Request |
|---|---|
| The switch | `PUT /api/ai-mentor/orgs/{org}/users/{username}/mentors/{uuid}/settings/` with `is_lti_accessible` |
| Create a link | `POST /api/core/lti/1p3/provider/lti-mentors/` with the name, the agent and `platform_key`, plus `async_create: true` -- answers `202` with `{ id, status: "pending" }` |
| Edit / Retry a link | `PUT …/lti-mentors/{id}/`; Retry deletes the failed link and creates it again |
| Keys | `GET` / `POST` (name) on `/api/core/lti/1p3/provider/lti-keys/`; `PUT` / `DELETE` on `…/lti-keys/{id}/` |
| Tools | `GET` / `POST` on `/api/core/lti/1p3/provider/lti-tools/`; `PUT` on `…/lti-tools/{id}/`, with `launch_gate` (the tab sends `{ "allow_all_within_org": true }`) |
| Tool Endpoints | Read-only: `{lmsDomain}/lti/1p3/launch/`, `…/login/`, `…/deep-linking/launch/`, `…/pub/orgs/{org code}/jwks/` |
| Website check (4.8.0+) | `GET /api/core/domains/whitelist/?url={host}`, public, sent without a token: `200` approved, `404` not approved, `400` not a domain (shown as not approved); any other failure shows "We couldn't check this address." Only the host leaves the browser, and nothing is saved |

Single-item `GET`, `PUT` and `DELETE` exist only on the `{id}/` routes.
Every call needs `platform_key`: in the query on `GET` and `DELETE`, in the
body on `POST` and `PUT`. Tools also require `launch_gate`. The tab asks for
`page_size=10`, but the API forwards only the organization and the agent to
the LMS, so pages follow the LMS's own defaults.

## Platform data

| Hook | Purpose |
|---|---|
| `useGetMentorSettingsQuery` / `useEditMentorMutation` | The switch |
| `useGetLtiMentorsQuery`, `useCreateLtiMentorMutation`, `useUpdateLtiMentorMutation`, `useDeleteLtiMentorMutation`, `useGetLtiMentorDetailQuery` | The agent's link (poll the detail until `ready` or `failed`) |
| `useGetLtiKeysQuery`, `useCreateLtiKeyMutation`, `useUpdateLtiKeyMutation`, `useDeleteLtiKeyMutation` | Keys |
| `useGetLtiToolsQuery`, `useCreateLtiToolMutation`, `useUpdateLtiToolMutation` | Tools |
| `useGetPlatformInfoQuery` | The organization code for the JWKS URL |
| `useCheckDomainWhitelistQuery({ url })`, `useLazyCheckDomainWhitelistQuery` | The website check, returning `{ whitelisted }` (data-layer 2.7.0, in `@iblai/iblai-js` 4.8.0) |

All from `@iblai/iblai-js/data-layer`, with the `LtiAgentLink` and
`LtiAgentLinkStatus` types. There is no `iblai-api-*` REST twin for LTI
yet; the endpoints above are in the live schema.

## Step 5: Verify

Run `/iblai-vibe-ops-test` before telling the user the work is ready, and give
every page, control and state this skill added its own checkpoint — one Playwright
test titled `<ID> · …` in `e2e/journeys/`, listed in `e2e/coverage.json`;
`pnpm e2e:coverage` must pass:

1. `pnpm build` -- must pass with zero errors.
2. `pnpm test` -- vitest must pass.
3. Touch test `/agents/<uuid>/lti` in the browser as `/iblai-vibe-ops-test` says, signed in
   as an org admin: the switch and four sub-tabs render, and Tool Endpoints shows full
   `https://` URLs on your LMS host; read the console; check the phone width.
4. On 4.8.0 or later, open **Create LTI Tool** and type an Issuer: a line under it
   says whether users can open the agent from that LMS. With
   `https://canvas.instructure.com`, the LMS Website field appears instead. The SDK's
   Playwright helpers cover this: `expectToolWebsiteApproval`,
   `getToolWebsiteApprovalStatus` and `LTI_TEST_IDS.tools.lmsWebsiteInput`
   (`@iblai/iblai-js/playwright`).

## Important Notes

- **Keys and Tools are organization-wide**: changing them here changes them
  for every agent. Only the link is per agent.
- **Link creation is slow**: it builds an LMS course in the background; wait
  for Ready before sharing the Target Link URI.
- **Delete order**: remove or re-key a tool before deleting its key.
- **Website approval is ibl.ai's, not the tab's**: until the LMS's website is
  on ibl.ai's approved list, users can't open the agent from it, so a new tool
  for it can't be saved. Use the popup's Contact support link to ask for it.
  An existing tool stays editable while its Issuer is unchanged.
- **LTI tools are not agent tools**: the Tools sub-tab holds the
  organization's LMS registrations. The agent settings have had no Tools tab
  since `@iblai/iblai-js` 3.0.0; each capability has its own switch in one of
  the remaining tabs (`/iblai-vibe-agent-tool`).
- **Shared provider**: mount `AgentSettingsProvider` once at the layout
  level (`/iblai-vibe-agent` §1); do not wrap each tab.
- **Peer deps**: `sonner` and `@iblai/iblai-web-mentor`
  (`pnpm add sonner @iblai/iblai-web-mentor`).
- **Brand guidelines**: [BRAND.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/BRAND.md)
