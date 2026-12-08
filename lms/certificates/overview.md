# Certificates: Overview

![The Certificates page: Type, Course, and Awarded filters on the left, a Search certificates box, a Create Certificate button, and one card for Certificate of Completion with a Course Certificate badge and a preview of the certificate, earned on Foundations of Generative AI](../images/certificates/certificates_list.webp)

## Overview

**Certificates** is where administrators define the certificates their courses and programs award, then issue or revoke them. A certificate is defined once, attached to the courses (or programs) it is earned on, and then issued to learners: automatically when they pass or complete the course, or by hand.

Each certificate a learner receives is a verifiable page with its own link that they can share. See [Issued Certificate](issued-certificate.md).

Open it from the **Certificates** icon (a document with a badge) in the left rail. The page reads "Define the certificates your courses and programs award, then issue or revoke them." Certificates for a single course are also listed on that course's [Certificates section](../course-administration/certificates.md).

## Target Audience

**Administrator**

Platform administrators and department administrators see Certificates, in **Admin** mode.

## Features

#### Certificate cards
Each card shows a preview of the certificate, its type (**COURSE CERTIFICATE** or **PROGRAM CERTIFICATE**), its name, and the courses or programs it is earned on. Click a card to open the certificate's [details](certificate-details.md), where it is issued, edited, and revoked.

#### Filters and search
**Type**, **Course**, **Program**, **Pathway**, and **Awarded** narrow the cards, each value with a count; a filter shows once some certificate has a value for it. **Search certificates** finds them by name.

#### Empty state
![The Certificates page with no certificates: "No content filters found." on the left and "No certificates yet. Create one to start issuing." in the main area, beside the Create Certificate button](../images/certificates/certificates_empty.webp)

Until the first certificate exists, the page reads "No certificates yet. Create one to start issuing."

#### Create Certificate
![The Create Certificate dialog with Name "Certificate of Completion", a Description, Type set to Course certificate, Issue automatically set to When the learner passes the course, and Foundations of Generative AI picked under Courses, with Introduction to Linux offered below the course search](../images/certificates/certificates_create.webp)

**Create Certificate** opens a dialog: "Define a certificate and attach it to the courses or programs it is earned on."

- **Name** (required), for example "Certificate of Completion".
- **Description**: what the certificate recognises.
- **Type**: **Course certificate** or **Program certificate**. The type decides whether you attach courses or programs.
- **Issue automatically**: **When the learner passes the course** (once they reach the passing grade) or **When the learner completes the course** (once every unit is complete). You can also issue it by hand at any time.
- **Courses** (or **Programs**): search by name and pick at least one. Learners earn the certificate on those.

Click **Create Certificate**. "Certificate created" confirms it and the card appears. Your organization is the issuer, so no issuer is asked for; if the organization has no certificate issuer yet, the dialog says so and the certificate cannot be saved.

The type and the attached courses or programs cannot be changed once the certificate exists. To award it somewhere else, create another certificate.

## How to Use

#### Step 1: Create the certificate
Open **Certificates**, click **Create Certificate**, name it, choose when it is issued automatically, pick the courses it is earned on, and click **Create Certificate**.

#### Step 2: Let learners earn it
Learners who pass (or complete) an attached course receive it automatically.

#### Step 3: Issue it by hand
Open the certificate and click **Issue Certificate** to award it to learners directly. See [Certificate Details](certificate-details.md).
