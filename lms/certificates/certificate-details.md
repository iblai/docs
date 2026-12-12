# Certificates: Certificate Details

![The Certificate of Completion details page: the description, Type Course certificate, Issuer Demo Org, Awarded When the learner passes the course, and Created Dec 7, 2026, with Issue Certificate, Edit, and Delete buttons; an Earned on card listing the Foundations of Generative AI course; and an Issued certificates table with one Active row for Michael Animashaun](../images/certificates/certificate_details.webp)

## Overview

A certificate's details page shows what the certificate is, where it is earned, and everyone who holds it. It is where you issue the certificate by hand, change how it is named and issued, revoke a copy, or delete the certificate.

Open it by clicking a card on [Certificates](overview.md), or **Manage** on a course's [Certificates section](../course-administration/certificates.md). **All certificates** leads back to the list.

## Target Audience

**Administrator**

## Features

#### Summary
The title bar names the certificate, its type, and its issuer ("Course certificate · Issued by Demo Org"). Below: the description, **Type**, **Issuer** (your organization), **Awarded** (when it is issued automatically), and **Created**.

#### Earned on
"Learners receive this certificate for these courses and programs." Each course or program links to its page.

#### Issued certificates
"Everyone who holds this certificate. Revoking one withdraws it straight away." For each copy: the **Learner** (name and username), what it was **Earned for**, the **Issued** date, and its **Status**:

- **Active**, with two actions: **View public certificate** opens the [certificate page](issued-certificate.md) in a new tab, and **Revoke** withdraws it.
- **Revoked**, with an icon whose tooltip gives the reason.

With none yet: "No certificates issued yet." Longer lists are paged.

#### Issue Certificate
![The Issue "Certificate of Completion" dialog: Earned for set to Course: Foundations of Generative AI, Michael Animashaun picked under Learners, a learner search for "demoadmin" offering Demo Admin, and Cancel and Issue Certificate buttons](../images/certificates/certificate_issue.webp)

"Pick the learners and the course or program they earned it for."

- **Earned for**: the course or program the copy is for. With a single one attached, it is already chosen.
- **Learners**: search your organization's users by name, email, or username, and click each one to add them. Pick as many as you need.

Click **Issue Certificate** (or **Issue to {n} learners**).

You can also issue from a course's [Certificates section](../course-administration/certificates.md), with that course already chosen.

![The same dialog after issuing, with a green notice "Issued to Michael Animashaun." and Issue to More Learners and Done buttons, and a "Certificate issued" toast](../images/certificates/certificate_issue_result.webp)

The dialog confirms who received it. Anyone who already holds an active copy for that course, or who could not be found, is listed as skipped. **Issue to More Learners** starts again; **Done** closes the dialog, and the new copies appear in the table.

#### Edit
![The Edit Certificate dialog with Name, Description, a greyed-out Type with the note that it is fixed, Issue automatically, and Attached to showing Foundations of Generative AI with the note that courses and programs are fixed once a certificate exists](../images/certificates/certificate_edit.webp)

"Change how this certificate is named and issued." **Name**, **Description**, and **Issue automatically** can change; the **Type** and the courses or programs it is **Attached to** cannot. Click **Save Changes** ("Certificate updated").

#### Revoke
![The Revoke Certificate dialog: "Michael Animashaun will lose "Certificate of Completion" for Foundations of Generative AI. The certificate link stops working straight away." with a required Reason box and Cancel and Revoke Certificate buttons](../images/certificates/certificate_revoke.webp)

**Revoke** on an issued copy asks for a **Reason** (required). Click **Revoke Certificate** ("Certificate revoked"). The copy shows as Revoked, and its certificate page answers "Certificate not found" from then on.

#### Delete
![The Delete "Certificate of Completion"? dialog: "The certificate definition is removed for good. It cannot be deleted while learners still hold an active copy — revoke those first." with Cancel and Delete Certificate buttons](../images/certificates/certificate_delete.webp)

**Delete** removes the certificate definition for good ("Certificate deleted"). It is refused while learners still hold an active copy: revoke those first. Revoked copies do not block it.

## How to Use

#### Step 1: Issue the certificate by hand
Click **Issue Certificate**, search for each learner and add them, and click **Issue Certificate**.

#### Step 2: Check who holds it
Look through **Issued certificates**, and click the external-link icon on a row to see that learner's certificate page.

#### Step 3: Withdraw a copy
Click the revoke icon on its row, give a reason, and click **Revoke Certificate**.

#### Step 4: Retire the certificate
Revoke any active copies, then click **Delete** and **Delete Certificate**.
