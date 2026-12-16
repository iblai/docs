# Studio: Create an Assessment

![A course open on its Agent tab after an assessment: the agent shows an overall score of 25/30 (83.3%) with points and feedback for each rubric criterion, and the outline on the left shows 3 of 3 units completed with a check on the Linux Basics Check unit](../images/studio/studio_assessment_completed.webp)

## Overview

An assessment is a course unit where an AI agent asks the questions, grades the answers against your rubric, and then marks the unit complete. The learner only has to chat with it.

You set it up in two places. In the **OS** (`os.ibl.ai`), you teach an agent what to ask, when to grade, and how to score. In the **LMS** (`lms.ibl.ai`), you add that agent to a unit of your course.

The steps below build a small example, *Linux Basics Check*: three questions on Linux commands, worth 10 points each.

## Target Audience

**Administrator**

## Features

#### What each part does

| Where | Setting | What it does |
|---|---|---|
| OS | **Grader** | Holds the grading instructions and the rubric, and turns on grading and lesson completion |
| OS | **Prompts** | Tells the agent what to ask, and when to grade |
| OS | **Settings** | Holds the agent's ID, and decides who can use the agent |
| LMS | **ibl.ai Mentor** component | Puts the agent in a course unit |
| LMS | **Agent Based Completion** | Lets an agent complete units, for the whole organization |

#### What learners see
Learners open the unit on the course's [Agent tab](../course/agent.md), answer the agent's questions, and get their score and feedback in the chat. The unit then gets its check in the outline.

#### What you see
Every grade appears in the agent's [Grader](../../os/agent-settings/grader.md), on the **Results** sub-tab. You can correct a score there.

## How to Use

### Part 1: Prepare the agent in the OS

#### Step 1: Pick the agent
Open **Explore** in the OS, find the agent, and click its card. You can also create a new one. Use an agent made for this assessment, because its prompt and rubric fit one assessment only.

![The Explore Agents page with Linux typed in the search box and one result, the Linux Basics Check agent card](../images/studio/studio_assessment_explore.webp)

#### Step 2: Open the Grader
Click the agent's name at the top of the chat, then **Grader**.

