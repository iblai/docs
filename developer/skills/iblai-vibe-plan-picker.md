# /iblai-vibe-plan-picker

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/billing/iblai-vibe-plan-picker/SKILL.md`](https://github.com/iblai/base/blob/main/skills/billing/iblai-vibe-plan-picker/SKILL.md). This page is generated — edit it in the repository, not here.

The plan picker is the SDK's `UpgradePackageModal`, from
`@iblai/iblai-js/web-containers`. It lists the platform's plans with
the prices Stripe holds. Choosing a plan takes the person to Stripe and
back. Nothing about plans is built in your app: names, prices and
checkout links come from the ibl.ai backend, and every charge happens
on Stripe. This skill is one step of the credits journey in
`/iblai-vibe-ecommerce`.

![Choose Your Plan: a free-trial user picks Starter, Pro, Max or Ultra](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-plan-picker/iblai-vibe-plan-picker-1-choose.png)

![Change Your Plan: an organization on Max moves up, down, or buys one-time credits](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-plan-picker/iblai-vibe-plan-picker-2-change.png)

> **Common setup (brand, conventions, env files, verification):** see [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## The two modes

| Mode | Who | Title | Each card's button | Extra |
|---|---|---|---|---|
| **Choose** (no `currentPlanKey`) | A free-trial user; a member or visitor of an advertising organization whose credits ran out | "Choose Your Plan" | **Choose Starter**, **Choose Pro**, … (Pro is marked "Most Popular") | Subtitle: "You're on a free trial…", or "Pick a plan now to access our features." on an advertising organization |
| **Change** (`currentPlanKey` set) | An admin of an organization on a plan | "Change Your Plan" | **Current Plan** (disabled), **Upgrade to …**, **Downgrade to …** in plan order | "Just need more credits?" row with **Add One-Time Credits** when you pass `onAddCredits` |

Both modes end the header with "For enterprise code ownership or AI
transformation services, contact our team" (`enterpriseContactUrl`).
A third, single-link mode replaces the plans with one card when you pass
`checkoutUrl`. It is for an app's own join link, as in
`/iblai-vibe-house-journeys`.

## Who opens it

You rarely open it yourself. Every place that sells a plan already does:

| Where | What the person clicks | Mode |
|---|---|---|
| `CreditBalance`, the navbar widget (`/iblai-vibe-credit`) | **Upgrade** (Trial badge) or **Change Plan** | Renders its own picker |
| `BillingTab` (`/iblai-vibe-billing`) | **Upgrade** or **Change Plan** on the Credits card | Renders its own picker |
| A 402 (`/iblai-vibe-credit-exhaustion`) | Nothing: a trial user or an advertising member is out of credits | `CreditExhaustionHandler` renders it from `state.subscription.openPricingModal` |
| The free-trial gate (`useShowFreeTrialDialog().executeWithTrialCheck`) | An admin action (New agent, Invite, Analytics…) while on the trial | Same handler |
| Your own button | Anything you like | `dispatch(setOpenPricingModal(true))` (Step 2) |

## What a choice does

**Choose mode.** `choosePlan` opens the plan's Stripe checkout in the same
tab (natively in a Tauri build). The link already carries the person's
email and the pricing session's `client_reference_id`. Starter is a $0
checkout with no card; a paid plan asks for one. After checkout:

1. The ibl.ai backend creates an organization for the buyer, makes them its
   admin, and puts it on the chosen plan with its starting credits.
2. Stripe returns the person to the picker's `redirectUrl` with
   `platform_key=<new org>`, `stripe_checkout_id`, `email` and `exists`
   added. For an account created by this very checkout, the backend also
   adds a one-time sign-in token.
3. `redirectUrl` is the login page with your app nested inside
   (`loginReturnUrl()`). The login page signs the person in and returns them
   to your app.
4. The person now belongs to two organizations, the platform's `main` and
   their new one. The SDK's organization resolution (`TenantProvider`) moves
   them to the new one, where they are an admin: the widget's badge reads
   **Starter** (or the paid plan) and Billing is theirs.

**Change mode.** `changePlan` asks the backend
(`POST …/stripe/plans/change/ { plan_key }`), which answers one of:

| `status` | When | What the picker does |
|---|---|---|
| `updated` | A recurring plan swapped in place. A dearer one is charged today, a cheaper one from the next renewal | Toast "You're now on the Max plan.", calls `onPlanChanged`, closes |
| `scheduled` | Moving to Starter: it starts at the end of the period (`effective_at`) | Toast with the date, calls `onPlanChanged`, closes |
| `checkout` | The target has no subscription behind it (a one-time plan, or no subscription yet) | Opens that plan's checkout; the plan is set when it completes |

A refusal ("You're already on this plan.", an unpriced plan) shows as a toast
and the dialog stays open.

## Prerequisites

- `/iblai-vibe-credit-exhaustion` Step 1: the `subscription` slice in the
  store and `SubscriptionConfigProvider` above the app (vibe-starter ships
  both).
- `@iblai/iblai-js@^4.3.0`.
- `loginReturnUrl()` in `lib/iblai/auth-utils.ts` (`/iblai-vibe-auth`; vibe-starter ships it).

## Step 1: Mount it once

vibe-starter's `components/credit-exhaustion-handler.tsx`
(`/iblai-vibe-credit-exhaustion` Step 2) already renders the picker from
`state.subscription.openPricingModal`, in choose mode. If your app has that
handler, skip to Step 2. Mount only one: two components reading the same
flag open two dialogs.

## Step 2: Open it from your own button

```tsx
// components/choose-plan-button.tsx
"use client";

