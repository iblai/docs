# How to add a ready-made system (a tile, its MCP tools, its logo and its page)

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/add-a-ready-made-system.md`](https://github.com/iblai/ontology/blob/main/docs/guides/add-a-ready-made-system.md). This page is generated — edit it in the repository, not here.

A ready-made system is a tile under **Systems → APIs**. Picking it fills the HTTP API form with the vendor's base URL, its sign-in and a chosen set of endpoints; saving it gives a server those endpoints as MCP tools. This page is the whole path for adding one to the library: the definition, the notes, the logo, the screenshot, the page, the sector seed and the checks.

Everything below is a build step for developers. The console fetches nothing at run time: the definition, the logo and the page are all committed files.

| Step           | You write                                                                | The repo builds                                  |
| -------------- | ------------------------------------------------------------------------ | ------------------------------------------------ |
| 1. Definition  | `scripts/library/<id>.json`                                              | `lib/library/<id>.json`, `lib/library/index.ts`  |
| 2. Notes       | `scripts/library/notes/<id>.md`                                          | —                                                |
| 3. Logo        | `public/logos/<id>.svg` or `<id>.png`, one line in `lib/view/catalog.ts` | —                                                |
| 4. Screenshot  | —                                                                        | `docs/systems/screenshots/<id>.png`              |
| 5. Page        | —                                                                        | `docs/systems/<id>.md`, `docs/systems/README.md` |
| 6. Sector seed | an entry in `seeds/<sector>.json`                                        | `docs/sectors/<sector>.md`                       |
| 7. Checks      | —                                                                        | tests, types, formatting                         |

![The catalog under Systems: each ready-made system is a tile with its vendor's logo](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/catalog-logos.png)

## 1. How do I write the definition?

Write a pick file, `scripts/library/<id>.json`. The `id` is lowercase with hyphens and names every other file. The header comment of `scripts/library.mjs` lists each field; the short version:

- **`name`, `abbr`, `color`**: the tile's label, and the letters and color of its badge when it has no logo.
- **`baseUrl`** when every customer shares one address, otherwise `""` and an **`example`** of the shape.
- **`hint`**: one sentence saying what the customer must have ready.
- **`auth`**: `{ "header": … }`, `{ "query": … }` or `{ "oauth": { "grant", "tokenUrl", "clientAuth", "scope" } }`. The grants the server can make are `client_credentials`, `refresh_token`, `api_key`, `password` and `oauth1`.
- **`sources`** and **`pick`**: the vendor's OpenAPI 3, Swagger 2 or Google Discovery documents, and the operations to cut from them. **`extra`** holds endpoints written by hand when the vendor publishes no document.
- **`headers`**: fixed headers with a plain value, on one endpoint or on all, such as `{ "Accept": "application/fhir+json" }`. Never a key.

Read operations first. A POST that only asks a question goes in `ask`. No secret may be a tool parameter.

```bash
node scripts/library.mjs <id> --list <word>   # the operations the vendor's documents hold
node scripts/library.mjs <id> --check         # build and check, write nothing
node scripts/library.mjs <id>                 # write lib/library/<id>.json and the index
```

If the vendor's sign-in is one the server cannot make (a signed token, a secret in the body, request signing), stop here and write the notes only. Notes with no definition are kept as research: the system gets no tile and no page until it is built.

## 2. What goes in the notes?

`scripts/library/notes/<id>.md` is the record of what is known and how. It opens with `# <Name>` and a `Verified:` line, then these sections:

- **`Verified:`** `sources` (built from vendor documents), `live-partly` (some tools answered from a live system) or `live-all` (every tool did). Say only what was run.
- **What the customer provides**, **How sign-in works**, **Quirks**.
- **Example call**: a tool name and an `Arguments:` line that is pure JSON in backticks.
- **What was verified and how**, **Not verified**, **Free test access**, **Host support needed**.

To prove tools against a live system, run the live test through the real gateway:

