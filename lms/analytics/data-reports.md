# Analytics: Data Reports

![The Data Reports page with a grid of report cards such as Agent Interaction Research Report, All Agent Chat History, Course Enrollment Report, and Course Grade Report, each with a download button](../images/analytics/data_reports.webp)

## Overview

Data Reports lets you export the organization's data as CSV files, for example user activity or chat history. It sits at the right of the analytics tab bar. See also [OS Analytics: Data Reports](../../os/analytics/data-reports.md).

## Target Audience

**Administrator** | **Analytics viewers** | **Watchers**

## Features

#### Report cards
One card per available report, each with a short description and a download button. Reports include agent reports (for example Agent Interaction Research Report, Agent List Report, All Agent Chat History) and course reports (for example Course Enrollment Report, Course Grade Report, Course Engagement Report). The agent, group, and date filters at the top apply where relevant. Choose an optional date range, then **Generate & download report**. Once a report exists, the card shows when it was generated, with **Download report** and **Regenerate report**. Empty: "No reports available yet."

#### Available reports

| Report | Contents |
|---|---|
| Agent Interaction Research Report | Session-level engagement metrics with prompt details, for research analysis |
| Agent List Report | Per-agent roster with lifecycle metadata and adoption metrics, including soft-deleted agents |
| Agent Run Telemetry Report | Per-run LLM telemetry: latency, model, temperature, and error categories |
| All Agent Chat History | Detailed agent chat history for all participants |
| Course Assignment Report | Course assignments and their completion status |
| Course Engagement Report | Time spent, completion status, and grades per user and course |
| Course Enrollment Report | Course enrollments with user information |
| Course Grade Report | Subsection-level grades for enrolled users |
| Course Report | All courses with their basic information |
| Course Skills Report | Skills associated with each course |
| Course Summary Report | Enrollments, time spent, and credentials per course |
| Learner Metrics Report | Courses, pathways, skills, and time spent per learner |
| Monthly Course Access Report | Users who accessed courses each month, with enrollment and expiry dates from invitations |
| My Chat History | Your own chat history |
| Pathway Assignment Report | Pathway assignments and their completion status |
| Pathway Engagement Report | Pathway completion and time spent |
| Pathway Enrollment Report | Basic pathway enrollment information |
| Pathway Report | Pathways and their basic information |
| Pathway Skills Report | Pathways and their associated skills |
| Pathway Summary Report | Pathway enrollments and engagement |
| Program Assignment Report | Program assignments and their completion status |
| Program Enrollment Report | Users enrolled in programs |
| Program Report | Programs and their basic information |
| Program Skills Report | Programs and their associated skills |
| Program Summary Report | Program enrollments and engagement |
| Recommendation History Report | Course recommendations generated for learners |
| User Group Member List Report | Users in each group, with their manager |
| User Group Metrics Report | Courses, pathways, skills, and time spent per user group |
| User Metadata Report | User profile metadata, such as company |
| User Report | Basic user information, including login details |
| Video Engagement Report | Video engagement data, including view timestamps |

#### Readable CSV
To make CSV cells easier to read in spreadsheets, turn on **Readable CSV Reports** in [Advanced](../organization-settings/advanced.md). Line breaks are then kept and Markdown is converted to plain text.

#### Report links
A report download link opens a page of its own that fetches the file and downloads it automatically ("Report download started"), with "Click here to download if not started" and **Download Again**. Old links expire: "The requested report link has expired. Please generate a new report."

## How to Use

#### Step 1: Choose a report
Find the report you need and, if you want, a date range.

#### Step 2: Generate and download
Click **Generate & download report**. Use **Regenerate report** later for fresh data.
