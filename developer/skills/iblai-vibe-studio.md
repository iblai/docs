# /iblai-vibe-studio

> Mirrored from [`iblai/base`](https://github.com/iblai/base) · [`skills/content/iblai-vibe-studio/SKILL.md`](https://github.com/iblai/base/blob/main/skills/content/iblai-vibe-studio/SKILL.md). This page is generated — edit it in the repository, not here.

Give organization admins a course workspace in your app: a form that creates
an Open edX course, a settings page for its catalog details, and Studio's own
outline editor embedded beside them. This is how the ibl.ai LMS builds its
Studio pages (`/platform/<org>/studio`); everything goes through the Data
Manager's Studio proxy with the signed-in admin's session token.

![The LMS course workspace on Outline: Studio's course outline embedded beside the workspace navigation, with New Section, Reindex, and two sections expanded to their units](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-studio/iblai-vibe-studio-1-outline.png)

> **Common setup (brand, conventions, env files, verification):** see [docs/skill-setup.md](https://raw.githubusercontent.com/iblai/base/refs/heads/main/docs/skill-setup.md).

## What you get

- `lib/iblai/studio.ts` — create a course, list the organization's courses, read and save course settings, build the signed-in Studio URL
- `components/studio/studio-home.tsx` — the course list and a create form, at `/admin/studio`
- `components/studio/studio-workspace.tsx` — the course workspace, **Details** and **Outline**, at `/admin/studio/<course key>`
- `components/studio/course-settings-form.tsx`, `components/studio/studio-outline-frame.tsx`
- vibe-starter ships none of this; no SDK component covers it

## When to use / when not

| Use it for | Not for |
|---|---|
| Admins creating and editing courses without leaving your app | Generating a whole course with AI (`/iblai-vibe-course-create`) |
| A catalog-details form for a course | Building sections, units, problems, or grading from a script (`/iblai-api-studio`) |
| Studio's outline and unit editor inside your page | Enrollment and access (`/iblai-vibe-course-access`) |

## Prerequisites

- Auth in place (`/iblai-vibe-auth`, or vibe-starter). The pages sit under `/admin`, which the `(app)` layout shows only in Admin mode (`/iblai-vibe-admin`).
- The signed-in user is a platform or department admin of the organization, as in the LMS, where only they see Studio.
- For the embedded outline only: your app's origin on Studio's framing allowlist (see **Embedding Studio**). Ask the ibl.ai team; until then the Details half works and the Outline shows a browser error.

## How the calls are routed

| What | Call | Auth |
|---|---|---|
| Create a course | `POST {dm}/v1/studio/api/v1/ibl/course/create` `{ org, display_name, number, run }` → `{ course_parent_locator }` | `Authorization: Token <dm_token>`, no cookies |
| List courses | `GET {dm}/v1/studio/api/contentstore/v1/home/courses` → `{ courses, archived_courses }` | same |
| Read settings | `GET {dm}/v1/studio/api/ibl/v1/course_settings/?course_key=` → `{ formData, formChoices }` | same |
| Save settings | `POST {dm}/v1/studio/api/ibl/v1/course_settings/` (the whole `formData`) | same |
| Studio sign-in code | `GET {dm}/v1/lms/ibl/ai/sso/backend/edx/sso-auth-token/generate?username=&redirect_url=` → `{ sso_auth_token }` | same |

`{dm}` is `config.dmUrl()` (`https://api.iblai.app/dm` on hosted ibl.ai). The
gateway answers CORS for any origin, so these run straight from the browser.

The SDK has the create call as `useCreateStudioCourseMutation`
(`@iblai/iblai-js/data-layer`), but it reaches the proxy only when the data
layer starts with `initializeDataLayer(…, { edxProxy: true })`; otherwise it
calls the Studio host with a session cookie your app does not have.
vibe-starter does not turn `edxProxy` on, and switching it moves every
LMS call, so this skill calls the proxy itself.

## Step 1: Add the Studio client

Create `lib/iblai/studio.ts`:

```ts
import config from "@/lib/iblai/config";
import { sessionToken } from "@/lib/iblai/admin-client";
import { readTenants, resolveAppTenant } from "@/lib/iblai/tenant";

export type StudioCourse = { course_key: string; display_name: string; org: string; number: string; run: string };
export type CourseSettings = {
  formData: Record<string, unknown>;
  formChoices: Record<string, { value: string; label: string }[]>;
};

/** Studio's own host; the embedded outline is a page on it. */
export const studioUrl = () =>
  process.env.NEXT_PUBLIC_STUDIO_URL || `https://studio.learn.${config.platformBaseDomain()}`;

/** The organization's Open edX org: course keys read `course-v1:<org>+<number>+<run>`. */
export function edxOrg(): string {
  const key = resolveAppTenant();
  const org = readTenants().find((t) => t.key === key)?.org;
  return typeof org === "string" && org ? org : key;
}

const username = (): string => {
  try {
    return JSON.parse(localStorage.getItem("userData") ?? "{}").user_nicename ?? "";
  } catch {
    return "";
  }
};

async function dm<T>(path: string, init: { method?: string; json?: unknown } = {}): Promise<T> {
  const res = await fetch(`${config.dmUrl()}${path}`, {
    method: init.method ?? "GET",
    credentials: "omit",
    headers: {
      Authorization: `Token ${sessionToken()}`,
      ...(init.json !== undefined && { "Content-Type": "application/json" }),
    },
    ...(init.json !== undefined && { body: JSON.stringify(init.json) }),
  });
  const data = await res.json().catch(() => null);
  if (!res.ok) throw new Error(data?.detail ?? data?.error ?? data?.message ?? `Studio request failed (${res.status})`);
  return data as T;
}

const RUN_CHARS = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";

/** The name as a slug of at most 30 characters, as the LMS derives it. */
export const courseNumber = (name: string) =>
  name.trim().replace(/[^A-Za-z0-9]+/g, "-").replace(/^-+|-+$/g, "").slice(0, 30).replace(/-+$/, "") || "COURSE";

const courseRun = () =>
  `${new Date().getFullYear()}_${Array.from({ length: 3 }, () => RUN_CHARS[Math.floor(Math.random() * RUN_CHARS.length)]).join("")}`;

/** Creates the empty course and returns its key. */
export async function createCourse(name: string): Promise<string> {
  const { course_parent_locator } = await dm<{ course_parent_locator?: string }>("/v1/studio/api/v1/ibl/course/create", {
    method: "POST",
    json: { org: edxOrg(), display_name: name, number: courseNumber(name), run: courseRun() },
  });
  const match = /^block-v1:(.+)\+type@course\+block@course$/.exec(course_parent_locator ?? "");
  if (!match) throw new Error("Studio did not return the new course.");
  return `course-v1:${match[1]}`;
}

/** Studio lists a course the moment it exists; the catalog search only once it is indexed. */
export async function listCourses(): Promise<StudioCourse[]> {
  const data = await dm<{ courses?: StudioCourse[] }>("/v1/studio/api/contentstore/v1/home/courses");
  return (data.courses ?? []).filter((course) => course.org === edxOrg());
}

export const getCourseSettings = (courseKey: string) =>
  dm<CourseSettings>(`/v1/studio/api/ibl/v1/course_settings/?course_key=${encodeURIComponent(courseKey)}`);

/** Replaces every setting: send the whole `formData` back with your edits applied. */
export const saveCourseSettings = (courseKey: string, formData: Record<string, unknown>) =>
  dm<unknown>("/v1/studio/api/ibl/v1/course_settings/", { method: "POST", json: { ...formData, course_key: courseKey } });

/** The first save after creation, as the LMS sends it. */
export function initialCourseSettings(courseKey: string, name: string, description: string) {
  const [, number = "", run = ""] = courseKey.split("+");
  const now = new Date().toISOString();
  return {
    org: edxOrg(), course_id: number, run, course_key: courseKey, platform_key: resolveAppTenant(),
    display_name: name, title: name, description, duration: "", language: "en",
    start_date: now, enrollment_start: now, enrollment_end: null, end_date: null,
    tags: [], topics: [], learning_info: [], instructor_info: { instructors: [] },
    certificates_display_behavior: "end", certificate_available_date: null,
    entrance_exam_enabled: "", entrance_exam_id: "", entrance_exam_minimum_score_pct: "50",
    self_paced: true,
  };
}

export const studioCourseUrl = (courseKey: string) => `${studioUrl()}/course/${courseKey}`;

/** Signs the browser into Studio with a one-time code, then lands on `redirectUrl`. Mint one per frame load. */
export async function studioLoginUrl(redirectUrl: string): Promise<string> {
  const { sso_auth_token } = await dm<{ sso_auth_token?: string }>(
    `/v1/lms/ibl/ai/sso/backend/edx/sso-auth-token/generate?username=${encodeURIComponent(username())}&redirect_url=${encodeURIComponent(redirectUrl)}`,
  );
  if (!sso_auth_token) throw new Error("Studio did not issue a sign-in code.");
  return `${config.legacyLmsUrl()}/ibl/ai/sso/backend/edx/login?code=${encodeURIComponent(sso_auth_token)}&redirect_url=${encodeURIComponent(redirectUrl)}`;
}
```

## Step 2: Create a course

![The LMS Create Course dialog with Course name "Foundations of Generative AI", a description, and Cancel and Create Course buttons](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-studio/iblai-vibe-studio-2-create-course.png)

Create `components/studio/studio-home.tsx`:

```tsx
"use client";

import { useEffect, useState } from "react";
import Link from "next/link";
import { useRouter } from "next/navigation";
import { PageHeader } from "@/components/page-header";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { createCourse, initialCourseSettings, listCourses, saveCourseSettings } from "@/lib/iblai/studio";

export function StudioHome() {
  const router = useRouter();
  const [courses, setCourses] = useState<Awaited<ReturnType<typeof listCourses>>>([]);
  const [name, setName] = useState("");
  const [description, setDescription] = useState("");
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    listCourses().then(setCourses).catch((e: Error) => setError(e.message));
  }, []);

  async function create() {
    setBusy(true);
    setError(null);
    try {
      const courseKey = await createCourse(name.trim());
      await saveCourseSettings(courseKey, initialCourseSettings(courseKey, name.trim(), description.trim()));
      router.push(`/admin/studio/${encodeURIComponent(courseKey)}`);
    } catch (e) {
      setError(e instanceof Error ? e.message : "Course creation failed.");
    } finally {
      setBusy(false);
    }
  }

  return (
    <>
      <PageHeader title="Studio" count={courses.length} />
      <div className="grid gap-6 p-4 md:p-6">
        <form className="grid max-w-xl gap-3" onSubmit={(e) => { e.preventDefault(); void create(); }}>
          <Input placeholder="Course name" value={name} onChange={(e) => setName(e.target.value)} required />
          <textarea
            className="min-h-24 rounded-md border border-input bg-background px-3 py-2 text-sm"
            placeholder="What will users get out of this course?"
            value={description}
            onChange={(e) => setDescription(e.target.value)}
            required
          />
          {error && <p className="text-sm text-destructive">{error}</p>}
          <Button type="submit" disabled={busy || !name.trim() || !description.trim()}>
            {busy ? "Creating…" : "Create Course"}
          </Button>
        </form>
        <ul className="divide-y rounded-lg border">
          {courses.map((course) => (
            <li key={course.course_key} className="p-3">
              <Link href={`/admin/studio/${encodeURIComponent(course.course_key)}`} className="font-medium hover:underline">
                {course.display_name}
              </Link>
              <p className="text-xs text-muted-foreground">{course.course_key}</p>
            </li>
          ))}
        </ul>
      </div>
    </>
  );
}
```

Mount it at `app/(app)/admin/studio/page.tsx`:

```tsx
import { StudioHome } from "@/components/studio/studio-home";

export default function StudioPage() {
  return <StudioHome />;
}
```

The key comes back as `course-v1:<org>+<number>+<run>`, for example
`course-v1:acme+Foundations-of-Generative-AI+2026_efJ`, and never
changes. There is no proxied delete: if the settings save fails, the empty
course stays, so open it and save again.

## Step 3: Edit the course settings

![The LMS course Details page: Basic Information with the organization, course number and run, and a link to the course page, then Course Schedule with the start and end dates, beside the workspace navigation](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-studio/iblai-vibe-studio-3-details.png)

Create `components/studio/course-settings-form.tsx`:

```tsx
"use client";

import { useEffect, useState } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Switch } from "@/components/ui/switch";
import { getCourseSettings, saveCourseSettings } from "@/lib/iblai/studio";