![The menu under the agent's name, with Setup, Policies, Integrations, and Activity columns and Grader highlighted under Setup](../images/studio/studio_assessment_agent_menu.webp)

The two switches at the top come later. Grading can only be turned on once the setup is saved and the rubric has a criterion.

#### Step 3: Fill in the Grading Setup
On the **Grading Setup** sub-tab:

1. Set **What Gets Graded** to **The Conversation**, so the agent grades all the answers together. Choose **A Submission** if learners hand in one piece of work, such as an essay.
2. Choose how much of the result learners see under **Feedback Shared with the Person**. **Overall + per Criterion** shows the most.
3. Write the **Grading Instructions**: who the learners are, what earns full credit, and what earns part of it.
4. Click **Save**.

![The Grading Setup sub-tab with What Gets Graded set to The Conversation, Feedback Shared with the Person set to Overall + per Criterion, filled-in grading instructions, and the Save button](../images/studio/studio_assessment_grading_setup.webp)

#### Step 4: Build the rubric
Open the **Rubric** sub-tab and click **Add Criterion**. Give it a **Name**, describe under **Criteria** what earns the points, set the **Points**, and click **Save**. Add one criterion for each thing you want to score.

If the tab still asks you to save the grading setup first, refresh the page.

![The Add Criterion dialog with the name Moving Around, a description of the expected answer, and 10 points](../images/studio/studio_assessment_criterion_add.webp)

#### Step 5: Turn on grading and lesson completion
Turn on the grading switch at the top of the panel, then **Lesson Completion** below it. The first lets the agent score the work. The second lets it mark the lesson complete.

![The Grader panel with both switches on and a rubric of three criteria worth 10 points each, 30 in total](../images/studio/studio_assessment_rubric.webp)

Both apply to new chats only. A chat that was already open keeps working as before.

#### Step 6: Tell the agent when to grade
Open **Prompts** and click **Edit** under **System Prompt**. Say what to ask, and give a clear condition for grading. Without one, the agent may grade too early or not at all. Then click **Save**.

This is the prompt used in the example:

```
You run a short check on basic Linux commands. Ask these three questions one at a time, and wait for each answer:

1. Which commands show the current folder and move to another one?
2. How do you list all files, including hidden ones?
3. What does chmod 644 notes.txt do?

When the learner has answered all three questions, grade the conversation right away, without asking first. Then share the score and the feedback, and say the check is complete. Never grade before the third answer, and never give the answers away.
```

![The Edit System Prompt dialog, showing the questions followed by the instruction to grade the conversation once all three are answered](../images/studio/studio_assessment_system_prompt.webp)

#### Step 7: Turn off Guided Prompt
Still on **Prompts**, switch **Guided Prompt** to **Inactive**. When it is active, the chat suggests replies for the learner to click, and those can give the answers away.

![The Prompts panel with the system prompt filled in and the Guided Prompt switch set to Inactive](../images/studio/studio_assessment_guided_prompt.webp)

#### Step 8: Let learners use the agent
Open **Settings** › **Discovery**. A new agent is set to **Admins Only**. Set **Who Can Use This Agent?** to **All Members**, then click **Save**.

![The Discovery sub-tab with the Who Can Use This Agent? menu open, offering All Members and Admins Only](../images/studio/studio_assessment_discovery.webp)

#### Step 9: Copy the agent's ID
Open **Settings** › **Basic** and click the copy button next to **Unique ID**. You will paste it into the course in Step 12.

![The Basic sub-tab of Settings with the agent's Unique ID and the copy button beside it](../images/studio/studio_assessment_agent_id.webp)

### Part 2: Add the agent to the course in the LMS

#### Step 10: Create a unit
In the LMS, open **Studio**, click the course, and open its [Outline](course-outline.md). Click **New Unit** in the subsection where the assessment belongs, then give the unit a name.

![The course outline in Studio with the pointer on the New Unit button of a subsection](../images/studio/studio_assessment_new_unit.webp)

#### Step 11: Add the ibl.ai Mentor component
Under **Add New Component**, click **Advanced**, then **ibl.ai Mentor**.

![The new unit with the Add New Component panel and the pointer on Advanced](../images/studio/studio_assessment_advanced.webp)

![The list of Advanced components with ibl.ai Mentor highlighted](../images/studio/studio_assessment_component_list.webp)

#### Step 12: Fill in the component
Click **Edit** on the component, set these fields, and leave the others as they are:

| Field | Value | What it does |
|---|---|---|
| **Mentor** | The ID you copied in Step 9 | Chooses the agent |
| **Scored** | **True** | Sends the score to the course. **Weight** must be above 0 (it is 1 by default) |
| **Is Context Aware** | **True** | Lets the agent know which unit the learner is on |
| **Hide Navbar** | **True** | Hides the agent's own top bar, so only the chat shows |
| **Assessment Mode** | **True** | Marks the unit as an assessment, so the Agent tab opens this agent instead of the course's usual one |

Click **Save**.

![The top of the ibl.ai Mentor form with the agent's ID in the Mentor field and Scored set to True](../images/studio/studio_assessment_edit_form_top.webp)

![The middle of the form with Is Context Aware set to True](../images/studio/studio_assessment_edit_form_context.webp)

![The end of the form with Hide Navbar and Assessment Mode set to True](../images/studio/studio_assessment_edit_form_bottom.webp)

#### Step 13: Publish the unit
Check the values listed on the component, then click **Publish**. Learners do not see the unit, or later changes to it, until you do.

![The unit with the component's settings listed, and the Publish button in the panel on the right](../images/studio/studio_assessment_publish.webp)

### Part 3: Check that agents can complete units

#### Step 14: Turn on Agent Based Completion
Open **Organization** › [Advanced](../organization-settings/advanced.md) and make sure **Agent Based Completion** is on. You only do this once for the whole organization.

![The organization's Advanced settings with the Agent Based Completion switch on](../images/studio/studio_assessment_organization_advanced.webp)

#### Step 15: Check the course's agent settings
In Studio, open the course's [Details](course-details.md#agent--content-mode) and scroll to **Agent & Content Mode**:

- **Enable agent content mode** must be checked, so the course has an **Agent** tab.
- Check **Enable agent based completion** if the agent should decide when every unit of the course is complete. Otherwise, the course's other units are completed after five seconds on the page.

Click **Save Changes** if you changed anything.

### Part 4: Try it

#### Step 16: Take the assessment
Click **View Course**, open the course, and pick the unit in the outline. Answer the agent's questions on the **Agent** tab. After the last one, the agent shows the score, and the unit gets its check in the outline.

#### Step 17: Review the grade
Back in the OS, open the agent's **Grader** › **Results**. Each grade shows the learner, the score, and its status. **Published** means it reached the course. Click **Override** to correct a score.

![The Results sub-tab with one grade of 83 percent, its Published status, and the Override button](../images/studio/studio_assessment_results.webp)

## Behavior Notes

- **Count the score in the course grade.** The unit's subsection must be graded. In the outline, open the subsection's **⋮** menu, click **Configure**, and choose an assignment type. In an ungraded subsection the unit still completes, but the score is not part of the course grade.
- **Changes can take a moment.** After you publish a change to the component, reload the course page to see it.

## Troubleshooting

| What you see | What to check |
|---|---|
| The grading switch cannot be turned on | Save the **Grading Setup** and add at least one criterion to the **Rubric** |
| The agent never grades | Make sure the system prompt says when to grade, and that the grading switch is on. Then start a new chat |
| The agent grades, but the unit is not checked | Make sure **Lesson Completion** is on in the Grader, and **Agent Based Completion** is on for the organization. Then start a new chat |
| Learners cannot chat with the agent | Set **Who Can Use This Agent?** to **All Members** (Step 8) |
| The unit opens the course's usual agent | Make sure **Assessment Mode** is **True** and the unit is published. Then reload the course |
| The chat suggests answers | Set **Guided Prompt** to **Inactive** on the agent (Step 7) |