import { useDispatch } from "react-redux";
import { setOpenPricingModal } from "@iblai/iblai-js/web-utils";

/** Opens the plan picker that CreditExhaustionHandler renders. */
export function ChoosePlanButton() {
  const dispatch = useDispatch();
  return (
    <button
      type="button"
      className="ibl-button-primary inline-flex items-center rounded-lg px-4 py-2 text-sm font-medium"
      onClick={() => dispatch(setOpenPricingModal(true))}
    >
      See Plans
    </button>
  );
}
```

## Step 3: Change mode on a page of your own

`CreditBalance` and `BillingTab` handle change mode themselves. Build it
yourself only for a page of your own, such as a pricing page inside the
app. The current plan comes from the billing account (`plan_key`, absent
on a trial):

```tsx
// components/change-plan-dialog.tsx
"use client";

import { useGetAccountBillingInfoQuery } from "@iblai/iblai-js/data-layer";
import { getUserEmail, useSubscriptionConfig } from "@iblai/iblai-js/web-utils";
import { UpgradePackageModal } from "@iblai/iblai-js/web-containers";
import { loginReturnUrl } from "@/lib/iblai/auth-utils";
import { resolveAppTenant } from "@/lib/iblai/tenant";

export function ChangePlanDialog({
  open,
  onClose,
  onAddCredits,
}: {
  open: boolean;
  onClose: () => void;
  onAddCredits?: () => void;
}) {
  const org = resolveAppTenant();
  // The platform's main organization (`main`): the only one that lists and
  // changes plans. Never this app's organization.
  const { mainTenantKey: platformMainOrg } = useSubscriptionConfig();
  const { data: account, refetch } = useGetAccountBillingInfoQuery({ platform_key: org });

  if (!open) return null;
  return (
    <UpgradePackageModal
      open={open}
      onClose={onClose}
      redirectUrl={loginReturnUrl()}
      mainPlatformKey={platformMainOrg}
      sourcePlatformKey={org}
      currentUserEmail={getUserEmail() ?? ""}
      currentPlanKey={account?.plan_key ?? null}
      onPlanChanged={() => void refetch()}
      onAddCredits={onAddCredits}
    />
  );
}
```

## Step 4: The bullets on each card

Names, taglines, prices and intervals come from Stripe through the
backend. The bullets are yours: `SubscriptionConfigProvider`'s
`planFeatures`, filled from `NEXT_PUBLIC_PLAN_FEATURES_FREE|PRO|MAX|ULTRA`
(`|`-separated, `**text**` in bold). The env lines and the OS's wording are
in `/iblai-vibe-credit-exhaustion` Step 4. A prop wins over the provider; an
empty list keeps the SDK's built-in bullets. Keep them industry-neutral
unless the app serves one audience.

## Verify

Run `/iblai-vibe-ops-test` before telling the user the work is ready, and
give every page, control and state this skill added its own checkpoint (one
Playwright test titled `<ID> · …` in `e2e/journeys/`, listed in
`e2e/coverage.json`; `pnpm e2e:coverage` must pass). Then:

1. `pnpm build` and `pnpm test` pass.
2. Choose mode: click your button (or, signed in as anyone, run
   `document.dispatchEvent(new CustomEvent('creditsexhausted', { detail: { type: 'credits.exhausted', pricing_table: { pricing_table_id: 'x', publishable_key: 'x' } } }))`
   in the console as a non-admin). "Choose Your Plan" shows four cards with
   prices and your bullets; console clean; no sideways scroll at phone width.
3. The round trip, with a freshly signed-up account (a free trial on
   `main`): **Choose Starter** → Stripe's $0 checkout (no card) → back on
   your app, now on a new organization as its admin; the navbar widget says
   **Starter**. Never run it against a real customer account.
4. Change mode, as an admin on a plan: the current card reads **Current
   Plan**; **Add One-Time Credits** opens Add Credits.

## Props

`<UpgradePackageModal>` from `@iblai/iblai-js/web-containers`:

| Prop | Type | Description |
|---|---|---|
| `open`, `onClose` | `boolean`, `() => void` | The dialog's state (vibe-starter binds `state.subscription.openPricingModal`) |
| `redirectUrl` | `string` | Where Stripe sends the person back: `loginReturnUrl()`, the login page with the app's origin nested. The pricing session refuses a domain it does not allow, and your app's domain is not on that list (400 "Redirect URL domain is not allowed") |
| `sourcePlatformKey` | `string` | The organization the person is on now |
| `mainPlatformKey` | `string` | The platform's main organization, `useSubscriptionConfig().mainTenantKey` (`main` on hosted ibl.ai). Never `NEXT_PUBLIC_MAIN_TENANT_KEY`: with your organization in the slot, Change Plan is refused (404) |
| `currentUserEmail` | `string` | Pre-fills Stripe Checkout |
| `currentPlanKey` | `string \| null` | Change mode: `free` (Starter), `premium` (Pro), `max`, `ultra`, or another key the backend names. Unset for choose mode |
| `planFeatures` | `Record<string, string[]>` | Bullets by plan key; defaults to the provider's |
| `enterpriseContactUrl` | `string` | The "contact our team" link (default `https://ibl.ai/contact`; `""` drops the sentence) |
| `onPlanChanged` | `(result) => void` | Change mode, after `updated` / `scheduled`: refetch the billing info |
| `onAddCredits` | `() => void` | Change mode: shows the **Add One-Time Credits** row |
| `title`, `description` | `string` | Replace the header's words (the default picks the trial or advertising line) |
| `checkoutUrl`, `ctaLabel`, `features`, `footerNote` | `string`, `string[]` | Single-link mode: one card that opens `checkoutUrl` |
| `className` | `string` | Layout only |