/** An ISO time as the local `datetime-local` value the input shows. */
const toLocalInput = (iso: unknown) => {
  const date = new Date(String(iso));
  if (Number.isNaN(date.getTime())) return "";
  return new Date(date.getTime() - date.getTimezoneOffset() * 60_000).toISOString().slice(0, 16);
};

export function CourseSettingsForm({ courseKey }: { courseKey: string }) {
  const [formData, setFormData] = useState<Record<string, unknown> | null>(null);
  const [status, setStatus] = useState<string | null>(null);

  useEffect(() => {
    getCourseSettings(courseKey).then((s) => setFormData(s.formData)).catch((e: Error) => setStatus(e.message));
  }, [courseKey]);

  if (!formData) return <p className="p-6 text-sm text-muted-foreground">{status ?? "Loading…"}</p>;
  const set = (key: string, value: unknown) => setFormData({ ...formData, [key]: value });
  const started = new Date(String(formData.start_date)) <= new Date();

  async function save() {
    setStatus(null);
    try {
      await saveCourseSettings(courseKey, formData ?? {});
      setStatus("Saved.");
    } catch (e) {
      setStatus(e instanceof Error ? e.message : "Save failed.");
    }
  }

  return (
    <form className="grid max-w-2xl gap-4 p-4 md:p-6" onSubmit={(e) => { e.preventDefault(); void save(); }}>
      <Label htmlFor="title">Title</Label>
      <Input id="title" value={String(formData.title ?? "")} onChange={(e) => set("title", e.target.value)} />
      <Label htmlFor="short">Short description</Label>
      <Input id="short" value={String(formData.short_description ?? "")} onChange={(e) => set("short_description", e.target.value)} />
      <Label htmlFor="start">Course start</Label>
      <Input
        id="start"
        type="datetime-local"
        value={toLocalInput(formData.start_date)}
        onChange={(e) => {
          if (e.target.value) set("start_date", new Date(e.target.value).toISOString());
        }}
      />
      <div className="flex items-center gap-3">
        <Switch id="paced" checked={formData.self_paced === true} disabled={started} onCheckedChange={(v) => set("self_paced", v)} />
        <Label htmlFor="paced">Self-paced{started ? " (locked: the course has started)" : ""}</Label>
      </div>
      {status && <p className="text-sm text-muted-foreground">{status}</p>}
      <Button type="submit" className="justify-self-start">Save Changes</Button>
    </form>
  );
}
```

Other fields in `formData`: `description`, `overview` and `about_sidebar_html`
(HTML), `language`, `level` (choices in `formChoices.level`), `effort`,
`duration`, `enrollment_start`, `enrollment_end`, `end_date`, `tags`, `topics`,
`subject`, `learning_info` (outcomes), `instructor_info.instructors`,
`pre_requisite_courses`, `course_image_asset_path` and the agent fields
(`mentor_uuid`, `mentor_hidden`, `course_content_mode`). Keep every key you
did not edit: the save replaces them all.

## Step 4: Embed the outline

![A unit open in the embedded Studio: breadcrumb, unit title, a text component, and the Published and Live panel with Publish and Discard Changes](https://raw.githubusercontent.com/iblai/base/refs/heads/main/skills/content/iblai-vibe-studio/iblai-vibe-studio-4-unit.png)

Create `components/studio/studio-outline-frame.tsx`:

```tsx
"use client";

