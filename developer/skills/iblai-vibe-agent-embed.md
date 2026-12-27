# /iblai-vibe-agent-embed

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/agents/iblai-vibe-agent-embed/SKILL.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-agent-embed/SKILL.md). This page is generated — edit it in the repository, not here.

Add the agent **Embed tab** -- a comprehensive embed configuration
interface with CSS/JS editors, custom floating bubble styling, visibility
controls, shareable links, and an embedded agent preview iframe. This is
one tab in the wider agent-settings family. All tabs share the same
`AgentSettingsProvider` wrapper.

![Embed Tab](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-embed/iblai-vibe-agent-embed.png)

**Website URL** (`@iblai/iblai-js` 4.8.0 and later) -- when **Who Can
Chat?** is Authenticated Users, the tab asks for the website the agent will
be embedded on, and **Get Token** creates that site's sign-in redirect
token. Only websites ibl.ai has approved can show the agent and receive the
sign-in redirect, so once typing pauses a line under the field says whether
users can sign in there: "Users can sign in to this agent on this website."

![Embed tab -- an approved Website URL](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-embed/iblai-vibe-agent-embed-2-website-approved.png)

A site that isn't approved reads "Users can't sign in to this agent on this
website yet." with **Contact support to approve it.**, a pre-filled email
naming the website, the agent and the organization. It goes to
`supportEmail`, else the organization's `support_email`, else ibl.ai
support. The line only warns: the tab doesn't block **Get Token** on it.
A check that fails reads "We couldn't check this address." with **Try
Again**, and a Get Token error takes the line's place. The check is the
same public request the LTI tab makes (`/iblai-vibe-agent-lti`).

