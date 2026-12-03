# apps.nan.do Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move the Cleanmarks product page and the apps listing from the `nandorocker/apps` repo into an `apps/` Astro project inside the `nan.do` repo, served at `apps.nan.do` by a second Vercel project, then retire the old repo.

**Architecture:** `apps/` is a self-contained Astro 5.16.1 static project (own `package.json`, bun) with one layout, one stylesheet per concern, and a typed data file. It deploys as a separate Vercel project (root directory `apps`). The portfolio at the repo root is not modified except to exclude `apps/` from its type check.

**Tech Stack:** Astro 5.16.1, TypeScript, bun (runtime and `bun test`), plain CSS, Node ESM for the dist check script, Vercel, Cloudflare DNS.

**Spec:** `docs/superpowers/specs/2026-11-04-apps-hosting-design.md`

**Source to port:** `~/code/apps` (read-only reference): `templates/shell.mjs`, `templates/cleanmarks.mjs`, `assets/shell.css`, `cleanmarks/cleanmarks.css`, `cleanmarks/demo.js`, `cleanmarks/assets/*`, `assets/nando-avatar.png`, `site.config.json`, `scripts/check.mjs`.

## Global Constraints

- Work on a new branch `apps-section` in `~/code/nan.do`. Never touch `~/code/apps` until Task 6.
- Astro `5.16.1` exactly, same as the root project. Use `bun` for installs and scripts.
- `astro.config.mjs` in `apps/`: `site: "https://apps.nan.do"`, `trailingSlash: "never"`. `apps/vercel.json`: `{"trailingSlash": false}`.
- Canonical URLs: `https://apps.nan.do/` and `https://apps.nan.do/cleanmarks` (no trailing slash).
- All local links and asset URLs are root-absolute (`/cleanmarks/assets/icon128.png`, `/assets/nando-avatar.png`, `/cleanmarks#download`). No `./` or `../` paths.
- Page copy, CSS, and demo behaviour are carried over unchanged from `~/code/apps`. Do not restyle or reword.
- No Tailwind, no `BaseLayout`, no consent banner, no analytics, in `apps/`.
- Pages must work with JavaScript disabled; the only script is the demo, and its button is `hidden` in the HTML until the script reveals it.
- Store links: each browser (`firefox`, `chrome`, `safari`) is `null` or an `https://` URL without credentials. `null` renders a native `<button type="button" disabled aria-label="Download for {Name}, not available yet">`; a URL renders `<a class="browser-button" href="…">`. Initial config: all three `null`.
- Fonts stay on Google Fonts: `https://fonts.googleapis.com/css2?family=Nunito+Sans:wght@400;500;600;700;750;800;850;900&family=Work+Sans:wght@800&display=swap`.
- Commit messages: conventional style (`feat:`, `chore:`), ending with the Co-Authored-By line from the session's attribution instructions.
- Do not delete, archive, or change DNS for anything without Nando's explicit confirmation at that moment (Tasks 5 and 6).

## Review Focus

- Old URL `/cleanmarks/` (trailing slash) and a mistyped path: the first must redirect to `/cleanmarks`, the second must show a real 404 page (Task 2 builds `404.html`; Task 5 verifies both live).
- JavaScript disabled: all copy and the three download buttons render, and the demo button is `hidden` (Task 3 check).
- A store URL containing `&` (e.g. `?a=1&b=2`) must render as a working link with `&amp;` in HTML, and invalid URLs (`http://`, `javascript:`, empty, credentials) must be rejected at build time (Task 1 tests).
- Reduced-motion CSS must survive Astro's CSS minification (Task 3 check reads the built CSS).
- The portfolio must build and type-check exactly as before, with `apps/` excluded (Task 4).

---

### Task 1: Scaffold `apps/` and the download model

**Files:**
- Create: `apps/package.json`, `apps/astro.config.mjs`, `apps/tsconfig.json`, `apps/vercel.json`, `apps/.gitignore` (ignore `node_modules/`, `dist/`, `.astro/`)
- Create: `apps/src/lib/downloads.ts`, `apps/src/data/apps.ts`
- Test: `apps/tests/downloads.test.ts`

**Interfaces:**
- Produces (`apps/src/lib/downloads.ts`):
  - `type BrowserKey = "firefox" | "chrome" | "safari"`
  - `type StoreLinks = Record<BrowserKey, string | null>`
  - `validateStoreLinks(links: StoreLinks): void` throws `Error` (message names the browser) for any value that is not `null` or an `https:` URL without username/password
  - `browserButtons(links: StoreLinks): { key: BrowserKey; name: string; url: string | null }[]` always returns firefox, chrome, safari in that order, `name` is `Firefox`, `Chrome`, `Safari`
