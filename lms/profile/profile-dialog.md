# Profile Dialog

![The profile dialog open on the Basic tab, with Full Name, Email, Title, Language, and About fields, the Display Agent Sidebar switch, and the Profile, Records, AI & Data, and Account groups in the left navigation](../images/profile/profile_dialog.webp)

## Overview

The profile dialog holds your account details and personal records. It is the same shared dialog used across ibl.ai applications, so most of its tabs are documented once, in the OS section, and linked from here.

Open it from your avatar in the top-right corner: choose **Profile**. It opens on the **Basic** tab. The left side shows your photo (click it, or its camera icon, to upload a new one), your name, an **Admin** or **User** badge, and your email, above the tabs in four groups: **Profile**, **Records**, **AI & data**, and **Account**. Click **×** to close the dialog.

## Target Audience

**Learner** | **Administrator**

## Tabs

| Group | Tab | What it holds | Shown when |
|---|---|---|---|
| Profile | **Basic** | Full name, email, title, language, and an About section. See [Profile: Basic](../../os/profile/basic.md) | Always |
| Profile | **Overview** | "Your courses, conversations, AI usage and memory, all in one place." See [Overview tab](#overview-tab) | Always |
| Profile | **Social** | Facebook, LinkedIn, and X links. See [Profile: Social](../../os/profile/social.md) | Always |
| Records | **Gradebook** | Your grades across courses, programs, and pathways. See [Gradebook](gradebook.md) | Opened from the avatar menu or the left rail |
| Records | **Education** | Education, credentials, and skills. See [Education credentials](#education-credentials) and [Profile: Education](../../os/profile/education.md) | Always |
| Records | **Experience** | Work experience and your resume. See [Profile: Experience](../../os/profile/experience.md) and [Resume](../../os/profile/experience-resume.md) | Always |
| Records | **Purchases** | What you have bought. See [Purchases](#purchases) and [Profile: Purchases](../../os/profile/purchases.md) | Your organization sells access |
| AI & data | **Memory** | What AI agents remember about you. See [Profile: Memory](../../os/profile/memory.md) and [Memory](#memory) | Memory is on for your organization |
| AI & data | **History** | Your conversations with AI agents. See [Profile: History](../../os/profile/history.md) | Always |
| AI & data | **Usage** | Your AI usage. See [Usage](#usage) | Not shown to watchers |
| Account | **Privacy** | Chat privacy controls. See [Privacy](#privacy) and [Profile: Privacy](../../os/profile/privacy.md) | Your organization lets users control chat privacy |
| Account | **Security** | Password reset and account deletion. See [Profile: Security](../../os/profile/security.md) | Always |
| Account | **Advanced** | Desktop app settings | In the desktop app only |

## Features

#### Display Agent Sidebar
The **Features** section of the Basic tab has one LMS-specific switch: **Display Agent Sidebar**. Turn it off to hide the [AI agent tab](../getting-started/navigation.md#ai-agent-tab) on the right edge of every page. Turn it on again to bring it back, then click **Save Changes**.

#### Education credentials
![The profile dialog on Education with the Credentials sub-tab selected, showing one card: a preview of the certificate for Michael Animashaun, Certificate of Completion, Foundations of Generative AI, Issued Dec 7, 2026, and a share button](../images/profile/profile_education_credentials.webp)

**Education** › **Credentials** lists the certificates you have been issued, one card each: a preview of the certificate, its name, the course or program it was earned for, and the date it was issued. The **Credentials** icon in the left rail opens the dialog straight on this sub-tab.

Click a certificate's name to open its [certificate page](../certificates/issued-certificate.md) in a new tab, where it can be printed, verified, and added to LinkedIn.

![The share menu open on the certificate card, with Share on LinkedIn, Share on Facebook, Share on X, Add to LinkedIn Profile, and Copy Link](../images/profile/profile_credential_share.webp)

The share button on each card offers **Share on LinkedIn**, **Share on Facebook**, **Share on X**, **Add to LinkedIn Profile**, and **Copy Link**. Each shares the certificate page's link.

#### Overview tab
![The profile dialog on Overview, with Enrolled courses, Completed courses, Average progress, Time spent, Conversations, AI spend, AI requests, and Memories tiles, a 1 credential link, and the Learning progress panel with a View gradebook link](../images/profile/profile_overview.webp)

**Overview** brings your courses, conversations, AI usage, and memory together. Click the refresh icon to reload the numbers.

- **Learning**: Enrolled courses, Completed courses, Average progress, and Time spent.
- **AI**: **Conversations** with AI agents, **AI spend** and **AI requests** over the last 30 days, and **Memories**, with whether auto-capture is on.
- **Records**: how many credentials, programs, and pathways you have, for example _1 credential_. The credentials link opens [Education credentials](#education-credentials).
- **Learning progress**: a completed / in progress / not started breakdown, plus a progress bar for each enrolled course. **View gradebook** opens [Gradebook](gradebook.md).

#### Memory
The **Memory** tab's switches and list are described in [Profile: Memory](../../os/profile/memory.md). Your organization can turn the memory system off for everyone (**Memory System** in [Advanced](../organization-settings/advanced.md)), which stops all memory capture and use.

#### Usage
![The profile dialog on Usage, with the Today, 7 days, 30 days, 90 days, and All time range, the note "Only your own activity is shown", Spend, Tokens, Requests, and Avg cost per request tiles, and the Spend over time chart](../images/profile/profile_usage.webp)

**Usage** shows how much AI you have used: spend, tokens, and requests across your conversations. Only your own activity is shown.

- **Date range**: Today, 7 days, 30 days, 90 days, or All time.
- **Tiles**: Spend, Tokens (with the number per request), Requests, and Avg cost per request.
- **Spend over time**: daily spend in US dollars.
- **By model**: your share of spend for each model.

#### Privacy
![The profile dialog on Privacy, under Default Incognito Setting, with the Normal, Anonymized, and Incognito options and Normal selected](../images/profile/profile_privacy.webp)

**Privacy** sets your default **Incognito** setting for conversations with AI agents.

| Option | What happens |
|---|---|
| **Normal** | Conversations are saved to your history and linked to your account. Agents use earlier turns in the same conversation for context. |
| **Anonymized** | Conversations are saved for AI context but stripped of identifying account information. Agents still use earlier turns in the same conversation. |
| **Incognito** | Nothing is recorded. Every message is a single question and answer; agents can't refer to earlier messages, even in the same conversation. |

You can switch any single chat into Incognito from the chat header.

An agent or your organization can override this setting for specific conversations. If the organization turns off **Allow users to control chat privacy** in [Advanced](../organization-settings/advanced.md), every chat is logged.

#### Purchases
![The profile dialog on Purchases, with a search box, All Statuses and All Types filters, and one card: AI for Education, Course, One-time purchase at $49.99, Active](../images/profile/profile_purchases.webp)

**Purchases** lists what you have bought, such as a [course](../catalog/course-about.md#buying-a-course). Click a card to see its status, plan, price, and date.

![The details of a purchase: status Active, plan One-time purchase at $49.99, type Course, and the Purchased On date](../images/profile/profile_purchase_detail.webp)

- A **one-time purchase** has nothing to renew or cancel.
- A **monthly or yearly plan** shows when it renews. To cancel it, type "cancel" to confirm and click **Cancel**. Then click **Open Stripe Portal** and finish there. You keep access until the end of the period you paid for.
- **Legacy** marks something you could already use before it went on sale. You keep it for free.

#### Saving
The Basic and Social tabs save with **Save Changes**; **Cancel** discards your edits.

## How to Use

#### Step 1: Open your profile
Click your avatar and choose **Profile**.

#### Step 2: Update your details
Edit your name, title, and About on **Basic**, add links on **Social**, and click **Save Changes**.

#### Step 3: Add your records
Add your education and work history on **Education** and **Experience**, and upload your resume.

#### Step 4: Share a certificate
Open **Education** › **Credentials**, then click a certificate to open its page, or use its share button to post it or copy its link.
