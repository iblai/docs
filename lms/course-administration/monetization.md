# Course Administration: Monetization

![The Administration tab's Monetization section for AI for Education, headed Sell Access to this Course: a One-time purchase price of $49.99 with its description and one feature, the Sell Access switch turned on, the Checkout Link with a copy icon, and Advanced Settings](../images/course-administration/course_admin_monetization.webp)

## Overview

**Monetization** sells access to a course. You connect your organization's Stripe account once, set a price, and share a checkout link. People who haven't bought the course see its price and a **Purchase Now** button instead of the course content.

It sits under **Course** in the Administration navigation, at `/platform/<organization>/course-content/<course id>/monetization`. The same section is in the course's [Studio workspace](../studio/overview.md#course-workspace).

For the learner's side, see [Buying a course](../catalog/course-about.md#buying-a-course).

## Target Audience

**Administrator** | **Course staff**

The section appears when your organization can sell courses and you have permission to sell.

## Features

#### Stripe
![Monetization before Stripe is connected: "To sell this course, connect your organization's Stripe account first. Payments go to that account, and Stripe brings you back here to set a price.", with a Stripe card marked Not Configured and a Configure Stripe button](../images/course-administration/course_admin_monetization_connect_stripe.webp)

Payments go to your organization's own Stripe account. You connect it once, and it covers every course, program, and agent the organization sells. The card shows where you are:

| Status | What it means | Button |
|---|---|---|
| **Not Configured** | No Stripe account is connected yet | **Configure Stripe** |
| **Incomplete** | Setup was started but not finished | **Complete Setup** |

Once Stripe is ready, the card gives way to the pricing form.

Only the organization's owner can connect Stripe. Until it is ready, everyone else sees "Stripe isn't connected for this organization yet. Ask your organization's owner to connect it."

#### Pricing
![The price form with 49.99 in Price (USD), One-time selected under Billing, One-time purchase as the Name, a closed More Options section, the note "Adding this price turns Sell Access on.", and an Add Price button](../images/course-administration/course_admin_monetization_price.webp)

"How much people pay for access. Add more than one to offer a choice."

- **Price (USD)**: the amount.
- **Billing**: **One-time**, **Monthly**, or **Yearly**.
- **Name**: what people see on the payment page.
- **More Options**: an optional **Description** and a list of **Features**. Buyers see both before they pay.

Each saved price has a pencil to edit it and a bin to delete it.

![The price form with More Options open, showing the description "Pay once and keep access to the whole course." and the feature "All modules and assessments"](../images/course-administration/course_admin_monetization_price_more_options.webp)

#### Sell Access
"People must buy a plan to use this course." The switch saves by itself. It is locked until the course has a price, turns on when you add a price, and turns off when you delete the last one.

#### Checkout Link
A direct link to the payment page. "Send this link to your customers. It opens the payment page." It works for people who are not signed in and for people without an account: they see the price first, then sign in or sign up when they click **Pay**.

#### Advanced Settings
![Advanced Settings open, with Allow Free Tier off, Trial Period (Days) at 0, Existing Users set to Free Forever, and a Save button](../images/course-administration/course_admin_monetization_advanced.webp)

| Setting | What it does |
|---|---|
| **Allow Free Tier** | Lets people use basic features without paying. It must be on for a trial period to apply |
| **Trial Period (Days)** | Free days before the first charge, on **Monthly** and **Yearly** prices. Only for people who have never had a plan for this course. `0` means no trial |
| **Existing Users** | What happens to people who were enrolled before the course went on sale. **Require Subscription** (the default): they have to buy a plan too, and lose access until they pay. **Free Forever**: they keep free access, and only new people pay |

Click **Save** after changing any of these.

## How to Use

#### Step 1: Open Monetization
Open the course, click **Administration**, then **Monetization** under **Course**.

#### Step 2: Connect Stripe
Skip this step if you already see **Pricing**.

Click **Configure Stripe** and fill in Stripe's form. Have these ready:

- a phone number that can receive a text message
- your business type, legal name, address, and tax ID
- the details of the person who represents the business
- the bank account that should receive the payouts

On **Review and submit**, check each section. If one is marked "Incomplete", click **Edit** to finish it. Then click **Agree and submit**.

![Stripe's Review and submit page for a test account, with Business type, Business details, Public details, and Management and ownership sections, each with an Edit button](../images/course-administration/course_admin_monetization_stripe_review.webp)

Stripe brings you back to the same course, with the message "Stripe is connected. Set a price to start selling."

![The course's Monetization section after returning from Stripe, with an empty price form, a locked Sell Access switch, and the message "Stripe is connected. Set a price to start selling."](../images/course-administration/course_admin_monetization_stripe_connected.webp)

The screenshots use a Stripe test account, so Stripe shows "You're using a test account with test data."

#### Step 3: Decide what happens to people already enrolled
Do this **before** you add the first price, because adding it starts selling straight away.

Open **Advanced Settings**. To let people who are already enrolled keep free access, set **Existing Users** to **Free Forever** and click **Save**. Otherwise they have to buy a plan like everyone else.

If selling has already started, choose **Free Forever**, click **Save**, then turn **Sell Access** off and on again. People who were enrolled before the course first went on sale get their free access back.

#### Step 4: Set a price
Enter the **Price (USD)**, choose the **Billing**, and check the **Name**. Open **More Options** to describe what buyers get. Click **Add Price**: **Sell Access** turns on and the course is on sale.

To offer a choice, such as a monthly and a yearly plan, click **Add Price** again.

#### Step 5: Share the checkout link
Click the copy icon next to **Checkout Link** and send the link to your customers, or put it on your website. People already in your organization can also buy from the [course page](../catalog/course-about.md#buying-a-course).

#### Step 6: Follow your sales
Open [Analytics: Monetization](../analytics/monetization.md) to see revenue, sales, and who has access. The [organization's Monetization settings](../organization-settings/overview.md#monetization) show the same totals, every item on sale, and a link to your Stripe dashboard.

#### Step 7: Stop selling
Turn **Sell Access** off. People no longer have to pay to use the course. Your prices and link are kept, so you can turn it on again later. Adding a new price while it is off also turns it back on.

This doesn't cancel plans people already have. Anyone on a monthly or yearly plan keeps being charged until the plan is cancelled.
