# /iblai-vibe-workflow

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/agents/iblai-vibe-workflow/SKILL.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-workflow/SKILL.md). This page is generated — edit it in the repository, not here.

Add **agent workflows** -- multi-step flows that start from one agent and
route, branch, loop and set state. Two SDK components mount the whole
feature:

- **`WorkflowsList`** — the organization's workflows: search, status (Active
  / Draft), **Create Workflow**. It is opened from an agent, whose id seeds
  the Agent step of every workflow created there — the list itself is the
  same for every agent.
- **`WorkflowEditor`** — the editor: a step sidebar (Core / Logic / Data,
  plus Tools for File Search), the canvas, the step settings panel,
  workflow variables, a **Classifier** step with **Try**, keyboard
  shortcuts, a **Warnings and Errors** banner whose lines open the step
  they are about, inline rename, **Save**, **Publish**, **Activate /
  Deactivate / Delete**, and a **Preview** chat that runs the workflow.

![Workflow editor — a Classifier routing to four agents, the step sidebar (Core, Tools, Logic, Data), Unpublished changes, the header actions](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow.png)

![Workflows list — search, status (Active / Draft), Create Workflow](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-list.png)

![A new workflow — Start → Agent → End and no banner; End has an input point but no outputs, and its panel says it replies with whichever ran last](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-new.png)

![Classifier step — Answer Type, Model, Instructions with placeholders, Categories with their answers](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-panel-classifier.png)

![Classifier step, lower half — Output Variable, Advanced (Input, chat history, Confidence Threshold, When Unsure, Examples), and a Try on a sample message](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-classifier-try.png)