- Produces (`apps/src/data/apps.ts`): `export const cleanmarksLinks: StoreLinks` (all `null`, validated on import) and `export const apps: { slug: string; name: string; tagline: string; href: string; icon: string }[]` with one entry: slug `cleanmarks`, name `Cleanmarks`, tagline `A fresh start for your browser’s bookmarks.`, href `/cleanmarks`, icon `/cleanmarks/assets/icon128.png`

- [ ] **Step 1: Create the branch and scaffold.** In `~/code/nan.do`: `git switch -c apps-section`. Create `apps/package.json` (private, `type: module`, deps `astro` `5.16.1`, scripts `dev`, `build` = `astro build`, `check` = `bun test && astro build && node scripts/check-dist.mjs`, devDeps `@types/bun`), config files per Global Constraints, `tsconfig.json` extending `astro/tsconfigs/strict`. Run `cd apps && bun install`.
- [ ] **Step 2: Write the failing tests** in `apps/tests/downloads.test.ts` (`bun:test`):
  - `validateStoreLinks` accepts all-null and `{firefox:"https://addons.mozilla.org/x?a=1&b=2",chrome:null,safari:null}`
  - `validateStoreLinks` throws for each of `"http://example.com"`, `"javascript:alert(1)"`, `""`, `"https://user:pass@example.com"` placed on `chrome`, and the error message contains `chrome`
  - `browserButtons` returns three entries in order firefox, chrome, safari with names `Firefox`, `Chrome`, `Safari`, and `url` equal to the input (`null` stays `null`)
- [ ] **Step 3: Run** `cd apps && bun test` → Expected: FAIL (module not found).
- [ ] **Step 4: Implement `validateStoreLinks` and `browserButtons`** in `apps/src/lib/downloads.ts` (use `new URL`, check `protocol === "https:"`, empty username/password), and `apps/src/data/apps.ts` per Interfaces (call `validateStoreLinks(cleanmarksLinks)` at module load).
- [ ] **Step 5: Run** `cd apps && bun test` → Expected: PASS, 3+ tests.
- [ ] **Step 6: Commit** `feat: scaffold apps project and store-link model` (add `apps/` files and `bun.lock` for `apps/`).

---

### Task 2: Layout, shell CSS, listing page, 404, and the dist check

**Files:**
- Create: `apps/src/layouts/AppsLayout.astro`, `apps/src/styles/shell.css`, `apps/src/pages/index.astro`, `apps/src/pages/404.astro`
- Create: `apps/public/assets/nando-avatar.png`, `apps/public/cleanmarks/assets/` (copy all six files from `~/code/apps/cleanmarks/assets/`)
- Create: `apps/scripts/check-dist.mjs`

**Interfaces:**
- Consumes: `apps` from `apps/src/data/apps.ts` (Task 1)
- Produces: `AppsLayout.astro` props `{ title: string; description: string; path: string; product?: boolean }` with a default `<slot />` for `<main>`; it renders `<html lang="en">`, viewport meta, author meta, `theme-color #fdfdfb`, canonical `https://apps.nan.do{path}` (path `/` gives `https://apps.nan.do/`), Open Graph/Twitter tags as in `~/code/apps/templates/shell.mjs` (image `https://apps.nan.do/cleanmarks/assets/icon128.png`), favicon `/cleanmarks/assets/icon128.png`, the fonts link, `shell.css`, a skip link `<a class="skip-link" href="#main">`, the nav and footer markup from `shell.mjs` with all hrefs made root-absolute (`product` selects the Cleanmarks nav variant; brand link goes to `/cleanmarks` in that variant and `/` otherwise; footer "All apps" → `/`, Cleanmarks → `/cleanmarks`, Download → `/cleanmarks#download`). Pages pass `<main id="main" tabindex="-1" class="…">` themselves.
- Produces: `scripts/check-dist.mjs` exports nothing; it is run as `node scripts/check-dist.mjs` after `astro build`, reads `apps/dist`, exits non-zero on failure.

- [ ] **Step 1: Write `scripts/check-dist.mjs` first**, adapted from `~/code/apps/scripts/check.mjs`, covering for each of `index.html`, `cleanmarks/index.html` (the latter is added in Task 3; list pages in a `const pages` array so Task 3 only appends), plus `404.html`:
  - `<html lang="en">`, viewport meta, skip link, exactly one `<h1`, unique ids
  - every `href`/`src` that is not `https://` or `#` or `mailto:` starts with `/`, resolves to a file in `dist` (`/x` → `dist/x`, `/x` → `dist/x/index.html`, or `dist/x.html`), and any `#fragment` exists as an `id` in the target page; no `href="#"`
  - canonical equals `https://apps.nan.do/` for index and `https://apps.nan.do/cleanmarks` for the product page (skip the canonical assertion for 404)
  - print `Checks passed: …` on success