```bash
LIVE_SYSTEM=<id> LIVE_BASE_URL=<address> LIVE_ARGS='<json>' npx vitest run lib/library/live.e2e.test.ts
```

Keep credentials out of the repo and out of the command line history: load them from a private file with `set -a; . <file>; set +a`.

## 3. How do I add the logo?

A tile draws `public/logos/<id>.svg` or `public/logos/<id>.png`, at 30 px on the tile and 20 px in the setup steps. The same file appears at the top of the system's page and beside its name in the [systems index](/developer/guides/ontology-systems). There are three cases.

**A vector mark (preferred).** Save the vendor's own SVG as `public/logos/<id>.svg`. It must be plain: a `viewBox`, no `<script>`, `<image>` or `<foreignObject>`, and no link to anything outside the file. The test in `lib/library/library.test.ts` enforces this, because the file is served from the console's own origin.

**The vendor's site icon as a PNG.** When there is no clean vector, take the icon Google's favicon service holds for the vendor's domain:

```bash
curl -sL "https://www.google.com/s2/favicons?domain=<vendor's domain>&sz=128" -o public/logos/<id>.png
```

Then add the id to the `RASTER` set in `lib/view/catalog.ts`. Open the file before committing it: the service returns a generic globe, or an unrelated picture, for a domain it does not know. The PNG must be under 10 KB.

**No usable mark.** Add the id to the `BADGED` set in `lib/view/catalog.ts`. The tile then shows the pick file's `abbr` on its `color`, and the page shows no logo.

Two rules hold the folder together: every tile that is not badged has exactly one file, and every file belongs to a tile. A stray or missing file fails the test.

A logo is its vendor's trademark. It is shown only to name the system a tile connects to; do not redraw it, recolor it or use it anywhere else.

## 4. How do I take the screenshot?

The screenshots are the console itself in demo mode, with no sign-in and no real credentials:

```bash
NEXT_PUBLIC_DEMO=1 npx next dev -p 3210
node scripts/system-screenshots.mjs http://localhost:3210 <id>
```

This writes `docs/systems/screenshots/<id>.png`: the picked tile, logo included, beside the form it fills. Run it again whenever the tile, its logo or its sign-in fields change.

## 5. How do I build the page?

```bash
node scripts/system-docs.mjs
node scripts/assistant-docs.mjs
```

The first writes `docs/systems/<id>.md` ("How to connect <system> to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai") from the definition and the notes, with the logo, the screenshot, the tool list, and a section each for Claude, ChatGPT, Gemini, Copilot and Grok. It also rewrites the index. The second refreshes the five per-assistant guides. Never edit a built page: change the pick file, the notes or the script.

## 6. How do I make it part of a sector's server at install?

Add the system to `seeds/<sector>.json`. Each entry names the system and the environment variables that carry its address and credentials, such as `"key": "${EVERLAW_KEY}"`. The entry must match what the definition asks for; `lib/sectors/sectors.test.ts` compares the two. A new sector also needs an entry in `lib/sectors/index.ts`.

```bash
node scripts/seed.mjs --list                 # the sectors and their systems
node scripts/seed.mjs --sector <id> --dry    # what a seed would add, changing nothing
node scripts/sector-docs.mjs                 # rebuild docs/sectors
```

At install, `ONTOLOGY_SEED_SECTORS` names the sectors to seed, and each seeded system then shows under **Systems** beside the rest. A system whose variables are not set is skipped, not failed. More in [run locally and deploy](/developer/guides/ontology-run-locally-and-deploy).

## 7. Which checks must pass before a pull request?

```bash
node scripts/library.mjs <id> --check
node scripts/system-docs.mjs --check
node scripts/sector-docs.mjs --check
node scripts/assistant-docs.mjs --check
npx vitest run
npx tsc --noEmit
npx oxfmt --check .
```

The tests cover what is easy to get wrong: a secret as a tool parameter, a logo file with no tile, a page out of date with its definition, a seed entry that does not match the definition. They do not prove the vendor's API answers. Only a live run does, and the notes must say which one was done.
