# Organization Settings

![The organization settings panel for Demo Org on Management, Groups tab, with the Workspace, Integrations, Finance, AI & data, and System menu groups on the left and a table of groups on the right](../images/organization-settings/management_groups.webp)

## Overview

Organization settings are where administrators run the organization behind the LMS: invite people, manage users and permissions, connect AI models and data sources, set up paid access, and change advanced options. These are shared ibl.ai screens, the same ones used in OS, so each is documented once in the [OS Organization Settings](../../os/organization-settings/organization.md) section and linked from here.

Organization settings open in a panel over the current page. The header shows the organization's logo, name, and key (for example _Demo Org · demo-org-1_), plus your role. Click **×** to close the panel.

The left-hand menu has five groups:

- **Workspace**: Organization, Management, Invites, Onboarding, Apps
- **Integrations**: API, Secrets, Network
- **Finance**: Billing, Monetization
- **AI & data**: Memory
- **System**: Advanced

Some items only appear for some organizations and roles. **API** needs permission to manage the organization's API tokens. **Monetization** only appears when the organization can sell courses and programs.

There are two ways in:

- **The sidebar footer.** The icons at the bottom of the left rail each open one area in a panel: **Invites**, **Management**, **Secrets**, **Monetization**, and **Advanced**. See [Navigating the LMS](../getting-started/navigation.md#left-rail-footer).
- **The organization name in your avatar menu.** Opens the full settings panel with every area in the left-hand menu, starting on **Organization**.

## Target Audience

**Administrator** (some areas are open to users granted a specific permission)

## Areas

| Group | Area | What it covers | Documentation |
|---|---|---|---|
| Workspace | **Organization** | Name, support contacts, and logos. Avatar menu only | [Organization](../../os/organization-settings/organization.md) · [Organization fields](#organization-fields) |
| Workspace | **Management** | Users, Groups, Roles, Policies, Teams, Alerts, and Applications | [Users](../../os/organization-settings/users.md) · [Groups](../../os/organization-settings/groups.md) · [Roles](../../os/organization-settings/roles.md) · [Policies](../../os/organization-settings/policies.md) · [Teams](../../os/organization-settings/teams.md) · [Alerts](../../os/organization-settings/alerts.md) · [Applications](#applications) |
| Workspace | **Invites** | Invite people to the organization, or to specific courses and programs | [Invites](invites.md) |
| Workspace | **Onboarding** | The AI agents that greet new users. Avatar menu only | [Onboarding agents](#onboarding-agents) |
| Workspace | **Apps** | Your deployed apps. Avatar menu only | [Apps](#apps) |
| Integrations | **API** | The organization's API tokens. Shown only to people who can manage them | |
| Integrations | **Secrets** | LLM keys, service keys, and environment variables | [Secrets and Network](secrets-and-network.md) · [LLM Integrations](../../os/organization-settings/integrations-llms.md) |
| Integrations | **Network** | The networks available to agents' virtual machines. Avatar menu only | [Secrets and Network](secrets-and-network.md#network) · [Virtual Machine](../../os/organization-settings/virtual-machine.md) |
| Finance | **Billing** | Credits and spending limits. Avatar menu only | [Billing](billing.md) · [OS Billing](../../os/organization-settings/billing.md) |
| Finance | **Monetization** | Paywalls, pricing, and revenue. When the organization sells access | [Monetization](#monetization) · [OS Monetization](../../os/organization-settings/monetization.md) · [Sell a course](../course-administration/monetization.md) |
| AI & data | **Memory** | Users' global memories and per-agent memories. Avatar menu only | [Memory](../../os/organization-settings/memory.md) |
| System | **Advanced** | Organization-wide feature switches and integrations | [Advanced](advanced.md) · [OS Advanced](../../os/organization-settings/advanced.md) |

## Features

#### Organization fields
![The Organization area for Demo Org, showing the ID demo-org-1, Name, Support email, Call / Text number, Help Center switch and URL, Documentation URL, and the Light Logo and Dark Logo tiles](../images/organization-settings/organization.webp)

The **Organization** area holds the organization's identity and support contacts. Click the pencil icon next to a field to edit it. Beyond the fields described in the [OS guide](../../os/organization-settings/organization.md):

- **ID** is the organization key used in URLs (for example `demo-org-1`). It is read-only.
- **Name** is shown in the header, the profile menu, and the footer.
- **Support** is the support email address. Error pages show it under **Contact Support**.
- **Call / Text** is the support phone number.
- **Help Center** is the help-center URL. Its switch shows or hides the help link across the platform.
- **Documentation** is the documentation URL.
- **Light Logo** and **Dark Logo** are for light and dark backgrounds. Click **×** to remove one, then upload a replacement.

#### Applications
![The Management area on the Applications tab, with Blocked Users, All Submissions, and New form buttons above an empty table of forms with Form, Version, State, and Actions columns](../images/organization-settings/management_applications.webp)

The **Applications** tab of **Management** lets people apply to join the organization. Review their applications here, and edit the questions they answer.

- **New form** creates an application form. Applications are turned on once a form exists. Each form shows its version, its state, and actions.
- **All Submissions** lists submitted applications for review.
- **Blocked Users** lists people who can no longer apply.

#### Onboarding agents
![The Onboarding area with an Agents search box, the empty state "No onboarding agent yet", and a Save button](../images/organization-settings/onboarding.webp)

**Onboarding** chooses the AI agents that greet new users when they first arrive, sets how each introduces itself, and gives you the link that opens it. Search for an agent under **Agents**, configure it, and click **Save**.

With no onboarding agent, new users skip onboarding entirely. What new users see is described in [Onboarding](../getting-started/onboarding.md).

#### Apps
**Apps** lists your deployed apps, with their addresses, domains, and builds. Apps you deploy appear here. To point a domain you own at one of them, use **Domains** in [Advanced](advanced.md).

#### Monetization
![The Monetization area with Stripe marked Configured and a Stripe Dashboard button, a Sales Overview with Total Revenue $75.00, Total Sales 2, Active Paywalls 1, and Total Subscribers 7, the Configure item for sale search, and AI for Education under Configured Items](../images/organization-settings/monetization.webp)

**Monetization** shows everything the organization sells in one place.

- **Stripe** is the account that receives the payments. **Stripe Dashboard** opens it, with your payments and payouts. Only the organization's owner sees this card.
- **Sales Overview** gives all-time totals. Only administrators see it. [Analytics: Monetization](../analytics/monetization.md#revenue-cards) explains each number and lists the buyers.
- **Configure item for sale** finds a course, program, or agent to sell. Click **+** to sell something that isn't in the list.
- **Configured Items** lists what you have set up. Click an item to change its price and settings; they are the same as in the course's own [Monetization section](../course-administration/monetization.md).

#### LMS settings in Advanced
Several LMS behaviors described in these docs are organization settings, for example:

- Whether the [Discover page](../catalog/discover.md) is on ("Discover page").
- What the [Home](../catalog/home.md) course rail shows ("Dashboard Courses") and its tagline ("Welcome Tagline").
- Whether the [Start screen](../getting-started/start-screen.md) runs ("Start Screen"), and which of its slides appear.
- Whether the [AI agent tab](../getting-started/navigation.md#ai-agent-tab) is shown, and which agent it opens by default.
- Whether the skill leaderboard, resumes, and assigned content appear on [profiles](../profile/activity.md).
- Voice autoplay and agent-based unit completion in [agent-led courses](../course/agent.md).

The settings shown in the Advanced area are listed in [Advanced](advanced.md).

## How to Use

#### Step 1: Open the area you need
Click its icon at the bottom of the left rail, or open your avatar menu and click the organization name.

#### Step 2: Follow the shared guide
Use the linked OS page for the fields and steps.
