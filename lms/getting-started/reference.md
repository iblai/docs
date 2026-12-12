# Reference

![The 404 Page Not Found error page inside the LMS frame, with Back to Home and Contact Support buttons](../images/getting-started/error_404.webp)

## Overview

This page collects the LMS's page addresses, its error pages, and the terms used throughout these docs.

## Target Audience

**Learner** | **Administrator**

## URL map

Every organization's pages live under `https://lms.ibl.ai/platform/<tenant>/`, where `<tenant>` is the organization's key (for example `demo-org-1`).

| Path | Page |
|---|---|
| `home` | [Home](../catalog/home.md) |
| `discover` | [Discover](../catalog/discover.md). Accepts `q`, `content`, `enrolled`, and other filter parameters |
| `courses/<course-id>` | [Course page](../catalog/course-about.md) |
| `programs/<program-id>` | [Program page](../catalog/programs.md) |
| `pathways/<pathway-id>` | [Pathway page](../catalog/pathways.md) |
| `course-content/<course-id>/agent` | Course player, [Agent tab](../course/agent.md) |
| `course-content/<course-id>/course` | Course player, [Course tab](../course/course.md) |
| `course-content/<course-id>/progress` | [Progress tab](../course/progress.md) |
| `course-content/<course-id>/dates` | [Dates tab](../course/dates.md) |
| `course-content/<course-id>/discussion` | [Discussions tab](../course/discussions.md) |
| `course-content/<course-id>/learning-info` | [Learning Info tab](../course/learning-info.md) |
| `course-content/<course-id>/instructors` | [Instructors tab](../course/instructors.md) |
| `course-content/<course-id>/instructor?section=…` | [Administration tab](../course-administration/overview.md) |
| `course-content/<course-id>/gradebook` | Administration › [Grades](../course-administration/grades.md) |
| `course-content/<course-id>/analytics` | Administration › [Analytics](../course-administration/analytics.md) |
| `course-content/<course-id>/configuration` | Administration › [Settings](../course-administration/settings.md) |
| `studio` | [Studio home](../studio/overview.md) |
| `studio/courses/<course-id>/details` | Studio › [Details](../studio/course-details.md) |
| `studio/courses/<course-id>/outline` | Studio › [Outline](../studio/course-outline.md) |
| `certificates` | [Certificates list](../certificates/overview.md) |
| `certificates/<certificate-id>` | [Certificate detail](../certificates/certificate-details.md) |
| `credentials/<credential-id>` | A [certificate](../certificates/issued-certificate.md) inside the app, for signed-in users. The public page is `/certificates/<credential-id>`, outside any organization |
| `analytics` | [Analytics overview](../analytics/overview.md) |
| `analytics/users` | Analytics › [Users](../analytics/users.md) |
| `analytics/courses`, `analytics/courses/<course-id>` | Analytics › [Courses](../analytics/courses.md), and course detail |
| `analytics/programs`, `analytics/programs/<program-id>` | Analytics › [Programs](../analytics/programs.md), and program detail |
| `analytics/topics` | Analytics › [Topics](../analytics/topics.md) |
| `analytics/transcripts` | Analytics › [Transcripts](../analytics/transcripts.md) |
| `analytics/memory` | Analytics › [Memory](../analytics/memory.md) |
| `analytics/financial` | Analytics › [Costs](../analytics/costs.md) |
| `analytics/audit` | Analytics › [Audit](../analytics/audit.md) |
| `analytics/reports` | Analytics › [Data Reports](../analytics/data-reports.md) |
| `notifications` | [Notifications](../notifications/inbox.md) |
| `profile` | [Profile](../profile/profile-dialog.md) |

## Error pages

When something goes wrong, the LMS shows an error page inside the usual frame. Each one has **Back to Home** and **Contact Support** buttons. **Contact Support** emails the organization's support address, set under [Organization › Support](../../os/organization-settings/organization.md#support).

| Code | Title | When you see it |
|---|---|---|
| **401** | Authentication Required | You need to sign in to view the page |
| **402** | Payment Required | The content needs a purchase or a paid plan |
| **403** | Unauthorized Resource | You don't have access to this page or content |
| **404** | Page Not Found | The page doesn't exist or has moved |

## Glossary

| Term | Meaning |
|---|---|
| **Tenant / Organization** | An isolated LMS space with its own users, catalog, and settings, identified by a key such as `demo-org-1` |
| **Course** | A unit of learning with sections, subsections, and units, delivered through the [course player](../course/layout.md) |
| **Program** | A series of courses taken together, optionally leading to a program credential |
| **Pathway** | A guided sequence of learning content toward a skill or role |
| **Section / Subsection / Unit** | The three levels of a course outline. Graded work lives in subsections |
| **Self-paced / Instructor-paced** | Whether learners set their own pace, or follow release and due dates set by the course team |
| **Agent** | An AI assistant that chats with learners, either organization-wide or attached to a course |
| **Credential / Certificate** | Proof of achievement issued to a learner, with a public, verifiable page |
| **Credits** | The organization's balance for AI usage |
| **RBAC** | Role-based access control. Roles bundle permissions; policies grant roles to users or groups on resources |
| **Cohort** | A group of learners within a course, for discussions and cohort-specific content |
| **Admin mode / User mode** | The top-bar switch that shows or hides admin tools for organization admins |
