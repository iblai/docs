# /iblai-vibe-agent-channels

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/agents/iblai-vibe-agent-channels/SKILL.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-agent-channels/SKILL.md). This page is generated — edit it in the repository, not here.

**Channels** let users message an agent from the chat apps they already use:
Telegram, WhatsApp, Microsoft Teams, Slack and SMS through Twilio. An admin
adds the organization's **channel accounts** (the bot or number users
message), turns channels on in the agent's **Channels** tab and chooses who
can message; each user links their chat-app account once with a code. The
SDK draws every screen; an app mounts three pages and switches on two props.
The first half of this page is what people see; the second half adds it to an
app of your own. The whole journey, step by step, with the REST calls:
[references/end-to-end.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/references/end-to-end.md).

![The agent's Channels tab: All Channels on, Telegram on for Only Users You Allow, Microsoft Teams connected but off, WhatsApp, Slack and Twilio SMS not set up](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-1-tab.png)

> **Common setup (brand, conventions, env files, verification):** see
> [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## What you get

- `AgentChannelsTab` (`/web-containers/next`): the agent's switch for all its
  channels, one row per channel (account, who can message, a switch, a gear),
  **Connect** and **Configure** dialogs, **Manage Channel Accounts**.
- `ChannelsTab` (`/web-containers`): the organization's channel accounts
  (add, edit, delete, Verified / Not Verified) and **Channels for All Agents**.
- `ConnectedAppsTab` (`/web-containers`): the user's linked chat-app
  accounts, **Link Account** with a code, **Unlink**.
- Two props: `showConnectedApps` (a **Channels** item in the user menu and a
  tab in the profile) and `showChannelLinks` on `Chat` (a **Channels** row in
  the composer's **+** menu).
- Needs `@iblai/iblai-js` 4.11.0 or later. vibe-starter ships none of it yet.

## Using channels

### 1. The organization's channel accounts (admins)

A **channel account** belongs to the organization, not to one agent: a
Telegram bot, a WhatsApp Business account, a Teams or Slack app, a Twilio
account. A Telegram, Teams or Slack account answers for one agent; a WhatsApp
or Twilio account can serve several, each agent with its own number. The page
lists each
with its channel and **Verified** or **Not Verified**; the switch in the
banner, **Channels for All Agents**, stops every agent answering on its
channels (accounts and each agent's settings are kept). The pencil edits an
account; the trash deletes it, unless an agent still uses it ("An agent is
still using this channel account. … disconnect {channel} first.").

![The organization's channel accounts: Telegram, WhatsApp and Teams Verified, Slack Not Verified; Channels for All Agents on](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-8-org-accounts.png)

**Add Channel Account**: pick the **Channel** (it can't be changed later),
follow **How to Get these Details**, give it a **Name** only your team sees,
and paste the values the steps name. Saving checks them with the provider
("Checking these details with {channel}. This can take a few seconds.").

- **Telegram**: in Telegram, open @BotFather, send `/newbot`, and paste the
  token it sends into **Access Token**. Nothing goes back to Telegram: the
  bot is connected when you turn Telegram on for an agent.
- **WhatsApp**: a Meta app with the WhatsApp product; paste the **Business
  Account ID**, a system user **Access Token** and the **App Secret**. After
  saving, paste the **Webhook URL** and **Verify Token** it shows into the
  app's WhatsApp webhook settings and subscribe to `messages`. Each agent
  then takes one of the account's **Phone Number IDs**. **Advanced** holds an
  optional **Reengagement Template** (sent instead of a reply after 24 hours
  of silence) and its **Template Language**.
- **Microsoft Teams** (App ID, App Password, Tenant ID), **Slack** (Bot User
  OAuth Token `xoxb-…`, Signing Secret) and **Twilio SMS** (Account SID, Auth
  Token) work the same way: paste, save, copy the **Webhook URL** back.

![Add Channel Account for Telegram: the three BotFather steps, Name and Access Token](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-9-add-telegram.png)

![Add Channel Account for WhatsApp: five steps, Business Account ID, Access Token, App Secret](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-10-add-whatsapp.png)

Secrets come back masked (`EAA*****pp`): leave a box blank to keep its
value; the eye shows it. **Copy to {channel}** lists what to paste on the
provider's side, each with **Copy**.

![Edit Channel Account for WhatsApp: masked Access Token and App Secret, Copy to WhatsApp with Webhook URL and Verify Token](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-11-edit-whatsapp.png)

### 2. The agent's Channels tab

The banner's switch, **All Channels**, is the agent's own: off, it answers on
no channel. Each row is a channel with its **Channel Account** ("Not Set Up"
until one is connected), **Who Can Message**, a gear and a switch. A notice
replaces the table's meaning when a wider switch is off: "Channels are off for
your organization…" or "Channels are off on this platform…".

**Turning a channel on** depends on the organization's accounts for it:

- **None**: **Add Channel Account** opens for that channel. Once it is
  saved and Verified, Telegram, Teams and Slack connect; WhatsApp and Twilio
  SMS go on to **Connect {channel}**.
- **One Verified Telegram, Teams or Slack account**: the channel connects at
  once as **Users in Your Organization**. The gear changes who can message.
- **WhatsApp or Twilio SMS, or several accounts**: **Connect {channel}**
  opens: pick the **Channel Account**, enter the **Phone Number ID**
  (WhatsApp) or **Phone Number** with its country code (Twilio SMS), and
  choose **Who Can Message this Agent**.
- **One account that is Not Verified**: its edit form opens to fix it
  first.

A Telegram, Teams or Slack account another agent uses is refused ("…
already connected to another agent. Add a new one for this agent.").

![Connect WhatsApp: Channel Account, Phone Number ID, Who Can Message this Agent](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-2-connect.png)

**Who can message**:

| Choice | Who gets a reply |
|---|---|
| **Users in Your Organization** | Any user of the organization. The first time, the agent sends them a code to enter under Channels. |
| **Only Users You Allow** | Only the users on **Allowed Users**. They also enter a code the first time. |
| **Anyone** | Anyone, without signing in. Choosing it also turns on the agent's **Allow Chat Without Signing In** (Settings › Discovery), after asking. |

**The gear** opens **Configure {channel}**: **General** (the account, who can
message, and **Disconnect**, which deletes this agent's allowed users, link
requests and conversations on that channel and keeps the account), then
**Allowed Users** (only for Only Users You Allow) and **Link Requests**.

![Configure Telegram, General: Acme Support Bot, Only Users You Allow, Connected with Disconnect](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-3-general.png)

![Choosing Anyone: Allow Chat Without Signing In?](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-6-anyone.png)

**Manage Channel Accounts** opens the organization's list (§1) in a dialog,
without leaving the agent.

![Manage Channel Accounts from the agent's tab](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-7-manage-accounts.png)

### 3. Allowed Users and Link Requests

**Allowed Users** takes the ID the chat app uses: a Telegram user ID (digits,
not the @username), a WhatsApp phone number with its country code, a Teams
`tenant:object` ID, a Slack `T…:U…` member ID. Users who linked their account
by messaging the agent join the list by themselves ("… linked their
account"); Teams users can be "Matched by work email". The trash icon asks
before it removes someone.

![Allowed Users for Telegram: two users who linked their account and one added by an admin](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-4-allowed-users.png)

**Link Requests** lists the codes the agent sent, filtered by **Status**:
Waiting (with "Expires in …" and **Dismiss**), Linked, Dismissed, Expired.
Codes last one hour, and a sender gets at most one code an hour: messages
in between get no reply. Once it ran out, the user messages the agent again.

![Link Requests: one code Waiting, expiring in 41 minutes](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-5-link-requests.png)

### 4. Users link their account

A user messages the bot; the agent replies with a code. Under **Channels**
(the user menu, or a page of its own) they choose **Link Account**, type the
code (capitals or not), and confirm "Link Your {channel} Account?". From then
on the agent knows who is writing; `/new` in that chat starts a new
conversation. **Unlink** removes the link. A Teams account can link by
itself through the user's work email.

![The user menu's Channels item](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-15-user-menu.png)

![Channels in the profile: Telegram, WhatsApp, and Microsoft Teams linked through the work email](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-12-profile-dialog.png)

![Link Account: the code K7QM2P](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-13-link-code.png)

![Link Your Telegram Account? with the account and the agent named](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-14-link-confirm.png)

A wrong or expired code says so; too many tries waits up to an hour.

### 5. From the chat

With `showChannelLinks`, the composer's **+** menu ends with **Channels**:
the apps this agent answers on for this user. An app the user already linked
opens the chat with the bot in a new tab (SMS only on a phone). Otherwise a
popup says what to do first ("Open Telegram and send any message." / "Text
+1… from your phone.") and links to **Channels**.

![The + menu: Channels with Telegram, WhatsApp and SMS](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-16-chat-menu.png)

![Chat on Telegram: Open Telegram and send any message, then Open in Telegram](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-17-chat-popup.png)

![Chat on SMS: Text the number from your phone](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/iblai-vibe-agent-channels-18-chat-sms.png)

The row is hidden for signed-out users, in embeds, on project pages, in
preview and when no app has a link to open.

## Adding channels to your app

### Prerequisites

- Auth and the chat in place (`/iblai-vibe-auth` and `/iblai-vibe-agent-chat`,
  or vibe-starter).
- `AgentSettingsProvider` around the agent routes (`/iblai-vibe-agent` §1).
- `@iblai/iblai-js` 4.11.0 or later. vibe-starter pins an older one: run
  `/iblai-vibe-ops-upgrade` first, then check with `pnpm why @iblai/iblai-js`.
- The store's `mentorReducer` / `mentorMiddleware`, which already carry the
  channels API (vibe-starter's store has them; nothing to add).
- A backend with channels (hosted `iblai.app` has them). Self-hosted: Data
  Manager 6.11.0 or later; the organization and agent switches need 6.18.0.
- A real agent UUID. Ask the user; never invent one.

### Step 1: Check Environment

Look for `iblai.env` in the project root with `PLATFORM`, `DOMAIN`, and
`TOKEN`. If it is missing, tell the user:
"You need an `iblai.env` with your platform configuration. Download the
template and fill in your values:
`curl -o iblai.env https://raw.githubusercontent.com/iblai/base/refs/heads/main/iblai.env`"

### Step 2: The agent's Channels tab

```tsx
// app/(app)/agents/[mentorId]/channels/page.tsx
"use client";

import { AgentChannelsTab } from "@iblai/iblai-js/web-containers/next";

export default function AgentChannelsPage() {
  return (
    <div className="flex h-full flex-col overflow-y-auto bg-white">
      <AgentChannelsTab />
    </div>
  );
}
```

`AgentChannelsTab` takes no props: it reads `tenantKey`, `mentorId`,
`username` and `enableRBAC` from `AgentSettingsProvider` and does its own
loading and saving. Add a **Channels** link to the layout's tab strip.

### Step 3: The organization's Channels page (admins)

```tsx
// app/(app)/admin/channels/page.tsx
"use client";

import { useState } from "react";
import { ChannelsTab } from "@iblai/iblai-js/web-containers";
import { resolveAppTenant } from "@/lib/iblai/tenant";

export default function AdminChannelsPage() {
  const [tenantKey] = useState(resolveAppTenant);
  if (!tenantKey) return null;

  return (
    <div className="mx-auto w-full max-w-5xl flex-1 overflow-auto px-4 py-8">
      <ChannelsTab tenantKey={tenantKey} />
    </div>
  );
}
```

In vibe-starter, `/admin/**` is already admin-only; list the page with the
other admin links in `app/(app)/layout.tsx`
(`{ key: 'channels', href: '/admin/channels', segment: 'admin' }`) and add
`Nav.channels` to each `messages/*.json`. An app that shows the SDK's
`Account` can pass `showChannels` instead, which adds a **Channels** tab for
admins.

### Step 4: The user's Channels

```tsx
// app/(app)/profile/channels/page.tsx
"use client";

import { useState } from "react";
import { ConnectedAppsTab } from "@iblai/iblai-js/web-containers";
import { resolveAppTenant, readTenants } from "@/lib/iblai/tenant";

export default function ProfileChannelsPage() {
  const [tenantKey] = useState(resolveAppTenant);
  const [organizationName] = useState(() => {
    const name = readTenants().find((t) => t.key === tenantKey)?.platform_name;
    return typeof name === "string" ? name : "";
  });
  if (!tenantKey) return null;

  return (
    <div className="mx-auto w-full max-w-4xl flex-1 overflow-auto px-4 py-8">
      <ConnectedAppsTab org={tenantKey} organizationName={organizationName} />
    </div>
  );
}
```

Then pass `showConnectedApps` to `UserProfileDropdown` (vibe-starter:
`components/navbar/user-profile-button.tsx`). The menu gains **Channels**,
which opens the profile dialog on that tab. `Profile` takes the same prop.

### Step 5: Channels in the chat

In the page that mounts `Chat` (vibe-starter: `app/(app)/page.tsx`), add one
entry to `chatConfig` and one prop:

```tsx
const chatConfig: ChatConfig = {
  // …the entries already there
  openConnectedApps: () => router.push("/profile/channels"),
};

<Chat
  // …the props already there
  showChannelLinks
/>
```

`showChannelLinks` is off by default. Without `openConnectedApps` the popup
says "enter it under Channels in your profile" instead of linking there.

The **+** menu stays disabled until the app reports the agent's permissions
loaded. If the page doesn't call it yet, add `useAgentChatPermissions`
(vibe-starter ships it in `lib/iblai/use-agent-chat-permissions.ts`; other
apps copy it from `/iblai-vibe-workflow`) after `tenantKey`, `mentorId` and
`username` are known:

```tsx
import { useAgentChatPermissions } from "@/lib/iblai/use-agent-chat-permissions";

useAgentChatPermissions(tenantKey, mentorId || undefined, username);
```

### Step 6: Customize Labels (Optional)

The text comes from the SDK's catalogue: `agentChannelsTab.*`,
`agentChannelAccess.*` (Allowed Users, Link Requests), `channelBots.*` (the
accounts and their dialog) and `connectedApps.*`, changed through
`WebContainersI18nProvider`'s `messages`. The chat's popup and menu row take
`Chat`'s `labels`: `chatOnChannels.*` and `chatComposer.channels`.

### Step 7: Use MCP Tools for Customization

```
get_component_info("AgentChannelsTab")
get_component_info("ChannelsTab")
get_component_info("ConnectedAppsTab")
get_api_query_info("useListAgentChannelLinksQuery")
```

### Step 8: Verify

Run `/iblai-vibe-ops-test` before telling the user the work is ready, and give
every page, control and state this skill added its own checkpoint — one Playwright
test titled `<ID> · …` in `e2e/journeys/`, listed in `e2e/coverage.json`;
`pnpm e2e:coverage` must pass. In vibe-starter, `pnpm test` fails until each
new page is visited by a journey:

```ts
// e2e/journeys/channels.journey.spec.ts
import { type Page } from '@playwright/test';
import { appHost, test, expect } from './helpers';

const agentId = process.env.E2E_AGENT_ID || process.env.NEXT_PUBLIC_DEFAULT_AGENT_ID;

async function open(page: Page, path: string) {
  await page.goto(`${appHost}${path}`);
  await expect(page).toHaveURL((url) => url.pathname === path, { timeout: 15_000 });
}

test.describe('channels journey', () => {
  test('C1 · /admin/channels lists the channel accounts', async ({ page }) => {
    await open(page, '/admin/channels');
    await expect(page.getByTestId('channel-bots-tab')).toBeVisible({ timeout: 30_000 });
  });

  test("C2 · the agent's Channels tab shows the channels", async ({ page }) => {
    test.skip(!agentId, 'set E2E_AGENT_ID in e2e/.env.development');
    await open(page, `/agents/${agentId}/channels`);
    await expect(page.getByTestId('agent-channels-tab')).toBeVisible({ timeout: 30_000 });
  });

  test('C3 · /profile/channels offers Link Account', async ({ page }) => {
    await open(page, '/profile/channels');
    await expect(page.getByTestId('connected-apps-link-open')).toBeVisible({ timeout: 30_000 });
  });
});
```

Add the journey to `e2e/coverage.json` (`"spec": "journeys/channels.journey.spec.ts"`,
the three `page.tsx` paths in `sourceFiles`, checkpoints C1–C3, and the
`summary` totals), one row per checkpoint in `e2e/COVERAGE.md`, and put a
real agent UUID in `e2e/.env.development` as `E2E_AGENT_ID`. Then:

1. `pnpm build`, `pnpm test` and `pnpm e2e:coverage` pass.
2. Touch test as `/iblai-vibe-ops-test` says, signed in as an org admin:
   open `/admin/channels`, add a Telegram account with a bot token from
   @BotFather (it shows **Verified**); open `/agents/<uuid>/channels` and turn
   Telegram on: with that one account it connects at once as **Users in Your
   Organization**. Message the bot from Telegram: it replies
   with a code. Enter it at `/profile/channels`, confirm, and message again:
   the agent answers. Open the chat's **+** › **Channels** › **Telegram**.
   Read the console; check the phone width.

## Props

| Component | Prop | Type | Description |
|---|---|---|---|
| `AgentChannelsTab` | — | — | Reads the agent from `AgentSettingsProvider` |
| `ChannelsTab` | `tenantKey` | `string` | The organization (required) |
| | `canCreate` | `boolean` | Shows **Add Channel Account** (default `true`; a refused save says so) |
| | `showOrganizationSwitch` | `boolean` | **Channels for All Agents** in the banner, for admins (default `true`) |
| | `bannerText` | `string` | Replaces the banner's sentence |
| | `onBotSaved` | `(bot: ChannelCredential) => void` | After each save that reached the server; check `verified` |
| | `describeInUse` | `(bot) => string \| undefined` | Replaces the "still in use" sentence |
| `ConnectedAppsTab` | `org` | `string` | The organization whose agents the user chats with (required) |
| | `organizationName` | `string` | Named in the banner; left out when empty |
| `Chat` | `showChannelLinks` | `boolean` | The **+** menu's **Channels** row (default `false`) |
| `ChatConfig` | `openConnectedApps` | `() => void` | Where the popup's **Channels** link goes |
| `UserProfileDropdown`, `UserProfileModal`, `Profile` | `showConnectedApps` | `boolean` | The user's **Channels** item and tab (default `false`) |
| `Account`, `UserProfileDropdown`, `UserProfileModal`, `PlatformAccountSheet` | `showChannels` | `boolean` | The organization's **Channels** tab, for admins (default `false`) |

## Related Exports

- `@iblai/iblai-js/web-containers/next`: `AgentChannelsTab`.
- `@iblai/iblai-js/web-containers`: `ChannelsTab`, `ConnectedAppsTab`,
  `ChannelBotDialog` (the add / edit dialog on its own: `open`,
  `onOpenChange`, `org`, `catalog`, `credential?`, `fixedChannel?`,
  `defaultName?`, `notice?`, `onSaved?`) and their `…Props` types.
- `@iblai/iblai-js/data-layer`: `channelsApiSlice` and its hooks (catalog,
  accounts, agent channels, allowed users, link requests, linked accounts,
  chat links, the organization switch: the list is in the reference), the
  helpers `getChannelsErrorStatus`, `getChannelsErrorDetail`,
  `getChannelsFieldErrors`, `isChannelPairingExpired`, and the types
  `ChannelCatalogEntry`, `ChannelCredential`, `AgentChannel`,
  `ChannelAllowEntry`, `ChannelPairingRequest`, `ChannelIdentity`,
  `AgentChannelLink`.

## How it saves

All on the DM API (`https://api.iblai.app/dm`), with the `iblai-org` header;
lists are `{count, next_page, previous_page, results}`.

| Action | Request |
|---|---|
| The catalog of channels | `GET /v1/channels` |
| Accounts: list, add, edit, delete | `GET`/`POST /v1/channels/credentials`, `GET`/`PATCH`/`DELETE …/credentials/{id}` (`?unmask=true` for the eye; `409` while an agent uses it) |
| Channels for All Agents | `GET`/`PATCH /v1/channels/settings` `{enabled}` |
| The agent's channels: list, connect, change, disconnect | `GET`/`POST /v1/agents/{agent_id}/channels`, `GET`/`PATCH`/`DELETE …/channels/{channel}` |
| All Channels (the agent) | `PUT …/mentors/{agent_id}/settings/` with `{disable_channels}` |
| Allowed Users | `GET`/`POST …/channels/{channel}/allow-entries`, `DELETE …/allow-entries/{entry_id}` |
| Link Requests | `GET …/channels/{channel}/pairings?status=`, `DELETE …/pairings/{pairing_id}` |
| Linked accounts | `GET`/`POST /v1/channels/identities` (`iblai-user` header), `POST …/identities/preview` `{code}`, `DELETE …/identities/{id}` |
| The chat's Channels row | `GET /v1/agents/{agent_id}/channels/links` |

Bodies, statuses and every field:
[references/end-to-end.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-channels/references/end-to-end.md).

## Important Notes

- **Permissions**: with `enableRBAC`, the tab asks for
  `/mentors/{mentor_id}/channels/` (and one path per channel: `read`,
  `write`, `delete`, `access_list`, `access_create`, `access_delete`),
  `/channel-routing/#action` (connect, change the account or address, choose
  Anyone) and `/channel-credentials/#list` / `#create`. Without it every
  control shows and the server refuses what the user may not do.
- **Accounts and agents**: a Telegram, Teams or Slack account serves one
  agent, so give each agent its own bot. WhatsApp and Twilio accounts can be
  shared, each agent with its own number.
- **Anyone means guests**: it turns on chat without signing in for the agent
  everywhere it is shared, not only on that channel.
- **The reference app**: the ibl.ai OS mounts the same three surfaces
  ([iblai/os#765](https://github.com/iblai/os/pull/765)).
- **Shared provider**: mount `AgentSettingsProvider` once at the layout
  (`/iblai-vibe-agent` §1); do not wrap each tab.
- **Brand guidelines**: [BRAND.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/BRAND.md)
