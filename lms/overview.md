# LMS Platform Overview

![The LMS home page at lms.ibl.ai, with a greeting, Explore Catalog and My Courses buttons, and a rail of course cards](images/catalog/home.webp)

## What Is the LMS?

The LMS (Agentic LMS) is ibl.ai's open-source learning platform. Learners discover courses, programs, and pathways, take courses either by reading units or by learning in conversation with an AI tutor, and build a record of their skills and credentials. Course teams create and author their courses in Studio and run them from the same screens, and administrators issue verifiable certificates and get analytics and organization-wide settings.

The platform runs in production at [lms.ibl.ai](https://lms.ibl.ai) and the source code is available at [github.com/iblai/lms](https://github.com/iblai/lms). It ships as a web application, as desktop apps for macOS, Windows, and Linux, and as mobile apps for iOS and Android.

This documentation section covers every screen of the application: navigation and onboarding, the catalog, the course player, course creation and authoring in Studio, course administration, certificates, learner profiles, analytics, notifications, and organization settings.

## Core Capabilities

#### Course Discovery & Enrollment
A searchable, filterable catalog of courses, programs, and pathways, with free, paid, and invitation-only enrollment. See [Discover](catalog/discover.md) and [Course Page](catalog/course-about.md).

#### AI-Led Courses
Courses can be taught by an AI tutor that knows the course and the unit you are on, teaches by conversation, and can decide when you have completed a unit. On an assessment unit, an agent asks questions and grades the answers. See [Agent Tab](course/agent.md) and [Create an Assessment](studio/create-assessment.md).

#### Course Player
The course outline, progress and grade, unit-by-unit navigation, timed exams, dates, and discussions in one place. See [Course Player](course/layout.md).

#### Course Creation & Authoring
Studio, inside the LMS: create a course in one step, set up its catalog page, schedule, images, outcomes, instructors, and AI agent, and build its sections and units in Studio's outline without signing in again. See [Studio](studio/overview.md), [Create Course](studio/create-course.md), and [Course Outline](studio/course-outline.md).

#### Course Administration
Everything a course team needs inside the course: enrollment and course-team roles, a gradebook with overrides, cohorts, due-date extensions, attempt resets, certificates, downloadable reports, analytics, and advanced settings. See [Administration](course-administration/overview.md).

#### Certificates
Define the certificates your courses and programs award, issue them automatically or by hand, and revoke them. Every issued certificate has its own page that anyone with the link can open, verify, print, and share. See [Certificates](certificates/overview.md) and [Issued Certificate](certificates/issued-certificate.md).

#### Skills & Credentials
Earned, self-reported, and desired skills, a skill leaderboard, and credentials awarded automatically when a course is completed or passed, each with a shareable certificate page. See [Skills](profile/skills.md), [Credentials](profile/credentials.md), and [Education credentials](profile/profile-dialog.md#education-credentials).

#### Programs & Pathways
Multi-course programs with overall progress, and pathways that learners can follow or build for themselves. See [Programs](catalog/programs.md) and [Pathways](catalog/pathways.md).

#### AI Agent Everywhere
An AI agent is one click away on every page, and opens the current course's own agent when you are in a course. See [Navigating the LMS](getting-started/navigation.md#ai-agent-tab).

#### Analytics
Organization-wide dashboards for users, courses, programs, topics, transcripts, memory, AI cost, audit, and revenue, with CSV exports. See [Analytics](analytics/overview.md).

#### Onboarding
An optional Start screen that builds a learner's role and skill profile, and a configurable onboarding flow that ends by introducing an AI assistant. See [Start Screen](getting-started/start-screen.md) and [Onboarding](getting-started/onboarding.md).

#### Multi-Organization, SSO & RBAC
Each organization has its own catalog, branding, and settings, with single sign-on and role-based access control shared with the rest of ibl.ai. See [Organization Settings](organization-settings/overview.md).

## Documentation Map

#### Start
[Signing In](getting-started/signing-in.md) · [Navigating the LMS](getting-started/navigation.md) · [AI Agent Chat](getting-started/ai-agent.md) · [Start Screen](getting-started/start-screen.md) · [Onboarding](getting-started/onboarding.md) · [Reference](getting-started/reference.md)

#### Catalog
[Home](catalog/home.md) · [Discover](catalog/discover.md) · [Course Page](catalog/course-about.md) · [Programs](catalog/programs.md) · [Pathways](catalog/pathways.md)

#### Course
[Course Player](course/layout.md) · [Agent](course/agent.md) · [Course](course/course.md) · [Progress](course/progress.md) · [Dates](course/dates.md) · [Discussions](course/discussions.md) · [Learning Info](course/learning-info.md) · [Instructors](course/instructors.md) · [Bookmarks](course/bookmarks.md)

#### Studio
[Overview](studio/overview.md) · [Create Course](studio/create-course.md) · [Create Program](studio/create-program.md) · [Course Details](studio/course-details.md) · [Course Outline](studio/course-outline.md) · [Create an Assessment](studio/create-assessment.md)

#### Administration
[Overview](course-administration/overview.md) · [Grades](course-administration/grades.md) · [Membership](course-administration/membership.md) · [Cohorts](course-administration/cohorts.md) · [Extensions](course-administration/extensions.md) · [Attempts](course-administration/attempts.md) · [Certificates](course-administration/certificates.md) · [Reports](course-administration/reports.md) · [Analytics](course-administration/analytics.md) · [Settings](course-administration/settings.md) · [Monetization](course-administration/monetization.md) · [Authoring](course-administration/authoring-proctoring.md)

#### Certificates
[Overview](certificates/overview.md) · [Certificate Details](certificates/certificate-details.md) · [Issued Certificate](certificates/issued-certificate.md)

#### Profile
[Profile Dialog](profile/profile-dialog.md) · [Gradebook](profile/gradebook.md) · [Skills](profile/skills.md) · [Credentials](profile/credentials.md) · [Activity](profile/activity.md) · [Pathways](profile/pathways.md) · [Programs](profile/programs.md) · [Courses](profile/courses.md) · [Public Profile](profile/public-profile.md)

#### Analytics
[Overview](analytics/overview.md) · [Users](analytics/users.md) · [Courses](analytics/courses.md) · [Programs](analytics/programs.md) · [Topics](analytics/topics.md) · [Transcripts](analytics/transcripts.md) · [Memory](analytics/memory.md) · [Cost](analytics/costs.md) · [Audit](analytics/audit.md) · [Monetization](analytics/monetization.md) · [Data Reports](analytics/data-reports.md)

#### Notifications
[Inbox](notifications/inbox.md) · [Alerts](notifications/alerts.md) · [Send a Notification](notifications/send-notification.md)

#### Organization
[Organization Settings](organization-settings/overview.md) · [Invites](organization-settings/invites.md) · [Secrets and Network](organization-settings/secrets-and-network.md) · [Billing](organization-settings/billing.md) · [Advanced](organization-settings/advanced.md)

#### Common Components
Shared building blocks that appear across all ibl.ai applications: [Common Components](common-components/overview.md)

## Related Resources

#### Source Code
The full application is open source at [github.com/iblai/lms](https://github.com/iblai/lms). Developer set-up, deployment, and theming are covered in the [LMS developer guide](../developer/lms.md).

#### OS
[OS](../os/overview.md) is ibl.ai's agent platform. The LMS shares its profile dialog, notifications, analytics, and organization settings, and its course agents are built and configured there.
