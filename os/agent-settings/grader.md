# Agent Settings: Grader

![Grader panel on the Grading Setup sub-tab, showing the grading switch in its helper banner, the Lesson Completion switch below it, the Grading Setup, Rubric, and Results sub-tabs, the What Gets Graded and Feedback Shared with the Person selectors, the grading instructions, and a Save button](../images/agent-settings/agent_settings_grader_setup.webp)

## Overview

The Grader panel is where you set up how an agent grades work against a rubric you define. The panel header reads "Grader" with the subtitle "Set up how your agent grades work against a rubric you define," and a helper banner explains: "Let your agent grade work. When this is on, the agent scores what people submit against the rubric you set up below and shares the result as feedback — great for essays, projects, and practice exercises."

Grading is split across three sub-tabs. **Grading Setup** decides *what* the agent grades and how much of the result it shares back. **Rubric** decides *how* it is scored: a table of criteria, each worth a number of points, with the overall score reported as points earned out of the total. **Results** is the record of every grade the agent has issued, where a human can override a score — and the correction is pushed back to the LMS the grade came from.

Grading can be turned on only once a grading setup has been saved and the rubric has at least one criterion. To use it in a course, see [Create an Assessment](../../lms/studio/create-assessment.md), which goes from the agent to the finished course unit.

To reach this screen, open the **Edit Agent** modal, keep the **Setup** tab group selected, and click **Grader** in the left sidebar. The panel is permission-gated per sub-tab: only the views your role permits render, the default sub-tab is the first one you can see, and a user with no viewable sub-tab gets a "No access to grading settings" notice instead.

## Target Audience

**Administrator** | **Instructor** | **Agent Builder**

## Panel Reference

#### Grading switch
The switch in the helper banner turns grading on or off for the agent. It stays locked until the rubric has a criterion, with the hint "Add at least one rubric criterion first, then turn Grading on." Turning it off does **not** discard anything: the grading setup and the rubric are kept for next time. It applies to new chats from then on.

#### Lesson Completion switch
"Let your agent mark a lesson as complete once the user finishes it." It works in new chats with signed-in users, when the agent is added to a course lesson.

#### Grading Setup / Rubric / Results sub-tabs
Three sub-tabs organize the panel. **Grading Setup** holds the three configuration fields; **Rubric** holds the criteria table; **Results** lists the grades already issued. The rubric shows a hint to save the setup first until a grading configuration exists.

#### What Gets Graded
A dropdown with two options. **A Submission** grades a piece of work the person hands in, like an essay or an answer. **The Conversation** grades how the whole conversation went.

#### Feedback Shared with the Person
A dropdown controlling how much detail the person receives: **Overall Feedback Only**, **Feedback per Criterion**, or **Overall + per Criterion**. The overall score is always calculated — this setting only governs how much of it is shared back.

#### Grading Instructions
A required textarea holding the context the agent uses every time it grades. This is where calibration lives: the audience and grade level, how strictly to weigh mistakes, what earns full credit, and what to do when a score is borderline.

#### Save
Enabled once the grading instructions are non-empty and something on the form has changed. The first save creates the grading configuration; later saves update it.

#### Rubric table
Each row is one thing the agent looks for and how many points it is worth, with **Name**, **Criteria**, and **Points** columns and a per-row actions menu. A footer reports "Total Possible Points: N" and "Overall score = points earned ÷ N."

![Rubric sub-tab showing a criteria table with Name, Criteria, and Points columns, an Add Criterion button, and a footer with the total possible points and the overall-score formula](../images/agent-settings/agent_settings_grader_rubric.webp)

#### Criterion actions menu
The `⋯` menu on each rubric row offers **Edit** and **Delete**.

![Per-row actions menu on a rubric criterion, offering Edit and Delete](../images/agent-settings/agent_settings_grader_rubric_actions.webp)

#### Add / Edit Criterion
A modal with three fields: **Name** (required — a short label such as "Clarity"), **Criteria** (required — what earns the points), and **Points** (a positive number).

![Add Criterion modal with Name, Criteria, and Points fields](../images/agent-settings/agent_settings_grader_criterion_add.webp)

