# /iblai-vibe-ecommerce

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/billing/iblai-vibe-ecommerce/SKILL.md`](https://github.com/iblai/base/blob/main/skills/billing/iblai-vibe-ecommerce/SKILL.md). This page is generated — edit it in the repository, not here.

How a stranger becomes a paying ibl.ai organization, inside your app. The
whole journey runs on SDK components and the ibl.ai backend with Stripe;
your app mounts the pieces and points the return trip at itself. This page
walks the journey once, with screenshots from the OS (os.ibl.ai) and the LMS,
then lists the sub-skill that wires each step. It builds nothing itself.

This is how your **organization** pays ibl.ai (rail A in
`/iblai-vibe-pricing`). To charge **your own users** for your app or for items
inside it, see `/iblai-vibe-monetization-app-paywall` or
`/iblai-vibe-monetization`.

> **Common setup (brand, conventions, env files, verification):** see [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).
> Terms: [docs/glossary.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/glossary.md).

## The journey

### 1. Sign up

The person signs up on the ibl.ai auth page (`<auth>/account/create`),
reached from your app's sign-in with `redirect-to` set to your origin. Every
new account joins the platform's main organization, `main`, on a **free
trial** with trial credits. `/iblai-vibe-auth` wires the sign-in; nothing
about billing happens yet.

![Sign up on the ibl.ai auth page](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-ecommerce/iblai-vibe-ecommerce-1-sign-up.png)

### 2. Land on the free trial

Back in the app, the person is a member of `main` only, and not its admin:
that is the free trial (`useUserIsOnTrial()`). They may chat. The navbar's
credit widget shows the **Trial** badge and an **Upgrade** button. Admin
actions (create an agent, invite people, Analytics) are trial-gated: they
open the plan picker instead of failing.

![The credit widget on the free trial: Trial badge, Upgrade](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-ecommerce/iblai-vibe-ecommerce-2-trial.png)

Sub-skills: `/iblai-vibe-credit` (the widget), `/iblai-vibe-credit-exhaustion`
Step 3 (the trial gate).

### 3. Choose a plan

**Upgrade** opens the plan picker: **Starter** ($0, no card), **Pro**,
**Max**, **Ultra**, priced from Stripe, with your own bullets on each card.

![Choose Your Plan](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-plan-picker/iblai-vibe-plan-picker-1-choose.png)

Sub-skill: `/iblai-vibe-plan-picker`.

### 4. Check out on Stripe

The chosen plan's Stripe checkout opens in the same tab, with the person's
email filled in. Starter asks for no card; a paid plan does. The page is
Stripe's, so there is nothing to build or style.

![Stripe checkout for the Starter plan](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-ecommerce/iblai-vibe-ecommerce-4-checkout.png)

### 5. Come back with an organization

When checkout completes, the backend creates an organization for the
person, makes them its admin and puts it on the plan with its starting
credits. Stripe sends them back through the picker's `redirectUrl` (the
login page with your app nested inside, `loginReturnUrl()`), and they arrive
in your app with `platform_key=<new org>`, `stripe_checkout_id`, `email` and
`exists` on the URL (plus a one-time sign-in token for an account this
checkout created). They now belong to `main` and to their new organization,
and the SDK's organization resolution moves them onto the new one, in Admin
mode. The widget's badge reads **Starter** (or the paid plan) with **Change
Plan** and **Add Credits**, and Billing is theirs.

![Back in the app as the admin of a new organization on Starter](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-ecommerce/iblai-vibe-ecommerce-5-new-organization.png)

The return only works when your origin is in the organization's allowed
redirect origins (`/iblai-vibe-auth`). Sub-skill: `/iblai-vibe-plan-picker`
("What a choice does").

### 6. Add credits

Usage draws the balance down. **Add Credits** (the widget or Billing) offers
$20 / $50 / $100 or another amount. A new organization has no card yet, so
the dialog says so and **Continue** opens Stripe's customer portal to add
one; back on your page the charge goes through and the balance goes up
($20 buys 20,000 credits at 1,000 credits = $1). Once a card is on file,
Add Credits charges it at once, and the **Auto Recharge** section appears
(**Manage Usage** sets its threshold, amount and spending limit).

![Add Credits with no card on file yet](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-billing/iblai-vibe-billing-add-credits-no-card.png)

![Billing after the first top-up: Starter, 23,998 credits, Auto Recharge on](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-billing/iblai-vibe-billing.png)

Sub-skills: `/iblai-vibe-credit`, `/iblai-vibe-billing`.

### 7. Run out of credits

The ledger refuses with a `402`: a chat message, a training run, any call
it meters. The SDK shows one toast and opens the one next step for that
person:

| Who | Toast | Next step |
|---|---|---|
| An admin | "You've run out of credits. Add credits to continue." | Billing (step 6) |
| A free-trial user | "You've run out of your free trial credits. Pick a plan to continue." | The plan picker (step 3) |
| A member of an advertising organization | "Your organization has run out of credits. Pick a plan to continue." | The plan picker |
| An anonymous visitor of an advertising organization's public agent | none | The plan picker |
| Any other member | "Your organization has run out of credits." | Contact your administrator (below) |
| A desktop or iOS build that may not sell in-app | none | The Apple restriction notice |

![The LMS when its admin runs out: the toast, and Billing open at page size](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-ecommerce/iblai-vibe-ecommerce-7-out-of-credits.png)

![A member's notice: Your organization has run out of credits, Contact Now](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-credit-exhaustion/iblai-vibe-credit-exhaustion-2-contact-admin.png)

The same happens when the agent is the OS embedded with `<agent-ai>`: the
embed hands the 402 to your page, so the picker or Billing opens at page
size instead of inside the chat widget (the LMS does this). Sub-skill:
`/iblai-vibe-credit-exhaustion`.

### 8. Change plan

An admin on a plan gets **Change Plan** in the widget and on Billing. The
picker marks the current plan; a dearer recurring plan is swapped in and
charged today, a cheaper one from the next renewal, and Starter waits for
the end of the period.

![Change Your Plan](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/billing/iblai-vibe-plan-picker/iblai-vibe-plan-picker-2-change.png)

Sub-skill: `/iblai-vibe-plan-picker`.

## The sub-skills

| Skill | Kind | What it wires | Journey steps |
|---|---|---|---|
| `/iblai-vibe-credit` | ui | `CreditBalance`, the navbar widget: badge, balance, Upgrade / Change Plan / Manage Usage / Add Credits | 2, 6, 8 |
| `/iblai-vibe-plan-picker` | ui | `UpgradePackageModal`: choose and change mode, the Stripe round trip, plan bullets | 3, 4, 5, 8 |
| `/iblai-vibe-credit-exhaustion` | ui | The store slices, `SubscriptionConfigProvider`, `CreditExhaustionHandler` (402 routing), the free-trial gate, the `<agent-ai>` hand-off | 2, 7 |
| `/iblai-vibe-billing` | ui | `BillingTab`, the account's billing: Credits, Spend Limits, Agent Limits, User Limits | 6, 8 |
| `/iblai-vibe-agent-billing` | ui | One agent's spend caps (a `429`, not a `402`) | beside 7 |
| `/iblai-api-billing`, `/iblai-api-spend-caps` | api | The same data over REST, for a server or a script | all |
| `/iblai-vibe-house-journeys` | ui | Only for an app the user calls an ibl.ai official app: sample data on the trial, a single "Upgrade for free" link | 2, 3 |
| `/iblai-vibe-pricing` | guide | Choosing how money works overall, including charging your own users | before 1 |

## Wiring it into an app

vibe-starter ships every piece but the embed. For an existing app, in this
order:

1. Sign-in that returns to your origin, and `loginReturnUrl()` in
   `lib/iblai/auth-utils.ts` (`/iblai-vibe-auth`).
2. The `subscription`, `topBanner` and `appleRestriction` reducers and
   `SubscriptionConfigProvider` (`/iblai-vibe-credit-exhaustion` Step 1).
   Leave `mainTenantKey` at the SDK's default `main`.
3. `CreditExhaustionHandler` once in the signed-in layout, and the data
   layer's `402` handler (`/iblai-vibe-credit-exhaustion` Step 2).
4. `CreditBalance` in the navbar behind `isPlatformNavbarCreditBalanceVisible`
   (`/iblai-vibe-credit`).
5. `BillingTab` on an admin page (`/iblai-vibe-billing`), and that page as
   the provider's `openBillingTab`.
6. `executeWithTrialCheck` around admin actions
   (`/iblai-vibe-credit-exhaustion` Step 3).
7. The plan bullets in `NEXT_PUBLIC_PLAN_FEATURES_*`, and
   `NEXT_PUBLIC_STRIPE_ENABLED` (on by default)
   (`/iblai-vibe-credit-exhaustion` Step 4).
8. Optional: an embedded OS agent with `handleCreditExhaustion`
   (`/iblai-vibe-credit-exhaustion` Step 5).

## Reference apps

Both ibl.ai apps run the whole journey on the SDK. Read them when a sub-skill
leaves a question open:

| Piece | OS (`iblai/os`) | LMS (`iblai/lms`) |
|---|---|---|
| Provider, 402 handler | `providers/index.tsx` (`SubscriptionConfigProvider`; a paywall-aware wrapper keeps item paywalls out of the credits flow) | `providers/index.tsx` (`isPaywallResponse` splits paywall 402s from credits 402s) |
| Picker, contact-admin, Apple notice | `components/modals/modal-container.tsx` | `components/credit-exhaustion-handler.tsx` |
| Credit widget | the agent page's nav bar (`CreditBalance`) | `components/nav-bar.tsx` (`PlatformNavbar` `creditBalance`) |
| Billing | the profile modal's Billing tab, opened by `?profileTab=billing` | the same, opened by the sidebar on `?profileTab=billing` |
| Trial gate | sidebar footer and user menu (`showTrialGatedAdminMenu`, `executeWithTrialCheck`) | `components/app-sidebar/index.tsx`, same calls |
| Embedded agent hand-off | `lib/handlers.ts` relays the `credits.exhausted` frame to the host page | `<agent-ai handleCreditExhaustion>` in the chat button and course chat |
| Plan bullets | `NEXT_PUBLIC_PLAN_FEATURES_*` → `config.planFeatures()` | the same, with course-flavoured defaults |

## Verify the journey

Run it once on a staging backend with a freshly signed-up account, never a
customer's, and Stripe in test mode:

1. Sign up through your app's sign-in; you land back on the app.
2. The widget says **Trial** with **Upgrade**; an admin action opens the picker.
3. **Choose Starter** → Stripe's $0 checkout → back on the app.
4. You are now an admin of a new organization; the widget says **Starter**.
5. **Add Credits** → $20 → **Continue** → a card in Stripe's portal (its
   test card) → back on the page, the balance up by 20,000 and Auto Recharge
   shown.
6. With the balance at zero (ask an ibl.ai operator to zero a test
   organization), send a chat message: the admin toast and Billing.
7. **Change Plan** → the picker marks Starter as the current plan.

Each sub-skill's own Verify covers its checkpoints in `e2e/journeys/`.

## Important Notes

- **The main organization is the platform's, never yours.** Free trials live
  on `main`, and only `main` lists and changes plans. Every
  `mainPlatformKey` is `useSubscriptionConfig().mainTenantKey`; putting
  `NEXT_PUBLIC_MAIN_TENANT_KEY` there breaks Change Plan and the trial rules.
- **A single-organization app has no free-trial users.** Its people are
  members of your organization, so they meet steps 6 to 8 only; steps 1 to 5
  matter for an app that signs up new organizations (multi-organization, the
  os.ibl.ai model).
- **Billing switch**: `NEXT_PUBLIC_STRIPE_ENABLED=false` hides the widget,
  the trial gate and the picker. A 402 still routes, because the ledger does
  not know the switch.
- **Operator flags**: the widget shows only on an organization with
  `show_paywall` (or on `main`). An ibl.ai operator sets it.
- **Brand guidelines**: [BRAND.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/BRAND.md)