## Platform data

| Hook / call | Purpose |
|---|---|
| `useStripeUpgrade({ redirectUrl, sourcePlatformKey, mainPlatformKey, currentUserEmail })` → `plans`, `loadPlans`, `choosePlan`, `changePlan` | What the picker calls (`@iblai/iblai-js/web-utils`) |
| `STRIPE_PLAN_KEYS`, `STRIPE_PLAN_FALLBACK_NAMES` | `free`, `premium`, `max`, `ultra`, in order; the names when Stripe has none |
| `useGetStripePricingPageSessionQuery` | `GET /dm/api/service/platforms/{main}/stripe/pricing-page-session/?redirect_url=…` → `plans[]` (`key`, `name`, `checkout_url`, `price_amount`, `price_currency`, `price_interval`; prices null when Stripe could not be read) and `client_reference_id`. Answers without sign-in |
| `useChangeStripePlanMutation` | `POST /dm/api/service/platforms/{main}/stripe/plans/change/` `{ plan_key }` → `{ status, plan, checkout_url, effective_at }` |
| `useGetAccountBillingInfoQuery({ platform_key })` | `plan_key` / `plan_name` for change mode |

Queries from `@iblai/iblai-js/data-layer`. REST twin:
[`/iblai-api-billing`](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-api-billing/SKILL.md).

## Important Notes

- **One main organization, the platform's.** Plans are listed and changed
  only on `main`; `mainPlatformKey` is always
  `useSubscriptionConfig().mainTenantKey`.
- **The return needs the redirect origin allowed.** The login page returns
  only to an origin in the organization's allowed redirect origins
  (`CLAUDE.md`, lifecycle step 9). Add localhost and your deployed origin.
- **A paid plan needs a real card; test in Stripe's test mode.** On a
  staging backend use Stripe's published test card. Never complete a paid
  checkout against a production account to try the flow.
- **Apple builds.** A desktop or iOS build that may not sell in-app gets
  `AppleRestrictionModal` from the 402 flow instead of a checkout
  (`/iblai-vibe-ops-build`).
- **Brand guidelines**: [BRAND.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/BRAND.md)

## Related skills

- `/iblai-vibe-ecommerce`: the whole journey, sign-up to added credits
- `/iblai-vibe-credit`: the navbar widget's Upgrade / Change Plan
- `/iblai-vibe-billing`: the Billing page's Upgrade / Change Plan
- `/iblai-vibe-credit-exhaustion`: the 402 and the free-trial gate that open it
- `/iblai-vibe-house-journeys`: the single-link mode in an ibl.ai official app
