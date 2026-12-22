# Studio: Agent-Graded Assessments

![A finished agent-graded assessment in a course: the agent's score and feedback in the chat, and the unit checked as complete in the course outline](../images/studio/assessment_completed.webp)

## Overview

An assessment is a course unit where an AI agent asks the questions, grades the answers against your rubric, and then marks the unit complete. Learners only have to chat with it.

You set it up in two apps, as an organization admin. In the **OS** (`https://os.ibl.ai`), you prepare the agent: what it asks, when it grades and how it scores. In the **LMS** (`https://lms.ibl.ai`), you add the agent to a unit of your course in the [Outline](course-outline.md).

This page builds a small example, _Linux Basics Check_: three questions on Linux commands, worth 10 points each.

## Target Audience

**Administrator**

## Features

#### Grader
The agent's **Grader** panel in the OS holds the **Grading Setup** (what gets graded, how much feedback learners see, and the grading instructions), the **Rubric** (one criterion for each thing you score, with its points), and the **Results** of every graded chat.

#### Grading and Lesson Completion
Two switches at the top of the Grader. The first lets the agent score the work. **Lesson Completion** lets it mark the lesson complete. Both apply to new chats only.

#### Assessment unit
A unit in the course [Outline](course-outline.md) that holds the agent's component, with **Scored** and **Assessment Mode** set to **True**. On that unit, the course's **Agent** tab opens the assessment's agent instead of the course's usual one.

#### Agent Based Completion
An organization setting, under [Organization › Advanced](../organization-settings/advanced.md), that lets agents complete units. It is needed only once.

#### Counting the score in the course grade
The unit completes in any subsection, but its score is part of the course grade only when the subsection is graded. In the Outline, open the subsection's **⋮** menu, select **Configure**, and choose an assignment type.

#### If something doesn't work
| What you see                                 | What to check                                                                                                                          |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| The grading switch can't be turned on        | Save the **Grading Setup**, and add at least one criterion to the **Rubric**.                                                          |
| The agent never grades                       | Make sure the system prompt says when to grade, and that the grading switch is on. Then start a new chat.                              |
| The agent grades, but the unit isn't checked | Make sure **Lesson Completion** is on in the Grader, and **Agent Based Completion** is on for the organization. Then start a new chat. |
| Learners can't chat with the agent           | Set **Who Can Use This Agent?** to **All Members** (step 8).                                                                           |
| The unit opens the course's usual agent      | Make sure **Assessment Mode** is **True** and the unit is published. Then reload the course.                                           |
| A change to the component doesn't show       | Publish the unit, wait a moment, then reload the course.                                                                               |
| The chat suggests answers                    | Set **Guided Prompt** to **Inactive** on the agent (step 7).                                                                           |

## How to Use

### Part 1: Prepare the agent in the OS

#### Step 1: Pick the agent

Open **Explore** in the OS, find the agent and select its card. You can also create a new one. Use an agent made for this assessment, because its prompt and rubric fit one assessment only.

![Explore Agents with a search for Linux](../images/studio/assessment_explore.webp)

#### Step 2: Open the Grader

Select the agent's name at the top of the chat, then **Grader**.

![The agent's menu with Grader highlighted](../images/studio/assessment_agent_menu.webp)

Leave the two switches at the top for step 5. Grading can only be turned on once the setup is saved and the rubric has a criterion.

#### Step 3: Fill in the Grading Setup

On the **Grading Setup** tab, fill in the three fields, then select **Save**.

| Field                               | What to choose                                                                                                     |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **What Gets Graded**                | **The Conversation** grades all the answers together. **A Submission** grades one piece of work, such as an essay. |
| **Feedback Shared with the Person** | How much of the result learners see. **Overall + per Criterion** shows the most.                                   |
| **Grading Instructions**            | Who the learners are, what earns full credit, and what earns part of it.                                           |

![The Grading Setup tab, filled in](../images/studio/assessment_grading_setup.webp)

#### Step 4: Build the rubric

1. Open the **Rubric** tab and select **Add Criterion**.
2. Enter a **Name**, describe under **Criteria** what earns the points, and set the **Points**.
3. Select **Save**.

Add one criterion for each thing you want to score. If the tab still asks you to save the grading setup first, refresh the page.

![Add Criterion dialog](../images/studio/assessment_criterion_add.webp)

#### Step 5: Turn on grading and lesson completion

Turn on the grading switch at the top of the panel, then **Lesson Completion** below it. The first lets the agent score the work. The second lets it mark the lesson complete.

![Both switches on, and a rubric worth 30 points](../images/studio/assessment_rubric.webp)

Both apply to new chats only. A chat that was already open keeps working as before.

#### Step 6: Tell the agent when to grade

Open **Prompts** and select **Edit** under **System Prompt**. Say what to ask, and give a clear condition for grading. Without one, the agent may grade too early or not at all. Then select **Save**.

This is the prompt used in the example:

```
You run a short check on basic Linux commands. Ask these three questions one at a time, and wait for each answer:

1. Which commands show the current folder and move to another one?
2. How do you list all files, including hidden ones?
3. What does chmod 644 notes.txt do?

When the learner has answered all three questions, grade the conversation right away, without asking first. Then share the score and the feedback, and say the check is complete. Never grade before the third answer, and never give the answers away.
```

![Edit System Prompt, with the condition that starts the grading](../images/studio/assessment_system_prompt.webp)

#### Step 7: Turn off Guided Prompt

Still on **Prompts**, switch **Guided Prompt** to **Inactive**. When it is active, the chat suggests replies for the learner to select, and those can give the answers away.

![Prompts with Guided Prompt inactive](../images/studio/assessment_guided_prompt.webp)

#### Step 8: Let learners use the agent

Open **Settings › Discovery**. A new agent is set to **Admins Only**. Set **Who Can Use This Agent?** to **All Members**, then select **Save**.

![Who Can Use This Agent?](../images/studio/assessment_discovery.webp)

#### Step 9: Copy the agent's ID

Open **Settings › Basic** and select the copy button next to **Unique ID**. You paste it into the course in step 12.

![The agent's Unique ID and its copy button](../images/studio/assessment_agent_id.webp)

### Part 2: Add the agent to the course

#### Step 10: Create a unit

In the LMS, open **Studio**, select the course, and open its [Outline](course-outline.md). Select **New Unit** in the subsection where the assessment belongs, then name the unit.

![New Unit in the course outline](../images/studio/assessment_new_unit.webp)

#### Step 11: Add the ibl.ai Mentor component

Under **Add New Component**, select **Advanced**, then **ibl.ai Mentor**.

![Add New Component, with Advanced highlighted](../images/studio/assessment_advanced.webp)

![ibl.ai Mentor in the list of Advanced components](../images/studio/assessment_component_list.webp)

#### Step 12: Fill in the component

Select **Edit** on the component, set these fields and leave the others as they are. Then select **Save**.

| Field                | Value                       | Effect                                                                                               |
| -------------------- | --------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Mentor**           | The ID you copied in step 9 | Chooses the agent                                                                                    |
| **Scored**           | **True**                    | Sends the score to the course. **Weight** must be above 0 (it is 1 by default).                      |
| **Is Context Aware** | **True**                    | Lets the agent know which unit the learner is on                                                     |
| **Hide Navbar**      | **True**                    | Hides the agent's own top bar, so only the chat shows                                                |
| **Assessment Mode**  | **True**                    | Marks the unit as an assessment, so the Agent tab opens this agent instead of the course's usual one |

![The Mentor and Scored fields](../images/studio/assessment_edit_form_top.webp)

![The Is Context Aware field](../images/studio/assessment_edit_form_context.webp)

![The Hide Navbar and Assessment Mode fields](../images/studio/assessment_edit_form_bottom.webp)

#### Step 13: Publish the unit

Check the values listed on the component, then select **Publish**. Learners don't see the unit, or later changes to it, until you do.

![The finished component, ready to publish](../images/studio/assessment_publish.webp)

### Part 3: Check the completion settings

#### Step 14: Turn on Agent Based Completion

Open [Organization › Advanced](../organization-settings/advanced.md) and make sure **Agent Based Completion** is on. It applies to the whole organization.

![Agent Based Completion in the Advanced settings](../images/studio/assessment_organization_advanced.webp)

#### Step 15: Check the course's agent settings

In Studio, open the course's **Details** and scroll to [Agent & Content Mode](course-details.md#agent--content-mode).

- **Enable agent content mode** must be ticked, so the course has an **Agent** tab.
- Tick **Enable agent based completion** if the agent should decide when every unit of the course is complete. Otherwise, the course's other units are completed after the default 5-second timer.

Select **Save Changes** if you changed anything.

### Part 4: Try it

1. Select **View Course**, open the course and pick the unit in the outline.
2. Answer the agent's questions on the **Agent** tab.
3. After the last answer, the agent shows the score and the feedback. The unit then gets its check in the outline.

To review the grade, go back to the OS and open the agent's **Grader › Results**. Each grade shows the learner, the score and its status. **Published** means it reached the course. Select **Override** to correct a score. In the LMS, the same results are under the course's [Administration › Grades](../course-administration/grades.md).

![Grader results](../images/studio/assessment_results.webp)
