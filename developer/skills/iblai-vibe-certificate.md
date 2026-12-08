# /iblai-vibe-certificate

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/content/iblai-vibe-certificate/SKILL.md`](https://github.com/iblai/base/blob/main/skills/content/iblai-vibe-certificate/SKILL.md). This page is generated — edit it in the repository, not here.

Every certificate a user receives is an *assertion* with its own id, and the
platform serves a public copy of it that needs no token. The SDK renders that
copy as a page: the certificate itself, who earned it and for what, who issued
it, share buttons, **Copy Link** and **Print**. This skill puts the page on a
public route and an in-app route, links the profile to it, and lets an admin
issue or revoke a copy. It is how the ibl.ai LMS does it
(`/certificates/<id>`).

![The public certificate page for a signed-out visitor: the certificate with the organization logo, date, recipient, course, title and seal; Share on LinkedIn, Facebook and X, Copy Link and Print; and a panel with Completed by, Verified certificate, Issued by, the course and the certificate ID](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-certificate/iblai-vibe-certificate-1-public.png)

> **Common setup (brand, conventions, env files, verification):** see [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## What you get

- `components/certificates/certificate-view.tsx` — the SDK's `PublicCertificate` on your routes
- `app/certificates/[id]/page.tsx` — the public page and its link preview
- `app/(app)/credentials/[id]/page.tsx` — the same certificate inside the app
- Profile and profile menu: `certificateUrl`, so **Education → Credentials** opens the page
- `lib/iblai/certificates.ts` — issue, list and revoke copies as the signed-in admin
- vibe-starter ships none of this

## When to use / when not

| Use it for | Not for |
|---|---|
| Showing, sharing and verifying issued certificates | Creating certificate definitions, assignments, imports or analytics from scripts (`/iblai-api-credential`) |
| Issuing or revoking a copy from an admin screen | API keys and integration secrets (`/iblai-vibe-credential`) |
| Certificates for courses built in your app (`/iblai-vibe-studio`) | Course enrollment (`/iblai-vibe-course-access`) |

## Prerequisites

- Auth in place (`/iblai-vibe-auth`, or vibe-starter).
- An `@iblai/iblai-js` newer than the one vibe-starter pins: `PublicCertificate`, `useTenantLogo` and the profile's `certificateUrl` arrived after it. Check:
  ```bash
  grep -rl "PublicCertificate" node_modules/@iblai/iblai-js/dist/web-containers | head -1
  ```
  Nothing printed → upgrade (`/iblai-vibe-ops-upgrade`).
- A certificate attached to a course and issued at least once, so there is a page to open. The LMS's **Certificates** page creates and issues them; so does `/iblai-api-credential`.

## Two kinds of id

| Id | What it names | Used by |
|---|---|---|
| Certificate (credential) `entityId` | The definition, e.g. "Certificate of Completion", attached to courses or programs | Admin calls: issue, list, edit, delete |
| Issued certificate (assertion) `entityId` | One person's copy | The page URL, the public lookup, revoke |

Both are opaque strings. The page always takes the assertion id.

## Step 1: Wrap the SDK page

Create `components/certificates/certificate-view.tsx`:

```tsx
"use client";

import { useCallback } from "react";
import { useRouter } from "next/navigation";
import { PublicCertificate } from "@iblai/iblai-js/web-containers";
import config from "@/lib/iblai/config";