- [ ] **Step 2: Run** `cd apps && bun run build` → Expected: FAIL (no pages yet / `astro build` errors with no pages). Then `node scripts/check-dist.mjs` → FAIL (`dist/index.html` missing).
- [ ] **Step 3: Port `shell.css`** from `~/code/apps/assets/shell.css` unchanged into `apps/src/styles/shell.css`; write `AppsLayout.astro` per Interfaces (import the CSS in frontmatter).
- [ ] **Step 4: Write `pages/index.astro`**: `<main id="main" tabindex="-1" class="apps-main">` with the `<h1>Little apps.<br>A little less friction.</h1>`, intro paragraph, and one `<a class="app-listing">` card per entry of `apps`, with the exact markup/classes from `build.mjs` in the old repo (icon 88×88, `h2` name, tagline `<p>`, `↗` span). Title `Apps by Nando Rossi`; description from old `build.mjs`. `pages/404.astro`: layout with a short "That page isn’t here." `h1`, a link back to `/`.
- [ ] **Step 5: Run** `cd apps && bun run build && node scripts/check-dist.mjs` → Expected: `Checks passed`. Also run `bun run dev` and visually compare `/` at 320px and 1280px against the live old site (`https://apps.nan.do/`); layout must match.
- [ ] **Step 6: Commit** `feat: add apps layout, listing page and 404`.

---

### Task 3: Port the Cleanmarks page

**Files:**
- Create: `apps/src/pages/cleanmarks.astro`, `apps/src/components/BrowserButtons.astro`, `apps/src/styles/cleanmarks.css`, `apps/src/scripts/cleanmarks-demo.js`
- Modify: `apps/scripts/check-dist.mjs` (append `cleanmarks/index.html` to `pages`, add product assertions)
- Test: `apps/tests/demo.test.ts`

**Interfaces:**
- Consumes: `AppsLayout` (`product` set), `cleanmarksLinks` and `browserButtons` (Task 1)
- Produces: `BrowserButtons.astro` props `{ links: StoreLinks }`, renders the markup shown in the old `downloads()` with icons at `/cleanmarks/assets/{key}.svg`

- [ ] **Step 1: Write the failing demo test** `apps/tests/demo.test.ts`: read `src/scripts/cleanmarks-demo.js` as text and run it with `node:vm` `runInNewContext` against fake `document`/elements, exactly as in `~/code/apps/scripts/check.mjs` (the block from `const savedCount` to the end of the replay loop): button becomes un-hidden; two replay cycles give `962`/`0`, status matches `/286 example dead ends moved to Deleted Bookmarks/` and button HTML matches `/Replay the demo/`, then back to `1,248`/`286`, `/Keep the other 962/`, `/Tidy 286 dead ends/`. Add: file text does not match `/fetch\(|XMLHttpRequest|setInterval/`.
- [ ] **Step 2: Run** `cd apps && bun test` → Expected: FAIL (file not found).
- [ ] **Step 3: Copy `demo.js` unchanged** to `src/scripts/cleanmarks-demo.js` and `cleanmarks.css` unchanged to `src/styles/cleanmarks.css`. Run `bun test` → Expected: PASS.
- [ ] **Step 4: Extend `check-dist.mjs`** with product assertions, ported from the old `check.mjs`: all required phrases (`A fresh start for your bookmarks.`, `Actual Cleanmarks interface with example bookmarks.`, `Likely dead`, `Needs review`, `Redirected`, `Deleted Bookmarks`, `Permanent deletion`, `contact the bookmarked sites directly`, `illustrative demo, not your bookmarks`, `aria-live="polite"`); disabled-button count equals `3 − (number of non-null links)` (import `cleanmarksLinks` via the compiled data is not possible, so read the count from the built HTML and assert it equals 3 for the current all-null config); 24 `class="pile-link`; two `class="error-tag">404`; `<button … id="tidy-button" hidden`; the built CSS file(s) in `dist/_astro/` together match `/prefers-reduced-motion:\s*reduce/`.
- [ ] **Step 5: Run** `bun run build && node scripts/check-dist.mjs` → Expected: FAIL (page missing).
- [ ] **Step 6: Write `cleanmarks.astro`** by porting `templates/cleanmarks.mjs` verbatim into Astro markup: loop the 24 pile links with `Array.from` in frontmatter, replace `${downloads(...)}` with `<BrowserButtons links={cleanmarksLinks} />`, change every `./assets/…` to `/cleanmarks/assets/…` and `../assets/nando-avatar.png` to `/assets/nando-avatar.png`, import `cleanmarks.css`, load the demo with `<script>import "../scripts/cleanmarks-demo.js";</script>`. Title `Cleanmarks — A fresh start for your bookmarks`, description and path `/cleanmarks` as in the old `build.mjs`; layout `product` set.
- [ ] **Step 7: Run** `cd apps && bun run check` → Expected: tests pass, build succeeds, `Checks passed`. Manually in `bun run dev` at `/cleanmarks`: press the demo button twice and confirm counts toggle; with JavaScript disabled in devtools confirm all text and three disabled buttons show; compare against the old live page at 320px and desktop.
- [ ] **Step 8: Commit** `feat: port Cleanmarks product page`.

