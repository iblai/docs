# /iblai-vibe-agent-approvals

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/agents/iblai-vibe-agent-approvals/SKILL.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-agent-approvals/SKILL.md). This page is generated — edit it in the repository, not here.

**Approvals** decide whether an agent asks before it acts. In **Ask Me** the
chat pauses before the agent changes a file, runs a command, searches the
web, uses a connected app or takes another action, and the user chooses
**Allow**, **Always Allow** or **Deny**;
the agent can also stop to ask a question with choices. In **Automatic** it
goes ahead. Admins set the agent's default in its **Approvals** tab; each
user can switch a chat under the message box. The SDK chat draws all of the
chat side; an app mounts one tab. The first half of this page is what people
see; the second half adds the tab to an app of your own.

![A command waiting for approval: Allow, Always Allow this Command, Deny, and the waiting line above the message box](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-6-approval.png)

> **Common setup (brand, conventions, env files, verification):** see
> [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## What you get

- In the SDK `Chat` (`@iblai/iblai-js/web-containers/next`), with no code of
  your own: the **Approvals** control under the message box, approval and
  question cards in the reply, the waiting line, and a turn that comes back
  after a reload.
- `AgentApprovalsTab`: the agent's default mode, **Let Users Choose
  Automatic**, and **Allowed Without Asking**, the actions it takes without
  asking even in Ask Me.
- **Needs approvals turned on for the organization** (ibl.ai turns it on;
  it is off by default). Until then the chat shows no control or card, and
  the tab saves but says the settings have no effect yet.

## Using approvals

### 1. What asks, and what never does

In Ask Me the agent asks before nearly every action of its own: saving,
changing or deleting a **file**; **running a command** or sharing a file from
its virtual machine; running code; **searching or fetching the web**; making
an image or a video; searching its documents; marking a lesson complete;
filing a support ticket; Google Docs, Slides and Calendar; building a
course; and **every tool of a connected app** (MCP). Reading files, memory,
grading and asking the user a question never ask, nor do tools the app runs
itself (client tools, such as Cowork's). Actions on the tab's **Allowed
Without Asking** list skip the card in every chat. Automatic asks for
nothing.

### 2. Choosing a mode in the chat

The **Approvals** control sits under the message box: **Ask Me** (a hand)
or **Automatic** (a lightning bolt). The choice holds for this chat only and
rides with the next message. A chat can always switch to Ask Me. Automatic is
locked ("This agent always asks first.") only when the agent starts chats in
Ask Me and its **Let Users Choose Automatic** is off; an agent that starts in
Automatic always lets users come back to it.

![The Approvals control open: Ask Me checked, Automatic below it](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-5-modes.png)

![Automatic locked: This agent always asks first.](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-12-locked.png)

The control is hidden for signed-out users, in compact chats, before the
chat has a session, while the next turn goes somewhere approvals don't reach
(Cowork, a model on the device, the desktop app offline), and when the host
puts its own control in that place (the desktop app's Code mode does).

### 3. An approval card (Ask Me)

The card is titled "{agent} needs your permission" and says what the agent
wants: "Run this command", "Save this file", "Change this file", "Delete
this file", "Use {tool} from {server}" for a connected app, with the command
or the arguments under it.

- **Allow** runs it once, and the reply carries on in the same bubble.
- **Always Allow this Command** (a command) or **Always Allow in this Chat**
  (anything else) also stops asking for that action in this chat. It shows
  only when users may choose Automatic and the action can be remembered.
- **Deny** opens "Tell the agent what to do instead (optional)" with **Deny**
  and **Back**; the agent reads the note and carries on without the action.

While a turn waits, the message box keeps your draft but won't send: "The
agent is waiting for your answer above. Use the stop button to end this
turn." Stop ends the turn instead.

![Deny with a note: Tell the agent what to do instead](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-7-deny.png)

![After Allow: the command ran and the reply carried on](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-8-allowed.png)

**Several requests at once.** Each decided card folds to one line ("Run this
command · Allowed") with **Change**, and **Send** goes once every request is
decided; **Allow All** appears while two or more are undecided.

![Two requests: the command Allowed, a GitHub tool waiting, Send](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-9-several.png)

### 4. A question card

"{agent} needs your answer": each question with its choices (radio buttons,
or check boxes for up to 4 answers), and **Other** with "Type your answer"
when the agent allows free text. **Send** is on once every question has an
answer.

![A question: which branch to test, with three choices and Other](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-10-question.png)

### 5. Automatic

No card and no waiting line: the agent runs the command and replies.

![Automatic: the tests ran without asking; the control shows Automatic](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-11-automatic.png)

### 6. Reloads, expiry and phones

- A waiting turn survives a reload: the cards come back in a bubble of their
  own, and the agent picks up when you answer.
- An unanswered request expires: "This request expired."
- Toasts cover the edge cases: "This request is no longer waiting for an
  answer.", "This agent always asks first, so this chat stays on Ask Me."
- On a phone the buttons wrap and long arguments scroll inside the card.

![An approval card on a phone](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-13-phone.png)

### 7. The Approvals tab (admins)

- **Approvals**: **Automatic** or **Ask Me**, how new chats with this agent
  start.
- **Let Users Choose Automatic**: whether users of an Ask Me agent may
  switch a chat to Automatic, and whether cards offer **Always Allow**.
- **Allowed Without Asking**: the actions the agent takes without asking,
  even in Ask Me (up to 100), each with what it applies to: "Any Use",
  "Commands Matching `pytest tests/unit/*`", or "Connector: GitHub". The trash icon
  asks before it removes one.

Every change saves at once ("Approvals settings updated").

![The Approvals tab: Ask Me, Let Users Choose Automatic on, four allowed actions](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-1-tab.png)

**Add Action** opens a dialog: a **Connector** (when the agent has connected
apps) and an **Action**, grouped by feature (Files, Virtual Machine, Web
Search, and the other tools the agent has on). **Run a Command** adds a
**Command Pattern**: `*` matches any text, empty allows every command, and a
command with `;`, `&`, `|`, `<`, `>`, `$(`, a backtick or a line break never
matches. Picking a
connector lists its tools; only admins can list them, and when they can't be
listed the field takes the tool's exact name.

![Add Action: Run a Command with the pattern python scripts/forecast.py *](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-2-add-command.png)

![Add Action: the GitHub connector's tools](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-3-add-connector.png)

![Delete Action: In Ask Me, the agent will ask again before it does this.](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-agent-approvals/iblai-vibe-agent-approvals-4-delete.png)

## Adding approvals to your app

### Prerequisites

- Auth and the chat in place (`/iblai-vibe-auth` and `/iblai-vibe-agent-chat`,
  or vibe-starter).
- `AgentSettingsProvider` around the agent routes (`/iblai-vibe-agent` §1).
- `@iblai/iblai-js@^4.3.0` (resolves `@iblai/web-containers` 3.3.0). Check
  with `pnpm why @iblai/web-containers`.
- Approvals on for the organization (ask ibl.ai), and agents whose tools
  run on the platform: files, commands in a virtual machine
  (`/iblai-vibe-agent-sandbox`), connected apps (`/iblai-vibe-agent-mcp`).
- A real agent UUID. Ask the user; never invent one.

### Step 1: Check Environment

Look for `iblai.env` in the project root with `PLATFORM`, `DOMAIN`, and
`TOKEN`. If it is missing, tell the user:
"You need an `iblai.env` with your platform configuration. Download the
template and fill in your values:
`curl -o iblai.env https://raw.githubusercontent.com/iblai/base/refs/heads/main/iblai.env`"

### Step 2: The chat needs nothing

The SDK `Chat` asks for approvals on every turn, shows the control and the
cards, and restores a waiting turn by itself. vibe-starter's home chat has it
as shipped. Two things change it:

- `slots.composerActionControls` replaces the chat's own Approvals control
  (the desktop app passes Code mode's there). The cards still show.
- A custom chat on `useAdvancedChat` (`@iblai/iblai-js/web-utils`) passes
  `interrupts: true`, calls `useRestorePendingTurn`, draws its own cards from
  `usePendingTurn` with `answerInterrupts` and `cancelInterruptedTurn`, maps
  `onInterruptNotice` to toasts, and keeps the user's mode with
  `setSessionPermissionMode` (an `ApprovalsModeButton` with `lockedModes`
  draws the control). Without that, an agent in Ask Me
  refuses the actions it would have asked about.

### Step 3: Mount `AgentApprovalsTab`

```tsx
// app/(app)/agents/[mentorId]/approvals/page.tsx
"use client";

import { AgentApprovalsTab } from "@iblai/iblai-js/web-containers/next";

export default function AgentApprovalsPage() {
  return (
    <div className="flex h-full flex-col overflow-y-auto bg-white">
      <AgentApprovalsTab />
    </div>
  );
}
```

The tab reads `tenantKey`, `mentorId` and `username` from
`AgentSettingsProvider`, and does its own loading and saving. It needs the
store's `mentorReducer` / `mentorMiddleware` and `mcpApiSlice`, which
vibe-starter's store has. `AgentApprovalsTab` is exported from
`/web-containers/next` only.

### Step 4: Customize Labels (Optional)

The tab's text comes from the SDK's catalogue (`agentApprovalsTab.*`);
change it through `WebContainersI18nProvider`'s `messages`. The chat side
takes `Chat`'s `labels`: `chatInterruptCards.*` (the cards and their
toasts), `chatApprovalsControl.*` (the control) and `composer.awaitingInput`
(the waiting line).

### Step 5: Use MCP Tools for Customization

```
get_component_info("AgentApprovalsTab")
get_component_info("ApprovalsModeButton")
get_hook_info("usePendingTurn")
```

### Step 6: Verify

1. `pnpm build` and `pnpm test` pass.
2. Touch test as `/iblai-vibe-ops-test` says, signed in as an org admin on
   an organization with approvals on: open `/agents/<uuid>/approvals`, set
   **Ask Me**, add **Run a Command** with a pattern, then ask the agent in
   chat to run a command that doesn't match. A card appears; try **Deny**
   with a note, then **Allow**. Switch the chat to Automatic and ask again:
   no card. Reload while a card waits: it comes back. Read the console;
   check the phone width.

## `<AgentApprovalsTab>` Props

Import from `@iblai/iblai-js/web-containers/next`.

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `tenantKey`, `mentorId`, `username` | `string` | No | Override the identity from `AgentSettingsProvider` |
| `executeGatedAction` | `(fn: () => unknown) => unknown` | No | Wrap each save, as the other tabs allow |
| `enableRBAC`, `rbacPermissions` | `boolean`, `object` | No | Accepted like the other tabs; locks follow the settings' own field permissions |

## Related Exports

- `@iblai/iblai-js/web-containers/next`: `AgentApprovalsTab`,
  `AgentApprovalsTabProps`, and `ApprovalsModeButton` (the control the chat
  and Code mode share; `testIdPrefix`, `lockedModes`).
- `@iblai/iblai-js/web-utils`: `usePendingTurn`, `useRestorePendingTurn`,
  `useSessionPermissionMode`, `setSessionPermissionMode`,
  `effectivePermissionMode`, and `useChat` /
  `useAdvancedChat` with `interrupts`, `onInterruptNotice`,
  `answerInterrupts` and `cancelInterruptedTurn`.
- `@iblai/iblai-js/data-layer`: the types `ToolPermissionMode`,
  `ToolPermissionRule`, `ChatInterrupt`, `ToolApprovalInterrupt`,
  `QuestionInterrupt`, `InterruptDecision`; `useGetSessionInterruptsQuery`,
  `useVerifyMcpServerMutation`.

## How it saves

Under `/api/ai-mentor/orgs/{org}/users/{username}/`:

| Action | Request |
|---|---|
| Load the tab | `GET mentors/{uuid}/settings/` (plus `GET mcp-servers/?mentor_unique_id=…&include_global=true` when the agent has connectors) |
| **Approvals** | `PUT mentors/{uuid}/settings/` with `{tool_permission_mode}` (`manual` or `auto`) |
| **Let Users Choose Automatic** | The same PUT with `{allow_user_tool_permission_change}` |
| **Add Action** / delete | The same PUT with the whole `tool_permission_rules` list (`{tool, command?}` or `{tool, server?}`) or `tool_permission_exempt_tools` |
| A connector's tools | `POST mcp-servers/{id}/verify/` (admins) |

Each PUT carries one field, one at a time.

## Platform data

The chat's side runs on its socket: a paused turn arrives as an `interrupt`
frame (a `turn_id`, `expires_at` and the requests), and the answer goes back
as a `resume` with the decisions, or a cancel. After a reload the chat reads
`GET /v1/sessions/{session_id}/interrupts` on the DM API, which returns the
waiting turn or `{"turn_id": null, "interrupts": []}`. The user's per-chat
mode is kept in the browser and sent with each message. REST for chat
sessions (it does not cover these frames yet):
[agent-session](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-api-agent-session/SKILL.md).

## Important Notes

- **Two kinds of approvals**: Code mode in the desktop app has its own
  Approvals, cards and setting (`/iblai-vibe-os-agent-code-mode`); this one
  governs the agent's actions on the platform. The two never show together.
- **The organization switch comes first**: with it off, nothing shows in the
  chat and the tab says "Approvals aren't turned on for your organization
  yet, so these settings have no effect for now."
- **Connected apps**: an allowed connector tool is matched by the tool's
  name and the connector's name.
- **Shared provider**: mount `AgentSettingsProvider` once at the layout
  (`/iblai-vibe-agent` §1); do not wrap each tab.
- **Brand guidelines**: [BRAND.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/BRAND.md)