![Agent step — Instructions with Insert Variable or Step open (the user's message, variables, earlier steps), the agent's model and Tools switches](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-panel-agent.png)

![If / Else step — case names and conditions, the expression hint, Step IDs](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-panel-if-else.png)

![File Search step, where the backend runs it — Dataset with Change, Max Results, a Query with a placeholder; its card has Delete but no Copy](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-panel-file-search.png)

![File Search Dataset picker — Change opens the workflow's own agent's Datasets tab, with the document the step searches highlighted](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-file-search-picker.png)

![Publish refused — Warnings and Errors lists the backend's errors (red), warnings (amber) and steps nothing reaches (grey); each line about a step opens it](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-problems.png)

![Published with steps nothing reaches — the Not Connected banner, opened from its header, lists them in grey; the workflow is Active](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-not-connected.png)

![A step copied and pasted with ⌘C / ⌘V; the toolbar tooltips name each shortcut (Undo ⌘Z)](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-shortcuts.png)

![Preview — the workflow answers in a chat beside the canvas](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/agents/iblai-vibe-workflow/iblai-vibe-workflow-preview.png)

> **Common setup (brand, conventions, env files, verification):** see [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## Related surfaces

- **`/iblai-vibe-agent-chat`** — the chat transport (`axdToken`, `baseWsUrl`,
  `redirectToAuthSpa`) the editor's Preview reuses; take the same values.
- **`/iblai-vibe-agent-setting`** — an Agent step's gear opens that agent's
  settings; wire `onOpenAgentSettings` to your settings route.
- **`/iblai-vibe-navbar`** — where the side-menu entry goes.

## Prerequisites

- Auth must be set up first (`/iblai-vibe-auth`)
- MCP server + skills configured (`@iblai/mcp` in `.mcp.json`)
- `@iblai/iblai-js` 3.6.0 or later for the builder that stays quiet while
  you build (see Saving, validating, publishing); vibe-starter ships `^3.6.0`.
- An agent to open the list from (`mentorId`): every new workflow is
  **Start → Agent → End** with the Agent step bound to it, and backend
  6.1.0 and later report nothing to fix in it. The list is organization-wide.
- A signed-in user: the editor loads each Agent step's settings by
  `username` and stays on its spinner without one.
- `workflowsApiSlice` registered in the Redux store (Step 3) — it is **not**
  part of `mentorReducer`.

## Step 1: Check Environment

Before proceeding, check for an `iblai.env` in the project root. Look for
`PLATFORM`, `DOMAIN`, and `TOKEN` variables. If the file does not exist or
is missing these variables, tell the user:
"You need an `iblai.env` with your platform configuration. Download the
template and fill in your values:
`curl -o iblai.env https://raw.githubusercontent.com/iblai/base/refs/heads/main/iblai.env`"

## Step 2: Two pages

### The list — `app/(app)/workflows/[mentorId]/page.tsx`

```tsx
// app/(app)/workflows/[mentorId]/page.tsx
"use client";

import { useState } from "react";
import { useParams, useRouter } from "next/navigation";
import { WorkflowsList } from "@iblai/iblai-js/web-containers/next";
import { resolveAppTenant } from "@/lib/iblai/tenant";

export default function WorkflowsPage() {
  const router = useRouter();
  const { mentorId } = useParams<{ mentorId: string }>();
  const [tenantKey] = useState(resolveAppTenant);

  return (
    <WorkflowsList
      tenantKey={tenantKey}
      mentorId={mentorId}
      onOpenWorkflow={(workflow) =>
        router.push(
          `/workflows/${workflow.entry_mentor_id}/${workflow.unique_id}?listMentorId=${mentorId}`,
        )
      }
    />
  );
}
```

A Next.js page receives only `params` and `searchParams`, so resolve the
organization inside the page (the starter's `resolveAppTenant`), never as a
prop. `onOpenWorkflow` receives the full `Workflow`; route on its
`entry_mentor_id` (the workflow's own run agent — see Important Notes) and
keep the list's agent in a query parameter so **Delete** can return to the
right list.

### The editor — `app/(app)/workflows/[mentorId]/[id]/page.tsx`

```tsx
// app/(app)/workflows/[mentorId]/[id]/page.tsx
"use client";

import { useState } from "react";
import { useParams, useRouter, useSearchParams } from "next/navigation";
import { WorkflowEditor } from "@iblai/iblai-js/web-containers/next";
import { useGetWorkflowQuery } from "@iblai/iblai-js/data-layer";
import { useAxdToken, useUsername } from "@iblai/iblai-js/web-utils";
import { redirectToAuthSpa } from "@/lib/iblai/auth-utils";
import config from "@/lib/iblai/config";
import { resolveAppTenant } from "@/lib/iblai/tenant";
import { useAgentChatPermissions } from "@/lib/iblai/use-agent-chat-permissions";

export default function WorkflowEditorPage() {
  const router = useRouter();
  const { mentorId, id } = useParams<{ mentorId: string; id: string }>();
  const listMentorId = useSearchParams().get("listMentorId") ?? mentorId;
  // The list, not router.back(): after Agent Settings the previous page is
  // that agent's settings, not the list.
  const listPath = `/workflows/${listMentorId}`;
  const [tenantKey] = useState(resolveAppTenant);
  const username = useUsername();
  const axdToken = useAxdToken();
  // Preview chats with the workflow's own run agent, so its chat permission
  // is the one the composer waits for.
  const { data: workflow } = useGetWorkflowQuery(
    { org: tenantKey, uniqueId: id },
    { skip: !tenantKey || !id },
  );
  useAgentChatPermissions(tenantKey, workflow?.entry_mentor_id, username);

  return (
    <WorkflowEditor
      tenantKey={tenantKey}
      workflowId={id}
      username={username ?? ""}
      axdToken={axdToken ?? ""}
      baseWsUrl={config.baseWsUrl()}
      redirectToAuthSpa={(to, key, logout) => void redirectToAuthSpa(to, key, logout)}
      onBack={() => router.push(listPath)}
      onDeleted={() => router.push(listPath)}
      onOpenAgentSettings={(agentId) => router.push(`/agents/${agentId}/settings`)}
    />
  );
}
```

`axdToken`, `baseWsUrl` and `redirectToAuthSpa` are the values
`/iblai-vibe-agent-chat` wires (`useAxdToken()`, `config.baseWsUrl()`,
`lib/iblai/auth-utils`); a page gets no other props, so resolve them inside it.

Preview's composer stays disabled until the app reports the run agent's
permissions loaded. Copy `assets/use-agent-chat-permissions.ts` to
`lib/iblai/use-agent-chat-permissions.ts` (vibe-starter already has it):
`useAgentChatPermissions` loads the agent's grants, and the composer stays
locked for a person they refuse. If they fail to load, it marks them loaded
anyway, as the ibl.ai app does; the server's refusal is then the only gate.

The editor fills its parent's height (`h-full`), not the window, so it sits
under your navbar; the starter's `<main>` gives it that height.

### Side-menu entry

The editor's header has no back button, so your navigation returns people to
the list: put **Workflows** in the sidebar beside the agent's other sections.
The ibl.ai app shows admins a collapsible **Workflows** section (**New
Workflow**, **My Workflows**, both to `/workflows/<current agent>`), and with
no agent selected it asks them to pick one.

## Step 3: Register `workflowsApiSlice` in the store

The workflow hooks live on their own slice that `mentorReducer` does not
include. Add its reducer and middleware to the starter's
`store/iblai-store.ts` (three lines marked `+` — the rest is the file
vibe-starter already ships, comments left out):

```typescript
// store/iblai-store.ts
import { configureStore } from "@reduxjs/toolkit";
import {
  coreApiSlice,
  mentorReducer,
  mentorMiddleware,
  mcpApiSlice,
  workflowsApiSlice, // + workflows
} from "@iblai/iblai-js/data-layer";
import {
  hostChatReducer,
  chatInputSliceReducer,
  chatSliceReducerShared,
  filesReducer,
  rbacReducer,
  subscriptionReducer,
  topBannerReducer,
  appleRestrictionReducer,
} from "@iblai/iblai-js/web-utils";

export const iblaiStore = configureStore({
  reducer: {
    [coreApiSlice.reducerPath]: coreApiSlice.reducer,
    ...mentorReducer,
    [mcpApiSlice.reducerPath]: mcpApiSlice.reducer,
    [workflowsApiSlice.reducerPath]: workflowsApiSlice.reducer, // + workflows
    chat: hostChatReducer,
    chatInput: chatInputSliceReducer,
    chatSliceShared: chatSliceReducerShared,
    files: filesReducer,
    rbac: rbacReducer,
    subscription: subscriptionReducer,
    topBanner: topBannerReducer,
    appleRestriction: appleRestrictionReducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({ serializableCheck: false })
      .concat(coreApiSlice.middleware)
      .concat(mcpApiSlice.middleware)
      .concat(workflowsApiSlice.middleware) // + workflows
      .concat(...mentorMiddleware),
});

export type IblaiRootState = ReturnType<typeof iblaiStore.getState>;
export type IblaiAppDispatch = typeof iblaiStore.dispatch;
```

Without it every workflow hook returns `undefined` and both pages render
their error state.

## Step 4: Use MCP Tools for Customization

```
get_component_info("WorkflowEditor")
get_component_info("WorkflowsList")
```

## Component Props

Both import from `@iblai/iblai-js/web-containers/next`.

### `<WorkflowsList>`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `tenantKey` | `string` | Yes | Organization key |
| `mentorId` | `string` | Yes | The agent the list was opened from — it seeds the Agent step of workflows created here; the list itself is organization-wide |
| `onOpenWorkflow` | `(workflow: Workflow) => void` | Yes | Called with the full record on card click **and** right after **Create** |

### `<WorkflowEditor>`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `tenantKey` | `string` | Yes | Organization key |
| `workflowId` | `string` | Yes | The workflow's `unique_id` |
| `username` | `string` | Yes | Signed-in user — loads each Agent step's settings; with an empty username the editor never leaves its spinner |
| `axdToken` | `string` | Yes | Chat token for the preview chat |
| `baseWsUrl` | `string` | Yes | WebSocket origin for the preview chat (`${baseWsUrl}/ws/langflow/`) |
| `redirectToAuthSpa` | `(redirectTo?, platformKey?, logout?) => void` | Yes | Host auth redirect (wrap an async helper to `=> void`) |
| `onBack` | `() => void` | Yes | **Go Back** when the workflow fails to load (the header has no back button) |
| `onDeleted` | `() => void` | Yes | After a successful delete — go back to your list |
| `onOpenAgentSettings` | `(mentorId?: string) => void` | No | The **Agent Settings** gear on an Agent step; the gear is hidden when omitted |
| `agentSettings` | `WorkflowAgentSettingsConfig` | No | RBAC and paywall config (`enableRBAC`, `rbacPermissions`, `executeGatedAction`) for the agent-settings pieces the editor embeds, such as the Agent step's Tools switches |

## What the editor renders

### Header

Inline-editable **name** (pencil; saves on blur / Enter) · **Active** /
**Draft** · **Unpublished changes** once a published workflow has saved
edits that are not published yet · **Unsaved** while the canvas differs from
the server · **Publish**, **Save**, **Preview**, **Activate** /
**Deactivate**, **Delete**. As the header narrows, buttons move into a
**More Workflow Options** menu — Delete first, Publish last. In Preview they
become **Close Preview**, **New Chat** and **Publish**.

### Step sidebar and canvas

- The sidebar lists every step `node-types` does not mark `planned`, in the
  order it sends them (a built-in list until it loads): **Core** — End,
  Agent, Note · **Tools** — File Search, on backend 6.1.0 and later · **Logic**
  — If / Else, While, Classifier · **Data** — Transform, Set State. Drag a
  step onto the canvas, or click it to drop it next to the selected step.
- Steps connect left to right. If / Else has one row per condition plus
  **Else**; While has **Loop** and **Done**; a Classifier has one row per
  answer plus **Fallback**. An output with nothing attached says **Not
  connected**. Start accepts no incoming connection; End has no output
  points (it sends the reply); Notes are never connected.
- A selected card shows **Delete**, and **Copy `{{steps.<id>}}`** on a step
  with a result (Agent, Classifier, While, Transform, Set State). An Agent
  card has **Change Agent** (pencil) and, with an agent set, **Agent
  Settings** (gear). Hover a connection for **Delete Connection**. The
  toolbar has Pan, Select (drag a box to select several steps), Undo, Redo
  and Zoom; each tooltip names its shortcut.
- A saved step `node-types` marks `planned` (Guardrails, MCP, User Approval;
  File Search before backend 6.1.0) still shows on the canvas;
  nothing new can add one, and publish refuses a connected one.
- **On a phone** (below the `md` breakpoint): the sidebar becomes an **Add
  Step** button that opens the step list from the bottom, the settings panel
  takes the canvas's width, and Preview replaces the canvas (**Close
  Preview** returns to the same view and undo history).

### Keyboard shortcuts

⌘S saves, ⌘Z / ⇧⌘Z undo and redo, ⌘C / ⌘V copy and paste steps with their
connections, Delete removes, H / V pick Pan / Select, ⌘+ ⌘− ⌘0 zoom (Ctrl
off a Mac). The full table, and where the keys stay out of the way, is in
[`references/keyboard-shortcuts.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-workflow/references/keyboard-shortcuts.md).

### Step settings panel

Opens on click (not on drag). What each step edits:

| Step | Fields |
|---|---|
| Start | **State Variables** — name, type, optional default (validated per type) |
| Agent | **Change** picks the agent · **Instructions**, added to the user's message for this step only (empty = just the agent's own prompt) · **Output Variable**, the reply kept for later steps · **Model**, read-only · **Tools** switches, which edit *that agent's own* settings (every chat with it) · **Advanced → Output Schema**, a JSON object: the agent replies in that shape and the Output Variable holds its fields |
| Classifier | below |
| If / Else | **If** + **Else If n** rows: case name (optional) + condition; an empty condition cannot be published |
| While | **Condition** (required), **Max Iterations** (default 10, at most 100) |
| Transform | **Key** / **Value** expressions |
| Set State | **Assign Value** → **To Variable** rows; **New** creates a variable |
| File Search | On backend 6.1.0 and later: **Dataset** (**Select**, or **Change** once one is set, opens the workflow's own agent's Datasets tab to pick one document, and its **Add Resource** shows only with the grant `/iblai-vibe-agent-dataset` names in `agentSettings.rbacPermissions`; none = all of them) · **Max Results** (default 10; publish refuses anything outside 1–20) · **Query**, placeholders typed by hand (empty = the user's message). Later steps read the passages it found as `{{steps.<id>}}`; **Copy** and **Insert Variable or Step** do not offer it yet, so type its id. What it saves and its full result: [`references/node-data-model.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-workflow/references/node-data-model.md) |
| End | Nothing to set; it sends the reply (below) |

**End's reply.** Its panel says "Reply with whichever ran last: an Agent
step or a Transform that sets the reply". End replies with the latest Agent
step or Transform whose **Key** is `output`, whichever ran last; a step
that runs after them, such as Set State, does not change the reply. Only
when neither has run does it reply with the last step's result, and never
with a Classifier's or a File Search's.

### The Classifier step

Sends the message to a decision model and follows the path for its answer.

- **Answer Type**: **Pick a Category** (2–20 categories, a path each),
  **Yes or No** (Yes and No paths; optional **Yes Means** / **No Means**) or
  **Rate on a Scale** (2–10 levels, lowest first; always continues on
  **Next** — branch on the level with an If / Else after it). Every type
  also has **Fallback**.
- **Model**: **ibl.ai Default** (`iblai`, the decision model set up for the
  organization) plus any `config_schema.model.suggestions` from
  `node-types`.
- **Instructions** (required): what the model decides; takes placeholders.
- **Categories**: a label and when to pick it. The answer id is made from
  the label (`Technical Problem` → `technical_problem`) and shown under it;
  renaming a category moves its connection, removing one drops it.
- **Output Variable**: saves the answer, and how sure the model is, for
  later steps.
- **Advanced**: **Input** (the text judged; empty = the user's message),
  **Include Chat History** (1–10 exchanges, default 3), **Confidence
  Threshold** (0–1, default 0.6), **When Unsure** (**Take Fallback**, or
  **Use the Best Answer**, which keeps the top answer and marks it
  uncertain), **Examples** (a message and the answer you expect).
- **Sample Message → Try** saves the workflow, then runs this step alone:
  Start defaults fill `{{variables.…}}`, `{{steps.…}}` stay empty. It shows
  the answer with its confidence and the model that answered. Each try is a
  billed model call. Settings that cannot run list the backend's own lines
  under **Fix these settings first:**, or under the backend's sentence when
  it sends one; running out of credits, a spend limit, a model that is off
  or failing, and a sample over 20,000 characters each get their own message.

### Variables, placeholders and expressions

- **Placeholders** go in Agent and Classifier Instructions, a Classifier's
  Input and a File Search Query, filled in as text before the step runs:
  `{{input}}` (the user's message), `{{variables.name}}`,
  `{{steps.<step-id>}}`. Only variables and steps that run before the step
  count; publish refuses one that would always be empty. Agent and
  Classifier fields list them underneath with copy buttons.
- **Expressions** go in conditions and values and use **subscript** access
  only: `variables['score'] > 5`, `step_results['mentor-1']['output']`,
  `variables['items'][0]` (first item), `[-1]` (last).
  `variables.score` fails validation.
- **Insert Variable or Step** (the **+** in a field's corner) searches the
  user's message, the variables and the earlier steps, and inserts the
  right form at the caret.
- Variable names start with a letter and use letters, digits and
  underscores. The workflow's variables are Start's State Variables, the
  names Set State steps assign, and every Agent or Classifier Output
  Variable. Deleting a Start variable a step still uses is refused
  (**Variable In Use**).

### Saving, validating, publishing

- **Auto-save**: 1 s after the last change the definition is `PATCH`ed and
  then validated. Opening a workflow validates it and never saves it.
- **Warnings and Errors** stays shut while you build: those checks only
  update a banner that is already up, and close it once nothing is left.
  It opens expanded when **Publish** or **Activate** is refused or
  **Preview**'s own check finds errors, and collapsed (click its header)
  when Publish or Activate succeeds with warnings or notices. Its **X**
  hides it until one of those happens again.
- Lines are the backend's messages as sent, errors (red) then warnings
  (amber). A line about one step is a link (**Show {step}**) that leaves
  Preview, centres and selects the step and opens its settings; from
  backend 6.1.0 it starts with the step's name (`Research step: No agent selected.`).
- Steps no path from Start reaches come last, in grey with an info icon
  (`notices`, backend 6.1.0 and later): runs skip them, and they never stop
  publishing. The header counts each kind (**Warnings and Errors · 2
  errors, 1 warning, 1 step not connected**), or reads **Not Connected · 2
  steps** with only those. Earlier backends send no notices; they check
  every step and warn about each one with no connection at all.
- **Save** (⌘S) patches now. **Publish** saves, validates and makes the
  workflow **Active** in one call; only errors refuse it (a `400` with
  `is_valid: false`). A new workflow is created Active.
- **Activate** saves first, then activates; **Deactivate** and **Delete**
  act directly. **Preview** also saves first, then runs the saved workflow
  for anyone who may edit it, Active or not. Saving also reaches an Active
  workflow's users at once, unless the organization serves them the last
  published copy.

## Related Exports

The `workflowsApiSlice` hooks from `@iblai/iblai-js/data-layer`
(`useGetWorkflowsQuery`, `useGetWorkflowQuery`, the create / patch / delete,
validate, publish, activate and classifier-test mutations,
`useGetNodeTypesQuery`) with their arguments and types, and the pieces for
composing your own editor (`WorkflowCanvas`, `NodeConfigPanel`,
`WorkflowSidebar`, the definition helpers), are in
[`references/exports.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-workflow/references/exports.md); every `NodeConfig` field,
the handles and the migrations are in
[`references/node-data-model.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-workflow/references/node-data-model.md).

## Step 5: Verify

Run `/iblai-vibe-ops-test` before telling the user the work is ready, and give
every page, control and state this skill added its own checkpoint — one Playwright
test titled `<ID> · …` in `e2e/journeys/`, listed in `e2e/coverage.json`;
`pnpm e2e:coverage` must pass:

1. `pnpm build` -- must pass with zero errors
2. `pnpm test` -- vitest must pass
3. Touch test in the browser, signed in, as `/iblai-vibe-ops-test` says:
   open `/workflows/<agentId>` — the list renders with the organization's
   workflows; **Create Workflow** opens the new workflow's editor with
   Start → Agent → End on the canvas (not "Failed to load workflow") and no
   Warnings and Errors banner; add a **Classifier** and **Try** it on a
   sample message; ⌘S / Ctrl+S saves (**Unsaved** clears); delete the End
   step and **Publish** — it is refused and the banner opens expanded with
   the missing End; the console is clean.

Stable selectors: the step panel is `workflow-node-panel`, the warnings list
`workflow-validation-list` (each line has `data-problem-kind` `error`,
`warning` or `notice`; a step link has `data-step-id`), the header buttons
`workflow-header-actions`; canvas cards carry `data-node-id`; buttons have
accessible names (**Create Workflow**, **Publish**, **More Workflow
Options**, **Insert Variable or Step**).

## Important Notes

- **`initializeDataLayer()`**: 5 args (v1.2+)
- **`@reduxjs/toolkit`**: Deduplicated via webpack aliases in `next.config.ts`
- **Peer deps**: `sonner` and `@iblai/iblai-web-mentor` must be installed
  (`pnpm add sonner @iblai/iblai-web-mentor`)
- **Import paths**: `WorkflowsList`, `WorkflowEditor`, `WorkflowCanvas`,
  `NodeConfigPanel`, `WorkflowPreviewChat` come from
  `@iblai/iblai-js/web-containers/next` (they use `next/dynamic` and
  `next/navigation`); the sidebar, dialogs and definition helpers from
  `@iblai/iblai-js/web-containers`.
- **Two agent ids**: `mentorId` (the list's agent) only seeds new
  workflows. `entry_mentor_id` is the **run agent the backend creates for
  every workflow** (named after it, deleted with it): chatting with it runs
  the workflow, Preview talks to it, an Agent step may not use it, and
  outside Preview it refuses an inactive workflow. An Agent step's own
  agent is `definition.nodes[].data.mentor_id`.
- **Definition is opaque to the API**: `definition.nodes` / `edges` are
  `unknown[]`; the editor owns the shapes (see the reference). A misnamed
  field is ignored by the backend and silently turns a step into a no-op.
- **Brand guidelines**: [BRAND.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/BRAND.md)

## Workflows REST API

Endpoints, what publishing checks, step connections and a run's socket
messages: [`references/rest-api.md`](https://github.com/iblai/base/blob/main/skills/agents/iblai-vibe-workflow/references/rest-api.md).
