# Studio: Overview

![Studio home with the Content filters (Courses checked, Programs unchecked) and Language, Level, Topics, Tags, Subject, Format, Price, and Certificate facets on the left, a Search courses box, a Create Course button, and cards for the Introduction to Linux and Foundations of Generative AI courses](../images/studio/studio_home.webp)

## Overview

Studio is where administrators build their organization's courses and programs without leaving the LMS. It lists everything the organization offers, creates new courses and programs, and opens each course in a workspace with its details, its outline, and the tools for running it.

Open it from the **Studio** icon (a pencil and ruler) in the left rail. Studio opens in the same tab, inside the LMS frame, at `/platform/<organization>/studio`.

## Target Audience

**Administrator**

Platform administrators and department administrators see Studio, in **Admin** mode. Everyone else, and administrators who switch to **User** mode, do not see the icon, and opening a Studio address directly sends them back to the LMS.

## Features

#### Course and program cards
Each card shows the course or program image, a **COURSE** or **PROGRAM** badge, and its name. Click a card to open it: a course opens in its [course workspace](#course-workspace), a program in its program page.

#### Content filters
**Courses** and **Programs** choose what the list shows. Courses is checked by default; check **Programs** to list programs as well. The search box placeholder follows the choice ("Search courses" or "Search courses and programs").

#### Facets
**Language**, **Level**, **Topics**, **Tags**, **Subject**, **Format**, **Price**, and **Certificate** narrow the list. Each opens to the values found in your catalog.

#### Search
Type in the search box to find courses (and programs) by name.

#### Create
With only Courses checked, the button reads **Create Course** and opens the [Create Course](create-course.md) dialog. With Programs checked as well, it reads **Create** and opens a menu:

![The Create menu open below the Create button, listing Course and Program, with both Courses and Programs checked in the Content filters](../images/studio/studio_create_menu.webp)

- **Course**: the [Create Course](create-course.md) dialog.
- **Program**: the [Create Program](create-program.md) dialog. Enter a **Program name**; the **Program ID** is filled in from it (letters, digits, hyphens, and underscores). The ID identifies the program in its URL and cannot be changed later.

A new course appears in the list once the catalog has indexed it, which can take a while. **Continue in Studio** in the creation dialog opens its workspace straight away, so you can keep working in the meantime.

#### Course workspace
![The Studio workspace of Foundations of Generative AI on its Certificates section: the breadcrumb Studio › Foundations of Generative AI and a View Course link at the top, a navigation column with Details and Outline, then Learners (Grades, Membership, Cohorts, Extensions, Attempts, Certificates), Insights (Reports, Overview, Analytics), and Course (Settings), and the course's Certificate of Completion with one Active copy](../images/studio/studio_course_certificates.webp)

A course opens with a breadcrumb (**Studio** › the course name), a **View Course** link to the course page learners see, and a navigation column:

| Group | Section | What it does |
|---|---|---|
| | **Details** | The course's settings, dates, marketing copy, images, outcomes, instructors, and agent options. See [Course Details](course-details.md) |
| | **Outline** | Sections, subsections, units, and their content, in Studio's own editor. See [Course Outline](course-outline.md) |
| Learners | **Grades** | See [Grades](../course-administration/grades.md) |
| Learners | **Membership** | See [Membership](../course-administration/membership.md) |
| Learners | **Cohorts** | See [Cohorts](../course-administration/cohorts.md) |
| Learners | **Extensions** | See [Extensions](../course-administration/extensions.md) |
| Learners | **Attempts** | See [Attempts](../course-administration/attempts.md) |
| Learners | **Certificates** | See [Course Certificates](../course-administration/certificates.md) |
| Insights | **Reports** | See [Reports](../course-administration/reports.md) |
| Insights | **Overview** | The course at a glance: enrolled learners, course team, cohorts, and graded subsections |
| Insights | **Analytics** | See [Analytics](../course-administration/analytics.md). Shown with analytics access |
| Course | **Settings** | See [Settings](../course-administration/settings.md) |
| Course | **Monetization** | Sell access to the course. See [Monetization](../course-administration/monetization.md). Shown when your organization can sell courses and you have permission to sell |

The Learners, Insights, and Settings sections are the same tools the course's [Administration tab](../course-administration/overview.md) holds, here beside the course's details and outline.

#### Deleting a course
An organization admin can delete a course from its Studio page: open the course from Studio home, then select **Delete Course** at the top right. The dialog shows the course name and ID to check before you confirm with **Delete Course**.

Deleting a course is permanent. Its content cannot be restored, and learners' enrollments, grades and certificates are left without a course. If learners have already used the course, archive it instead by setting a **Course End** date in the past on its [Details](course-details.md) page.

Only admins of the organization that owns the course can delete it; other authors do not see the option. After deleting, you return to Studio home and the course leaves your lists straight away. Other people may still see it in the catalog until the catalog updates. If the course cannot be deleted, the dialog says why and nothing is deleted.

## How to Use

#### Step 1: Find a course
Open **Studio**, then search or use the facets. Check **Programs** to include programs.

#### Step 2: Open its workspace
Click the course's card. It opens on **Details**.

#### Step 3: Create something new
Click **Create Course** and follow [Create Course](create-course.md), or **Create** › **Program** and follow [Create Program](create-program.md).