import { useEffect, useState } from "react";
import { studioCourseUrl, studioLoginUrl } from "@/lib/iblai/studio";

export function StudioOutlineFrame({ courseKey }: { courseKey: string }) {
  const [src, setSrc] = useState<string | null>(null);
  const [failed, setFailed] = useState(false);

  useEffect(() => {
    let cancelled = false;
    setSrc(null);
    setFailed(false);
    studioLoginUrl(studioCourseUrl(courseKey))
      .then((url) => { if (!cancelled) setSrc(url); })
      .catch(() => { if (!cancelled) setFailed(true); });
    return () => { cancelled = true; };
  }, [courseKey]);

  if (failed) return <p className="p-8 text-center text-sm text-muted-foreground">We couldn&apos;t sign you into Studio here. Reload the page to try again.</p>;
  if (!src) return <p className="p-8 text-center text-sm text-muted-foreground">Opening Studio…</p>;
  return <iframe src={src} title="Course outline in Studio" className="h-[calc(100vh-8rem)] w-full border-0" allow="clipboard-read; clipboard-write; fullscreen" />;
}
```

Then the workspace, `components/studio/studio-workspace.tsx`:

```tsx
"use client";

import { useState } from "react";
import { PageHeader } from "@/components/page-header";
import { Button } from "@/components/ui/button";
import { CourseSettingsForm } from "@/components/studio/course-settings-form";
import { StudioOutlineFrame } from "@/components/studio/studio-outline-frame";