---

### Task 4: Docs and keep the portfolio untouched

**Files:**
- Modify: `tsconfig.json` (add `"exclude": ["apps", "dist"]`)
- Create: `apps/README.md`

- [ ] **Step 1: Baseline.** On a clean checkout of `main` equivalent (stash nothing; just run) from the repo root: `bun run check` and `bun run build`; note the result. If `check` already reports pre-existing errors, record them; they are not this plan's problem.
- [ ] **Step 2: Add the `exclude`** to root `tsconfig.json`. Re-run `bun run check` and `bun run build` at the root → Expected: same result as the baseline, and no diagnostics mention `apps/`. Confirm `git diff --stat main -- . ':!apps' ':!docs'` shows only `tsconfig.json`.
- [ ] **Step 3: Write `apps/README.md`:** what this is, `bun install`, `bun run dev`, `bun run check`, how store links are edited (`src/data/apps.ts`, `null` vs https URL), how to add an app (page under `src/pages/`, entry in `apps`, assets under `public/<slug>/`), Vercel project settings (root directory `apps`, framework Astro, install `bun install`, build `bun run build`, output `dist`), and the reversibility note from the spec.
- [ ] **Step 4: Commit** `chore: exclude apps from portfolio type check and document apps project`.

---

### Task 5: Deploy and cut over (needs Nando)

**Files:** none. Steps involve Vercel, Cloudflare and GitHub; ask Nando before each outward action.

- [ ] **Step 1: Push the branch** `git push -u origin apps-section` (ask first if not already approved) and open a PR to `main`. Do not merge yet.
- [ ] **Step 2: Create the second Vercel project** (dashboard or `vercel` CLI) from the `nan.do` repo with Root Directory `apps`, framework Astro, so the PR gets a preview. Confirm the portfolio project's preview for the PR still builds and `nan.do` pages are unchanged.
- [ ] **Step 3: Verify the apps preview URL:** `curl -sI <preview>/` → 200; `/cleanmarks` → 200; `/cleanmarks/` → 308 or 301 with `location: /cleanmarks`; `/nope` → 404 with the custom page; `/cleanmarks/assets/screenshot.png` → 200; `/assets/nando-avatar.png` → 200. If the preview is protected by Vercel Authentication, use `vercel curl` or disable protection for the check.
- [ ] **Step 4: Merge the PR.** Confirm `https://nan.do/` is unaffected.
- [ ] **Step 5: With Nando's go-ahead, add `apps.nan.do`** as a domain on the new Vercel project and read the DNS target Vercel shows. Tell Nando exactly which Cloudflare record to change (`apps` CNAME from `nandorocker.github.io` to Vercel's target, keep DNS-only) and wait for confirmation that it is done.
- [ ] **Step 6: Verify live over HTTPS** with the same curl checks as Step 3 against `https://apps.nan.do`, plus confirm the certificate is valid and the canonical tag in the HTML is `https://apps.nan.do/cleanmarks`.

---

### Task 6: Retire the old repo (needs Nando's explicit go-ahead)

**Files:** none.

- [ ] **Step 1: Ask Nando to confirm** deletion (versus archiving) of `nandorocker/apps`. Do nothing until they answer.
- [ ] **Step 2: Clear the Pages custom domain** in the old repo (`gh api -X DELETE repos/nandorocker/apps/pages`, or in Settings → Pages) so nothing else claims `apps.nan.do`.
- [ ] **Step 3: Delete or archive** the repo as confirmed (`gh repo delete nandorocker/apps --yes` needs the `delete_repo` scope; otherwise `gh repo archive nandorocker/apps --yes` or have Nando delete it in settings). Remove local `~/code/apps` only after confirming it has no uncommitted work (`git -C ~/code/apps status`).
- [ ] **Step 4: Final check:** `curl -sI https://apps.nan.do/cleanmarks` still returns 200 after the repo is gone.
