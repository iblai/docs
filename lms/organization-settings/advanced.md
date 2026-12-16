# Organization Settings: Advanced

![The Advanced area for Demo Org, listing Default Agent, Readable CSV Reports, Public Profile, Community Courses, Discover page, Agent Voice Autoplay, and Welcome Tagline, each with an info icon and its control](../images/organization-settings/advanced.webp)

## Overview

Advanced holds the organization-wide feature switches and integrations for the LMS. It sits in the **System** group of the [organization settings panel](overview.md), and the **Advanced** icon in the sidebar footer opens it directly.

Click **ⓘ** next to a setting for its description. How the shared Advanced screen saves changes is described in [OS Advanced](../../os/organization-settings/advanced.md).

## Target Audience

**Administrator**

## Features

#### Settings

| Setting | What it controls |
|---|---|
| **Default Agent** | The agent that opens by default on the platform |
| **Readable CSV Reports** | Downloads CSV reports in a readable format: cells keep their line breaks and Markdown becomes plain text. When off, reports use the raw format. See [Data Reports](../analytics/data-reports.md) |
| **Public Profile** | Lets users choose whether their profile is visible to others. See [Public Profile](../profile/public-profile.md) |
| **Community Courses** | Lets users access courses from the community |
| **Discover page** | Lets users access the [Discover](../catalog/discover.md) page |
| **Agent Voice Autoplay** | Lets the course agent's voice play automatically. See [agent-led courses](../course/agent.md) |
| **Welcome Tagline** | The tagline in the [Home](../catalog/home.md) greeting banner |
| **Dashboard Courses** | What the Home page shows: **Catalog**, **Enrolled**, or **Recommended** |
| **Agent Based Completion** | Lets course units be completed based on the agent's recommendations. Needed for [assessments](../studio/create-assessment.md) |
| **Agent Based Completion Popup** | Shows a popup when the agent marks a unit complete |
| **Onboarding** | How [onboarding](../getting-started/onboarding.md) is displayed, and its steps |
| **Authentication Interface** | How the sign-in page looks |
| **Advanced CSS** | Custom CSS for your platform |
| **Recommendation System Prompts** | The prompts the recommendation engine uses |
| **User Agent Creation** | Lets users create their own agents in the agent platform |
| **Allow users to control chat privacy** | Lets users choose Normal, Anonymized, or Incognito chat history (see [Privacy](../profile/profile-dialog.md#privacy)). When off, every chat is logged, whatever the user's or session's preference. |
| **Memory System** | The AI memory system for the organization. Turning it off stops all memory capture and use. |
| **Public Registration** | Lets people sign up on their own, using a shareable public registration link |
| **SEO Discoverability** | Makes the organization's public course, program, and pathway pages crawlable by search engines and AI, and lists them in the sitemap |
| **Domains** | **Add** a domain you own and point it at the organization's sign-in site or at one of your deployed [apps](overview.md#apps) |
| **SMTP Configuration** | Your own outgoing mail server: host, port (usually 587 for TLS, 465 for SSL), username, and password |
| **Provider Configuration** | **Add** external credential providers |
| **External Credential Mapping** | **Add** mappings from your credentials to external provider templates (for example Accredible). Set up a provider first. |

## How to Use

#### Step 1: Open Advanced
Click **Advanced** in the sidebar footer, or open the organization settings panel and click **Advanced**.

#### Step 2: Read a setting's description
Click **ⓘ** next to its name.

#### Step 3: Change it
Flip the switch, choose a value, or click **Add** for Domains and the credential providers.

#### Step 4: Map external credentials
Add a provider under **Provider Configuration** first, then add its mappings under **External Credential Mapping**.
