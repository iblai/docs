# Analytics: Overview

![The Analytics Overview tab with the agent picker, Filter by Groups, and date range controls, Messages, Active Users, Topics, Conversations, and LLM spend cards, and the Sessions and Topics charts](../images/analytics/overview.webp)

## Overview

Analytics shows how your organization uses the LMS and its AI agents: who is active, what they ask about, how courses and programs are doing, what the AI costs, and what has changed. The analytics screens are shared with the rest of ibl.ai; in the LMS they cover the whole organization and add pages for courses and programs.

Open **Analytics** from the left rail, in Admin mode. Its address is `/platform/<tenant>/analytics`. It expands into a menu of pages; the same pages appear as tabs across the top of every analytics screen, with **Data Reports** at the right:

**Overview · [Users](users.md) · [Courses](courses.md) · [Programs](programs.md) · [Topics](topics.md) · [Transcripts](transcripts.md) · [Memory](memory.md) · [Cost](costs.md) · [Audit](audit.md) · [Monetization](monetization.md) · [Data Reports](data-reports.md)**

The Overview tab is the landing page: headline numbers for messages, users, topics, conversations, and spend, with charts of activity over time.

## Target Audience

**Administrator** | **Analytics viewers** | **Watchers** (limited tabs)

Users with analytics permission see every tab. **Watchers**, who follow particular groups of learners, see only Courses, Programs, Transcripts, Memory, and Data Reports. Monetization appears only when the organization sells access and you have selling permission.

## Features

#### Filter bar
Shared by most analytics tabs:

- **Agent picker**: **All Agents**, or one agent ("Search agents…").
- **Date range**: **Today**, **7D**, **30D** (the default), **90D**, or **Custom** for a calendar of custom dates.
- **Filter by Groups**: limit the numbers to one or more user groups.

#### Headline cards
**Messages**, **Active Users** (compared with the previous 30 days), **Topics**, **Conversations**, and **LLM spend**. Each card explains itself through its **ⓘ** icon, for example "Total messages exchanged between users and your agents in the selected period." Headline cards show the change against the previous period (for example _-92.5% vs last month_) and a sparkline.

#### Sessions
An area chart of conversation sessions per day, to spot peaks and dips. The calendar icon on a chart changes that chart's period.

#### Topics
A ranked bar chart of the subjects people discuss most with the agents, with the number of messages for each.

#### Active Users
A bar chart of distinct active users per day.

#### User links
Wherever a user's name or email appears as a link (in Transcripts or the Audit logs, for example), click it to open that user's [profile](../profile/profile-dialog.md) in a dialog. Its tabs include Basic, Overview, Social, Gradebook, Education, and Experience.

Other tabs depend on settings: **Privacy** appears when the organization lets users control chat privacy, **Memory** when memory is on, and **History** and **Usage** depending on your permissions.

## How to Use

#### Step 1: Set the scope
Choose an agent (or All Agents), a date range, and, if you need to, a group.

#### Step 2: Read the headline numbers
Check the cards for the period's totals and trend.

#### Step 3: Drill in
Open the tab for what you want to know more about: **Users** for people, **Courses** for enrollments, **Transcripts** for conversations, **Cost** for spend.
