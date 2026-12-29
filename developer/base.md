# ibl.ai/base

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`README.md`](https://github.com/iblai/base/blob/main/README.md). This page is generated — edit it in the repository, not here.

Ship AI-powered apps fast — and run the platform behind them. Backend included.

[Release](https://github.com/iblai/base/releases/latest)
[Skills](/developer/base/skill-kinds)
[Next.js](https://nextjs.org)
[TypeScript](https://www.typescriptlang.org)
[Tailwind CSS](https://tailwindcss.com)
[Claude Code](https://claude.ai/code)
[OpenAI Codex](https://openai.com/codex)
[Cursor](https://cursor.com)
[Desktop & Mobile](/developer/skills/iblai-vibe-ops-build)
[License: MIT](#license)

[![Watch the demo](https://github.com/iblai/base/blob/main/docs/screenshots/spec-demo-video.png)](https://www.youtube.com/watch?v=QW4mpFFE0F8)

**▶︎ [Watch the demo](https://www.youtube.com/watch?v=QW4mpFFE0F8)** &nbsp;·&nbsp; _Build an app with Spec Kit and Claude Code_

> **Note:** This toolkit runs against the hosted `iblai.app` environment. If you'd like a license to the full platform codebase to run locally or self-host, reach out to our team at [ibl.ai/contact](https://ibl.ai/contact).

---

Build the app you actually need on [ibl.ai](https://ibl.ai) — sign-in, an AI
agent to talk to, users and admins, custom data, memory, analytics, billing —
as a website and as macOS, Windows, iOS, and Android apps. Or run the platform
with no UI at all. One install; your coding agent does the rest.

## Three steps

**Every new app is built from a description, with [GitHub Spec Kit](https://github.com/github/spec-kit).**
You say what the app does and who it's for; Spec Kit turns that into a spec, a
plan and tasks you approve before any code is written, each checked against a
constitution that carries ibl.ai's rules. There is no opt-out: the skills set it
up right after the starter.

**1. Install the skills** in the agent you already use.

```bash
npx skills add iblai/base --all        # Claude Code, OpenAI Codex, Cursor, OpenCode, Copilot …
```

Claude Code users can install the plugin instead (same skills, plus the SDK-docs
MCP server, updated with `/plugin update`): `/plugin marketplace add iblai/base`
then `/plugin install iblai-vibe@iblai`.

**2. Say hello.**

```text
/iblai-vibe-start
```

Four questions — new project or existing code · one organization, many, or none ·
who signs in · what it's about (users · memories · agents · organizations). Then
it connects your ibl.ai organization (one click in the browser, or two pasted
values — the token never enters the chat) and builds. Thirty seconds after you
sign in you are chatting with your own agent, with users, an admin area, custom
user and organization settings, memory, analytics, and billing already wired.
Then you describe your app, and `/iblai-vibe-spec-kit` builds it with you, one
approved spec at a time.

**3. Ship.** `/iblai-vibe-ops-deploy` gives you a URL. `/iblai-vibe-ops-build`
gives you macOS, Windows, iOS, and Android.

New to ibl.ai? [ibl.ai/join](https://ibl.ai/join) creates your account and your
organization — free to start. Want the details of every step?
[Getting started →](/developer/base/getting-started)

## What you get

vibe-starter, the app `/iblai-vibe-start` sets up for the common case:

- **Sign-in** with ibl.ai SSO, pinned to your organization
- **Home is a chat** with your agent; `/agents` to browse; `/setup` to pick or create one
- **Users and admins** — profile, a User/Admin switch, an admin area (people, invites, roles, analytics, billing, memory, organization)
- **Custom data** per user and per organization, stored on the platform — no database of your own
- **Memory, analytics, notifications, billing** — the platform's own, already on the page
- **Tests** (Vitest + Playwright) and a server helper for anything the components don't cover

Every piece is a skill you can also add to an existing app.

## Six things almost every app touches

Whatever you build, you will read or write these. Each has a component skill
and a headless twin that does the same thing over REST:

| | With a screen | Headless |
|---|---|---|
| **Custom data per user** — preferences, flags, onboarding, app state | `/iblai-vibe-user-metadata` | `/iblai-api-profile-metadata` |
| **The user's profile** — name, bio, image, résumé | `/iblai-vibe-profile` | `/iblai-api-profile` |
| **Memory** — user-global, per user × agent, agent knowledge | `/iblai-vibe-memory-guide` → `/iblai-vibe-memory`, `/iblai-vibe-agent-memory` | `/iblai-api-agent-memory` |
| **Custom data per organization** — branding, toggles, defaults | `/iblai-vibe-org-metadata` | `/iblai-api-org` |
| **Agent configuration** — create; identity, visibility, capabilities | `/iblai-vibe-agent-create` → `/iblai-vibe-agent-setting` | `/iblai-api-agent-create`, `/iblai-api-agent-setting` |
| **Analytics** — usage, transcripts, costs, audit, reports | `/iblai-vibe-analytics` | `/iblai-api-analytics` |

Not sure whether you want the per-user, per-agent, or per-organization one?
[Which scope stores what →](/developer/skills#core)

## The skills, by folder

Two families in one install: **🖥️ `iblai-vibe-*`** mounts a visual component in
your app; **🔌 `iblai-api-*`** does the same thing headlessly over REST — for a
script, a CI job, or your own backend. [How they differ →](/developer/base/skill-kinds)

| Folder | What it covers | Skills |
|---|---|---|
| [`start/`](/developer/skills#start) | The first conversation, connecting your organization, sign-in, the starter, Spec Kit | 12 |
| [`agents/`](/developer/skills#agents) | Chat, browse, create, and configure agents — every settings tab | 66 |
| [`users/`](/developer/skills#users) | Profiles, custom user data, memories, roles and admins, invitations, the official apps' first-run journeys | 19 |
| [`organizations/`](/developer/skills#organizations) | Organization settings and metadata, branding, integrations | 10 |
| [`billing/`](/developer/skills#billing) | How you are charged: the credits journey from sign-up to a plan (`iblai-vibe-ecommerce`), credits, the plan picker, spend caps, what happens when they run out, choosing a pricing rail | 8 |
| [`monetization/`](/developer/skills#monetization) | Charge your users: app paywall, item sales, subscriptions, revenue | 7 |
| [`analytics/`](/developer/skills#analytics) | Usage, users, topics, transcripts, costs, reports | 2 |
| [`content/`](/developer/skills#content) | Courses, catalog, credentials and certificate pages, admissions, Open edX Studio, avatar video | 28 |
| [`ship/`](/developer/skills#ship) | Test, deploy, hosting, native builds, app stores | 12 |
| [`security/`](/developer/skills#security) | Authorized-use security work | 8 |

The full list with one line per skill: [docs/catalogue.md](/developer/skills).

## Keep it current

This repo changes often. Installed skills are a copy — refresh them with the
install command above, or `/iblai-vibe-ops-upgrade` in Claude Code (your agent
will suggest it when the copy is more than two weeks old).
[Details →](/developer/base/keep-current)

## Learn more

- [Getting started](/developer/base/getting-started) — the journey in detail, and what to do when you already have an app
- [How sign-in and organizations work](/developer/base/auth-model) — one organization, many, or none
- [Users, agents, organizations](/developer/base/domain-model) — the data every app is built on
- [How money works](/developer/skills/iblai-vibe-pricing) · [Ship anywhere](/developer/base/ship) · [The two MCP servers](/developer/base/mcp-servers)
- [Contributing a skill](https://github.com/iblai/base/blob/main/CONTRIBUTING.md) — including where it goes and how to catalogue it

## Built with iblai/base

[Agentic OS](https://os.ibl.ai) ([iblai/os](https://github.com/iblai/os)) ·
[Agentic LMS](https://lms.ibl.ai) ([iblai/lms](https://github.com/iblai/lms)) ·
[vibe-agent](https://github.com/iblai/vibe-agent) (one creator, one agent, one paywall) ·
marketing skills in [iblai/vibe-marketing](https://github.com/iblai/vibe-marketing)

## License

MIT — [ibl.ai](https://ibl.ai)