/** Standalone for visitors; someone signed in here is moved to `/credentials/<id>`, where it renders `inApp`. */
export function CertificateView({ entityId, logo, inApp = false }: { entityId: string; logo?: string | null; inApp?: boolean }) {
  const router = useRouter();
  const inAppHref = useCallback(() => `/credentials/${encodeURIComponent(entityId)}`, [entityId]);
  const onNavigate = useCallback((href: string) => router.replace(href), [router]);

  return (
    <PublicCertificate
      entityId={entityId}
      apiBaseUrl={config.dmUrl()}
      logo={logo}
      inApp={inApp}
      inAppHref={inAppHref}
      onNavigate={onNavigate}
    />
  );
}
```

| Prop | Type | Description |
|---|---|---|
| `entityId` | `string` | **Required.** The issued certificate's (assertion) id |
| `apiBaseUrl` | `string` | **Required.** The DM base (`config.dmUrl()`); the lookup sends no token |
| `url` | `string?` | The address printed on the certificate and shared; this origin + `/certificates/<id>` by default |
| `logo` | `string \| null` | Logo printed top left when the platform does not name the issuer's own |
| `platformName` | `string \| null` | Issuer name when the platform does not name one; the signed-in user's organization name by default |
| `lmsUrl` | `string?` | Your LMS base: links the course (`<lmsUrl>/courses/<id>`) or program; `""` when this app is the LMS; omitted, they are plain text |
| `inApp` | `boolean?` | Inside your app's frame: fits the scroll area and adds **Add to LinkedIn Profile** |
| `inAppHref` | `(tenant: string) => string` | Standalone only: where a signed-in visitor sees it instead, given their organization key |
| `onNavigate` | `(href) => void` | How to go there; `window.location.replace` by default |
| `readTenant` | `() => string \| null` | The signed-in visitor's organization; localStorage `tenant` by default |

## Step 2: The public page

Create `app/certificates/[id]/page.tsx` (outside `(app)`, so it has no app
frame):

```tsx
import type { Metadata } from "next";
import config from "@/lib/iblai/config";
import { CertificateView } from "@/components/certificates/certificate-view";

type Props = { params: Promise<{ id: string }> };
type PublicAssertion = { recipient?: { name?: string }; course?: { name?: string } | null; program?: { name?: string } | null };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const id = decodeURIComponent((await params).id);
  const res = await fetch(`${config.dmUrl()}/api/credentials/public/assertions/${encodeURIComponent(id)}/`, { next: { revalidate: 300 } });
  if (!res.ok) return { title: "Certificate not found" };
  const certificate = (await res.json()) as PublicAssertion;
  const title = `${certificate.recipient?.name ?? "A certificate"} earned a certificate for ${certificate.course?.name ?? certificate.program?.name ?? "a course"}`;
  return { title, openGraph: { title } };
}

export default async function CertificatePage({ params }: Props) {
  const id = decodeURIComponent((await params).id);
  const logo = `${config.dmUrl()}/api/core/orgs/${encodeURIComponent(config.mainTenantKey())}/logo/`;
  return <CertificateView entityId={id} logo={logo} />;
}
```

The public lookup answers `{ entityId, issuedOn, recipient: { name }, course:
{ name, course_id } | null, program, credentialDetails: { name_override,
signatories, issuerDetails } }`. The org logo URL is an image anyone can load.

Then let signed-out visitors in. In `providers/iblai-providers.tsx`, add the
route to `PUBLIC_ROUTES`, which keeps `AuthProvider` from sending visitors to
sign in, and skip both providers on it so neither checks membership, as the
LMS does:

```diff
 const PUBLIC_ROUTES = new Map<RegExp, () => Promise<boolean>>([
   [new RegExp("^/sso-login"), async () => false],
+  [new RegExp("^/certificates/[^/]+/?$"), async () => false],
 ]);
@@
   const isSsoRoute = pathname?.startsWith("/sso-login") ?? false;
+  const isPublicCertificate = /^\/certificates\/[^/]+\/?$/.test(pathname ?? "");
@@
       <AuthProvider
-        skip={isSsoRoute}
+        skip={isSsoRoute || isPublicCertificate}
@@
         <TenantProvider
-          skip={isSsoRoute}
+          skip={isSsoRoute || isPublicCertificate}
```

## Step 3: The in-app page

![The same certificate for a signed-in user, inside the app frame, titled "Certificate of Achievement, Issued to … on Dec 7, 2026", with Add to LinkedIn Profile in the panel](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-certificate/iblai-vibe-certificate-2-in-app.png)

Create `app/(app)/credentials/[id]/page.tsx`:

```tsx
"use client";