export function StudioWorkspace({ courseKey }: { courseKey: string }) {
  const [section, setSection] = useState<"details" | "outline">("details");

  return (
    <>
      <PageHeader
        title={courseKey}
        toolbar={
          <div className="flex gap-2 px-4 pb-2 md:px-6">
            <Button variant={section === "details" ? "default" : "outline"} size="sm" onClick={() => setSection("details")}>Details</Button>
            <Button variant={section === "outline" ? "default" : "outline"} size="sm" onClick={() => setSection("outline")}>Outline</Button>
          </div>
        }
      />
      {section === "details" ? <CourseSettingsForm courseKey={courseKey} /> : <StudioOutlineFrame courseKey={courseKey} />}
    </>
  );
}
```

Mount it at `app/(app)/admin/studio/[courseKey]/page.tsx`:

```tsx
"use client";

import { useParams } from "next/navigation";
import { StudioWorkspace } from "@/components/studio/studio-workspace";

export default function StudioCoursePage() {
  const { courseKey } = useParams<{ courseKey: string }>();
  return <StudioWorkspace courseKey={decodeURIComponent(courseKey)} />;
}
```

## Embedding Studio

- **Studio decides who may frame it.** Signed-in Studio pages answer `Content-Security-Policy: frame-ancestors 'self' https://lms.ibl.ai` on hosted ibl.ai. Any other origin gets a blank frame ("refused to connect") until the ibl.ai team adds it, so ask for your production origin (and `http://localhost:3000` for development) before you build on it.
- **Always enter through the sign-in URL.** Without a session Studio redirects to its login page, and that answer allows only `frame-ancestors 'self'`, so a frame pointed straight at Studio is blocked rather than asking for a password. Mint a fresh code on every mount (the code is single-use); never cache the URL.
- **Your app's CSP already allows it** on hosted ibl.ai: the SDK's `applyCsp` puts `https://*.iblai.app` in `frame-src`. On another domain, add your `learn.` and `studio.learn.` hosts through `frameSrc` in `middleware.ts`.
- **The Studio session is a cookie set inside the frame.** When your app and edX sit on different sites it is a third-party cookie, so a browser that blocks those loses the session and the frame ends on a refused page. Test in Safari before you ship.
- **Uploads stay in Studio.** Course images post to the Studio host with its session cookie, so upload them in the frame (Studio's Files & Uploads) and save their paths in `course_image_asset_path`.

## Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Course created instructor-paced although you sent `self_paced: true` | The first save starts the course now, and Studio does not change the pacing of a course that has started (no error) | Save a future `start_date`, then save `self_paced`, then the start you want |
| 403 "Organization not on this platform: …" on save | Each instructor's `organization` must be an organization key on the platform; an empty one is refused too | Use the key, e.g. `acme`, or drop the instructor |
| Settings vanish after a save | A partial body replaced them | Send the whole `formData` back |
| New course missing from Discover or pickers | Catalog search indexes it later | List with `listCourses()` (Studio's own list) |
| `title` and the Studio name differ | `title` is the catalog name; the edX `display_name` is set at creation | Edit `title` |

## Verify

1. `pnpm build` and `pnpm test` pass.
2. Touch test as `/iblai-vibe-ops-test` says, signed in as an organization admin in Admin mode: `/admin/studio` lists the organization's courses; **Create Course** with a name and description lands on the new course's **Details** with the title filled in; editing **Title** and **Save Changes** shows "Saved." and survives a reload; **Outline** shows Studio's outline (or, before your origin is allowlisted, a refused frame, which confirms the sign-in call worked); console clean; no sideways scroll at phone width outside the frame.

## Related skills

- `/iblai-api-studio` — the Studio REST family: sections, units, problems, grading, publishing from scripts
- `/iblai-vibe-course-create` — AI-generated courses (outline and unit content) through the Course Creation API
- `/iblai-vibe-certificate` — certificates for the courses you create, and their shareable pages
- `/iblai-vibe-course-access` — enrollment and access for users
