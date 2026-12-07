# Studio: Course Details

![The Details section of the Foundations of Generative AI course workspace: Basic Information with Organization demo-org-1, Course Number, Course Run, and a View the course page link, then Course Schedule with Course Start and Course End, and the Discard Changes and Save Changes bar at the bottom](../images/studio/studio_details.webp)

## Overview

**Details** holds everything about a course except its content: when it runs, how it is paced, how it is presented on its course page, what learners will get out of it, who teaches it, and how its AI agent behaves. It is the first section of a [course workspace](overview.md#course-workspace), and the one a new course opens on.

Edit any section, then click **Save Changes** in the bar at the bottom; **Discard Changes** puts the form back as it was. "Course details saved." confirms the save. **View Course**, top right, opens the course page learners see.

## Target Audience

**Administrator**

## Features

#### Basic Information
"The nuts and bolts of your course." **Organization**, **Course Number**, and **Course Run** are shown read-only: they make up the course key and cannot change. **View the course page** opens the page where learners enroll in and access the course.

#### Course Schedule
"Dates that control when your course can be viewed. Times are in your local timezone."

- **Course Start** (required): the first day the course begins.
- **Course End**: the last day the course is active.
- **Enrollment Start** and **Enrollment End**: when learners can enroll.

Saving checks that the dates make sense, for example "The course start date must be later than the enrollment start date." or "The course end date must be later than the course start date."

#### Course Pacing
![The Course Pacing section reading "Course pacing cannot be changed once a course has started." with Self-Paced selected over Instructor-Paced, above the Course Details section with Main Course Language set to English](../images/studio/studio_details_pacing.webp)

- **Instructor-Paced**: content and assignments follow the release and due dates you set.
- **Self-Paced**: learners complete the material at any time before the course end date.

Pacing cannot be changed once the course has started, and the choice is greyed out from its start date on.

#### Course Details
**Main Course Language** helps learners find courses taught in a specific language.

#### Course Metadata
**Course Subject**, **Course Level** ("Select skill level."), **Course Tags**, **Course Topics**, and **Promotion Tags** (for example "featured"). Type a tag, topic, or promotion and press Enter or Tab to add it. They feed the catalog's filters and search.

#### Introducing Your Course
![The Introducing Your Course section with Course Title, Course Subtitle, Course Duration "3 weeks", Course Introduction Video, Course Short Description, and Course Description filled in](../images/studio/studio_details_introducing.webp)

"Information for prospective students."

- **Course Title** (required, up to 50 characters): the title on the course page.
- **Course Subtitle** (up to 150 characters).
- **Course Duration**: shown on the course page, for example "6 weeks".
- **Course Introduction Video**: a YouTube video's ID or link.
- **Course Short Description**: shown on course cards, about 150 characters.
- **Course Description**: shown on the course page, up to 1000 characters.
- **Course Overview**: introductions, prerequisites, and FAQs for the course page, in HTML.

#### Course images
![The image fields of Introducing Your Course: Course Card Image and Course Banner Image, each with an asset path, an Upload button, and a preview of a blue starfield image, and Course Video Thumbnail Image below](../images/studio/studio_details_images.webp)

**Course Card Image**, **Course Banner Image**, and **Course Video Thumbnail Image** each take an image path, with a preview. Click **Upload** to add a JPEG or PNG to the course's Files & Uploads and fill in its path, or type the path of an image already there. The card image appears on course cards across the catalog, and the banner behind the title on the course page.

#### Learning Outcomes
![The Learning Outcomes section listing four outcomes, each with a delete button, an Add Outcome button, and the start of Instructor Details below](../images/studio/studio_details_outcomes.webp)

"What learners will be able to do after the course." Each outcome is one line; **Add Outcome** adds another and the bin icon removes one. They appear as the "What you'll learn" list on the course page.

#### Instructor Details
**Add Instructor** adds an instructor card with **Name**, **Title**, **Organization**, **Photo** (the path of a JPEG or PNG in Files & Uploads), and **Biography**; **Remove** takes one away. Instructors appear on the course's [Instructors](../course/instructors.md) tab.

#### Requirements
"Expectations of students taking this course." **Hours of Effort per Week** (as HH:MM) and a **Prerequisite Course** that learners must complete before beginning this one.

#### Agent & Content Mode
![The Agent and Content Mode section with an empty Course Agent ID field and the Hide agent, Enable agent content mode, Enable course content mode, Enable agent autoplay, and Enable agent based completion checkboxes](../images/studio/studio_details_agent.webp)

"Configure the course agent, visibility, and content modes."

- **Course Agent ID**: the unique ID of the agent that teaches the course on its [Agent tab](../course/agent.md).
- **Hide agent**: hide the agent from learners in this course.
- **Enable agent content mode**: learners work through units with the agent. Choose who gets it under **Agent Content Mode Target Users**.
- **Enable course content mode**: learners work through the course content itself, for the users chosen under **Course Content Mode Target Users**.
- **Enable agent autoplay**: agent responses are spoken aloud automatically; learners can turn it off per session.
- **Enable agent based completion**: units are completed when the agent says so, instead of after the usual five seconds on the page.

#### The result
![The course page for Foundations of Generative AI: the banner image behind the title and short description, an Enroll Now button, the course card image, a row with Pacing Self-paced, Price Free, Level General Interest, Language English, Duration 3 weeks, and Effort 02:00, and the What you'll learn list](../images/studio/studio_course_page.webp)

The course page learners see, built from these details: title, short description, banner and card images, pacing, level, language, duration, effort, and the learning outcomes.

## How to Use

#### Step 1: Set the schedule and pacing
Set **Course Start** (and, if you need them, the end and enrollment dates). To change the pacing of a course that has already started, first move **Course Start** to a later date, save, and reload the page; then pick the pacing, save again, and set the start date you want.

#### Step 2: Present the course
Fill in **Introducing Your Course**: title, subtitle, duration, short description, description, and overview. Upload a card image and a banner.

#### Step 3: Say what learners get
Add the **Learning Outcomes** and the **Instructor Details**. If saving fails while an instructor is listed, check the instructor's **Organization**: it currently has to be your organization's key, for example `demo-org-1`.

#### Step 4: Save and check
Click **Save Changes**, then **View Course** to see the course page as learners will.

## Troubleshooting

#### "Could not save the course details. Please try again."
The save was refused. Check the schedule dates and each instructor's **Organization**, then save again. Your edits stay in the form until you save or discard them.

#### An image upload fails
Uploads go to the course's Files & Uploads in Studio and need a Studio session. Open **Outline** once, which signs you in to Studio, then come back to **Details** and upload again.