import { useParams } from "next/navigation";
import { useTenantLogo } from "@iblai/iblai-js/web-containers";
import { CertificateView } from "@/components/certificates/certificate-view";
import config from "@/lib/iblai/config";
import { resolveAppTenant } from "@/lib/iblai/tenant";

export default function IssuedCertificatePage() {
  const { id } = useParams<{ id: string }>();
  const logo = useTenantLogo(resolveAppTenant(), config.dmUrl());
  return <CertificateView entityId={decodeURIComponent(id)} logo={logo} inApp />;
}
```

A signed-in visitor who opens `/certificates/<id>` lands here. Keep this
route private: `/credentials/<id>` must not match `PUBLIC_ROUTES`.

## Step 4: Link the profile

![The profile dialog on Education with the Credentials sub-tab: a card with a preview of the certificate, its name, the course, the issue date and a share button](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-certificate/iblai-vibe-certificate-3-profile.png)

Pass `certificateUrl` wherever the profile renders. Each card in **Education →
Credentials** then opens the page in a new tab, and its share menu posts or
copies that link. In `app/(app)/profile/page.tsx` and
`components/navbar/user-profile-button.tsx`:

```diff
         <Profile
           tenant={tenantKey}
+          certificateUrl={(id) => `${window.location.origin}/certificates/${encodeURIComponent(id)}`}
```

```diff
     <UserProfileDropdown
       email={email}
+      certificateUrl={(id) => `${window.location.origin}/certificates/${encodeURIComponent(id)}`}
```

The SDK also exports a `publicCertificateUrl(apiBaseUrl, entityId)`: it
builds the **API** lookup URL, not the page. Never pass it as `certificateUrl`.

## Step 5: Issue and revoke as the admin

![The LMS's Issue "Certificate of Completion" dialog: Earned for a course, a picked user, a user search, and Issue Certificate](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-certificate/iblai-vibe-certificate-4-issue.png)

These calls run in the browser with the signed-in admin's session token, as
the LMS does; the platform checks the caller's rights (a platform admin, or a
department admin for their own members). Create `lib/iblai/certificates.ts`:

```ts
import config from "@/lib/iblai/config";
import { sessionToken } from "@/lib/iblai/admin-client";
import { resolveAppTenant } from "@/lib/iblai/tenant";

export type IssuedCertificate = {
  entityId: string;
  issuedOn?: string;
  revoked?: boolean;
  recipient?: { identity?: string; name?: string };
};

const me = (): string => {
  try {
    return JSON.parse(localStorage.getItem("userData") ?? "{}").user_nicename ?? "";
  } catch {
    return "";
  }
};

/** The `users/<username>` segment filters rows; the token decides what the caller may do. */
const base = (username = me()) =>
  `${config.dmUrl()}/api/credentials/orgs/${encodeURIComponent(resolveAppTenant())}/users/${encodeURIComponent(username)}`;

async function call<T>(url: string, method = "GET", json?: unknown): Promise<T> {
  const res = await fetch(url, {
    method,
    credentials: "omit",
    headers: {
      Authorization: `Token ${sessionToken()}`,
      ...(json !== undefined && { "Content-Type": "application/json" }),
    },
    ...(json !== undefined && { body: JSON.stringify(json) }),
  });
  const data = await res.json().catch(() => null);
  if (!res.ok) throw new Error(data?.status?.description ?? data?.detail ?? data?.error ?? `Request failed (${res.status})`);
  return data as T;
}

/** Issues `credentialId` to one user, by username, for a course the certificate is attached to. */
export const issueCertificate = (credentialId: string, username: string, courseId: string) =>
  call<IssuedCertificate>(`${base()}/${encodeURIComponent(credentialId)}/assertions/`, "POST", {
    recipient: { identity: username },
    course: courseId,
  });