![Embed tab -- a Website URL that isn't approved](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-embed/iblai-vibe-agent-embed-3-website-not-approved.png)

> **Common setup (brand, conventions, env files, verification):** see [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## Prerequisites

- Auth must be set up first (`/iblai-vibe-auth`)
- MCP server + skills configured (`@iblai/mcp` in `.mcp.json`)
- `AgentSettingsProvider` must wrap the route (see `/iblai-vibe-agent-setting`
  Step 2 if not already set up)
- Ask the user for a real `mentorId` (agent UUID). Do NOT invent one.
- For the website check under Website URL, `@iblai/iblai-js` 4.8.0 or later
  (`@iblai/web-containers` 3.8.0). vibe-starter's lockfile still installs
  4.3.0, which has the tab without the check: upgrade with
  `/iblai-vibe-ops-upgrade`.

## Step 1: Check Environment

Before proceeding, check for an `iblai.env` in the project root. Look for
`PLATFORM`, `DOMAIN`, and `TOKEN` variables. If the file does not exist or
is missing these variables, tell the user:
"You need an `iblai.env` with your platform configuration. Download the
template and fill in your values:
`curl -o iblai.env https://raw.githubusercontent.com/iblai/base/refs/heads/main/iblai.env`"

## Step 2: Mount `AgentEmbedTab`

`AgentEmbedTab` has three required props: `urls`, `CopyCodeBlock`, and
`visibilityOptions`. These are host-provided because they depend on
the deployment environment and the host app's UI library.

```tsx
// app/(app)/agents/[mentorId]/embed/page.tsx
"use client";

import {
  AgentEmbedTab,
  type EmbedUrlConfig,
  type VisibilityOption,
} from "@iblai/iblai-js/web-containers/next";

const urls: EmbedUrlConfig = {
  dmUrl: process.env.NEXT_PUBLIC_API_BASE_URL ?? "",
  axdUrl: process.env.NEXT_PUBLIC_API_BASE_URL ?? "",
  mentorIframeUrl: typeof window !== "undefined" ? window.location.origin : "",
  authUrl: process.env.NEXT_PUBLIC_AUTH_URL ?? "",
  // The preview frame opens this path on your app. The default,
  // /platform/{org}/{agent}, is the OS's route; vibe-starter chats at /?agent=.
  getMentorPageUrl: (_tenantKey, mentorId) => `/?agent=${encodeURIComponent(mentorId)}`,
};

// Values are the agent's `mentor_visibility`, as the platform stores it.
const visibilityOptions: VisibilityOption[] = [
  { label: "Administrators", value: "viewable_by_tenant_admins" },
  { label: "Users", value: "viewable_by_tenant_students" },
  { label: "Anyone", value: "viewable_by_anyone" },
];

function CopyCodeBlock({ code }: { code: string }) {
  return (
    <pre className="overflow-auto rounded bg-gray-100 p-3 text-xs">
      <code>{code}</code>
    </pre>
  );
}

export default function AgentEmbedPage() {
  return (
    <div className="flex h-full flex-col bg-white">
      <AgentEmbedTab
        urls={urls}
        CopyCodeBlock={CopyCodeBlock}
        visibilityOptions={visibilityOptions}
      />
    </div>
  );
}
```

The preview beside the form opens `getMentorPageUrl(org, agent)` on your
app's origin. Without it the tab opens `/platform/{org}/{agent}`, the OS's
route, which vibe-starter doesn't have. Point it at the page in your app
that chats with the agent (`/?agent=<uuid>` in vibe-starter). The
`visibilityOptions` values are the agent's `mentor_visibility` as the
platform stores it (`viewable_by_tenant_admins`,
`viewable_by_tenant_students`, `viewable_by_anyone`); only the labels are
yours.

## Step 3: Customize Labels (Optional)

```tsx
import { AgentEmbedTab } from "@iblai/iblai-js/web-containers/next";

<AgentEmbedTab
  urls={urls}
  CopyCodeBlock={CopyCodeBlock}
  visibilityOptions={visibilityOptions}
  labels={{
    header: { title: "Embed your mentor" },
  }}
/>;
```

## Step 4: Use MCP Tools for Customization

```
get_component_info("AgentEmbedTab")
get_component_info("AgentSettingsProvider")
```

## `<AgentEmbedTab>` Props

Import from `@iblai/iblai-js/web-containers/next`.

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `urls` | `EmbedUrlConfig` | Yes | URL config: `{ dmUrl, axdUrl, mentorIframeUrl, authUrl, getMentorPageUrl? }`; `getMentorPageUrl(tenantKey, mentorId)` returns the preview's path |
| `CopyCodeBlock` | `ComponentType<{ code: string }>` | Yes | Renders code snippets with copy support |
| `visibilityOptions` | `VisibilityOption[]` | Yes | Options for the visibility dropdown |
| `labels` | `DeepPartial<EmbedTabLabels>` | No | Override user-visible strings |
| `ssoProviders` | `SsoProvider[]` | No | SSO provider list for embed auth config |
| `isSsoProvidersError` | `boolean` | No | Whether SSO providers failed to load (defaults to `true`) |
| `supportEmail` | `string` | No | Where the tab's support links write to (asking for Custom JavaScript, and from 4.8.0 the website check's Contact support). Defaults to the organization's `support_email` |

## Related Exports

From `@iblai/iblai-js/web-containers/next`:

- `AGENT_EMBED_TAB_LABELS` -- the default agent-facing label bundle.
- `EmbedTabLabels` -- type for the full label bundle.
- `EmbedUrlConfig` -- type for the `urls` prop.
- `VisibilityOption` -- type for visibility dropdown entries.
- `SsoProvider` -- type for SSO provider entries.

From `@iblai/iblai-js/web-containers` (not `/next`), 4.8.0 and later:
`WebsiteApprovalStatus` and `useWebsiteApproval`, the same line for a
website field of your own. The OS puts it under its own Embed tab's
Website URL; props and states are in `/iblai-vibe-agent-lti`.

## Step 5: Verify

Run `/iblai-vibe-ops-test` before telling the user the work is ready, and give
every page, control and state this skill added its own checkpoint — one Playwright
test titled `<ID> · …` in `e2e/journeys/`, listed in `e2e/coverage.json`;
`pnpm e2e:coverage` must pass:

1. `pnpm build` -- must pass with zero errors
2. `pnpm test` -- vitest must pass
3. Touch test `/agents/<id>/embed` in the browser as `/iblai-vibe-ops-test` says: open it,
   use every control this skill added, read the console, check the phone width.
   The preview shows your app's chat, not a 404, and Who Can View? shows a value.
4. On 4.8.0 or later, set Who Can Chat? to Authenticated Users and type a Website
   URL: a line under it says whether users can sign in to the agent on that site.

## Important Notes

- **Redux store**: Must include `mentorReducer` and `mentorMiddleware`
- **`initializeDataLayer()`**: 5 args (v1.2+)
- **`@reduxjs/toolkit`**: Deduplicated via webpack aliases in `next.config.ts`
- **Peer deps**: `sonner` and `@iblai/iblai-web-mentor` must be installed
  (`pnpm add sonner @iblai/iblai-web-mentor`)
- **Shared provider**: `AgentSettingsProvider` must wrap the route at a
  layout level. See `/iblai-vibe-agent-setting` Step 2 for the full snippet.
- **Required props**: Unlike most tabs, `AgentEmbedTab` requires three props
  (`urls`, `CopyCodeBlock`, `visibilityOptions`) because they are
  host-specific.
- **Brand guidelines**: [BRAND.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/BRAND.md)