![Edit Criterion modal pre-filled with an existing criterion's name, description, and points](../images/agent-settings/agent_settings_grader_criterion_edit.webp)

#### Delete Criterion
A confirmation modal shown before a criterion is removed. The last remaining criterion cannot be deleted while grading is set up — add a replacement first, since a rubric with no criteria would leave grading misconfigured.

![Delete Criterion confirmation modal](../images/agent-settings/agent_settings_grader_criterion_delete.webp)

#### Grade results table
The **Results** sub-tab lists every grade this agent has issued, ten rows to a page, under the heading "Grade Results" and the line "Every grade this agent has issued. Override a score to correct it — the change is pushed back to the LMS the grade came from." Columns are **Learner** (email), **Score** (the effective score as a percent), **Status**, **Override**, and **Graded** (time-ago), with an **Override** button on each row.

The **Override** column reads "Overridden · score · status" when a human has corrected the grade, and `—` when the AI score still stands.

![Results sub-tab showing the Grade Results heading, the learner search, status, and date-range filters, and a table of grades with Learner, Score, Status, Override, and Graded columns and a per-row Override button](../images/agent-settings/agent_settings_grader_results.webp)

#### Results filters
Three filters sit above the table: a searchable **Search for User** learner combobox (the same learner list as the History panel's user filter, with an "All Users" reset), an **All Statuses** select offering Pending, Published, and Failed, and a **Pick a Date Range** two-month calendar.

#### Override Grade modal
Opened by a row's **Override** button. The top block restates the **Learner**, the **AI Score**, and the **Current Override** ("None" when there isn't one). **Override Points** takes a number between 0 and the rubric total, capped at 100 — the score pushed to the LMS becomes points ÷ total. **Override Feedback** is an optional textarea explaining the change for the learner. When an override already exists, a **Clear** button removes it and restores the AI score.

![Override Grade modal showing the learner, AI score, and current override, an Override Points field, an optional Override Feedback textarea, and Cancel and Save buttons](../images/agent-settings/agent_settings_grader_result_override.webp)

## How to Use

#### Step 1: Choose what gets graded
Open the **Edit Agent** modal, keep **Setup** selected, and click **Grader** in the sidebar. On the **Grading Setup** sub-tab, pick **A Submission** if the agent should score work the person hands in, or **The Conversation** if it should judge how the exchange went overall.

#### Step 2: Decide how much feedback to share
Set **Feedback Shared with the Person**. Start with **Overall Feedback Only** for a light touch, or **Overall + per Criterion** when the person should see exactly where each point went.

#### Step 3: Write the grading instructions
Fill in the required **Grading Instructions**. Be explicit about the audience, the calibration you want, and how to resolve borderline scores — this text is sent with every grading run. Then **Save** to create the configuration.

#### Step 4: Build the rubric
Switch to the **Rubric** sub-tab and use **Add Criterion** to add each thing the agent should look for, with a description of what earns the points and a point value. The footer keeps a running total, and the overall score is points earned divided by that total. If the sub-tab still asks you to save the grading setup first, refresh the page.

#### Step 5: Turn grading on
Switch on grading in the helper banner. If the agent is used in a course, switch on **Lesson Completion** as well, so it can mark the lesson complete. Both apply to new chats.

#### Step 6: Say when to grade
In the agent's [Prompts](prompt.md), add to the system prompt when the agent should grade, for example "When the learner has answered all three questions, grade the conversation right away."

#### Step 7: Review grades and override where needed
Once the agent has graded something, open the **Results** sub-tab to see every grade it has issued. Narrow the list with the learner search, the status select, or the date range, then click **Override** on a row to correct it: enter the points you want the learner to receive, add a short explanation, and save. The corrected score is sent back to the LMS the grade came from, and **Clear** on a later visit restores the AI score.

## Behavior Notes

- **Grading needs a setup and a rubric.** If grading is on while either one is missing, the panel shows an amber warning and the agent cannot answer anyone until you complete it or turn grading off.
- **Your configuration survives turning grading off.** The grading setup and the rubric are kept, so rubric work is never lost.
- **An empty first run is normal.** On a brand-new agent there is no grading configuration yet; the panel treats that as the first-run state, not an error, and the first save creates it.
- **Grading is scored out of the rubric total.** The overall score is always points earned ÷ total possible points, regardless of the feedback setting.
- **An override is the human's final word, and it travels.** Overriding a result replaces the AI score for that learner and pushes the corrected score back to the LMS the grade came from. Clearing the override restores the AI score.
- **Overriding is a separate permission.** The **Override** button only renders for users who hold the override permission for grade results; everyone else can read the Results table without being able to change a score. Each sub-tab is permission-gated the same way, so a role may see the rubric but not the results, or the reverse.

## Building Grading Into Your Own App

The Grader panel is one of the agent-settings tabs published in the ibl.ai SDK, so the same screen can be mounted in a product you build yourself — all three sub-tabs included, results and overrides with them. Install the [iblai/base](https://github.com/iblai/base) skills and mount `<AgentGraderTab>` from `@iblai/iblai-js/web-containers/next` inside an `AgentSettingsProvider`; every label is overridable through a `labels` prop, and per-action RBAC is switched on with `enableRBAC`. The reusable skill for this workflow is [`iblai-vibe-agent-grader`](https://github.com/iblai/base/tree/main/skills/agents/iblai-vibe-agent-grader), and the SDK overview is at [Base SDK](/developer/platform/base-sdk).