/** Everyone who holds `credentialId`, revoked copies included. The page comes back wrapped in a one-item list. */
export async function listIssued(credentialId: string, page = 1): Promise<IssuedCertificate[]> {
  const data = await call<unknown>(`${base()}/${encodeURIComponent(credentialId)}/assertions/?page=${page}&page_size=10`);
  const first = (Array.isArray(data) ? data[0] : data) as { data?: IssuedCertificate[]; results?: IssuedCertificate[] } | undefined;
  return first?.data ?? first?.results ?? [];
}

/** Withdraws one copy now; its page answers "Certificate not found" from then on. A department admin passes the holder's username. */
export const revokeCertificate = (assertionId: string, reason: string, holder?: string) =>
  call<unknown>(`${base(holder)}/assertions/${encodeURIComponent(assertionId)}`, "PUT", {
    revoked: true,
    revocationReason: reason,
  });
```

Issuing and revoking are outward-facing: confirm with the admin before each
call. To issue to many users at once, POST `{ users: [...], course }` to
`…/<credential>/assertions/bulk/`, which answers `{ issued, skipped }`; the
rest of the contract (creating certificates, programs, assignments, imports)
is in [iblai-api-credential](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-api-credential/SKILL.md).

## What the page does

- **Signed out:** the certificate, the details panel (completed by, verified, issued by, the course, the certificate ID), **Share** on LinkedIn, Facebook and X, **Copy Link**, and **Print**, which prints the certificate alone on a landscape letter page or saves it as a PDF.
- **Signed in here:** moves to `inAppHref` and shows the same certificate in your frame, titled "Issued to {name} on {date}", with **Add to LinkedIn Profile** (LinkedIn's Licenses & certifications form, filled in).
- **Revoked or unknown id:** "Certificate not found. This certificate does not exist or has been revoked by its issuer." The lookup 404s alike for both.

![The not-found state: "Certificate not found. This certificate does not exist or has been revoked by its issuer."](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-certificate/iblai-vibe-certificate-5-not-found.png)

## Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Issue answers 400 "already been issued" | One active copy per user per course | Revoke the old copy first, or use bulk, which lists it in `skipped` |
| Issue refuses an email address | `recipient.identity` must be a username | Find it with `GET {dm}/api/core/platform/users/?platform_key=<org>&query=<text>` (`results[].username`) |
| Deleting a certificate answers 409 | Users still hold active copies | Revoke them; revoked copies don't block it |
| The page reads "Certificate of Achievement" but the profile card shows the certificate's name | The page prints the display title (`name_override`), which the documented create and update bodies don't set | Expected today; name the certificate so either reads well |
| Signed-out visitors bounce to sign-in | The route is missing from `PUBLIC_ROUTES`, or a provider still runs on it | Apply both edits in Step 2 |
| A user's own `…/assertions/` list misses copies issued to others | That list is always the caller's own certificates, even for admins | Use `listIssued(credentialId)` |

## Verify

1. `pnpm build` and `pnpm test` pass.
2. Touch test as `/iblai-vibe-ops-test` says. In a private window (signed out), `/certificates/<assertion id>` shows the certificate with your logo; **Copy Link** copies `/certificates/<id>`; **Print** opens a one-page landscape preview; a made-up id shows "Certificate not found". Signed in, the same URL moves to `/credentials/<id>` inside the app frame with **Add to LinkedIn Profile**. **Profile → Education → Credentials** opens the page in a new tab. Revoking a test copy makes its page answer "Certificate not found". Console clean; no sideways scroll at phone width.

## Related skills

- `/iblai-api-credential` — the credentials REST contract: definitions, issuers, assignments, imports, analytics
- `/iblai-vibe-profile` — the profile and profile menu that link here
- `/iblai-vibe-studio` — create the courses certificates are attached to
- `/iblai-vibe-admin` — the Admin mode an issuing screen sits behind
