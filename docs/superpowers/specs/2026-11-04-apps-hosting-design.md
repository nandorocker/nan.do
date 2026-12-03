# apps.nan.do hosting design

Date: 2026-11-04
Status: approved in conversation (monorepo; revised after review of Vercel routing), plan next

## Intent

`apps.nan.do` is a listing of Nando's apps. Each app's home is `apps.nan.do/<app-name>`.
Everything lives in the `nan.do` repo, in an `apps/` folder that is its own small Astro
project and deploys as a second Vercel project on `apps.nan.do`. The earlier idea of keeping
each app's page in its own repo (served through rewrites to GitHub Pages) was dropped: too much
plumbing (three systems, cross-origin CSS, redirect workarounds) for pages that change a few
times per release.

## Goals

1. One repo (`nan.do`). `apps/` is a self-contained Astro project; the portfolio at the repo root is untouched.
2. Real shared code across apps: one layout, one stylesheet, no copied markup.
3. Free hosting; no new services beyond a second Vercel project on the same account.
4. Adding an app means adding a page under `apps/src/pages/` and one entry in the data file.
5. Clean URLs: `apps.nan.do/` and `apps.nan.do/cleanmarks`.

## Non-goals

- Moving or changing `ocp.nan.do` (stays on its own GitHub Pages site and repo).
- Restyling the Cleanmarks page. Port it as-is.
- Making the apps section look like the portfolio. They have different art direction.
- A per-app repo workflow. If an app's site outgrows a folder, it can leave later (see Reversibility).

## Anti-goals

- App pages copy-pasted with their own nav/footer markup.
- Any change to how `nan.do` itself is built, routed or served.
- Two live URLs for the same content.

## Current state (found 2026-11-04)

- `nan.do` repo: Astro 5.16.1 + Tailwind, bun, `trailingSlash: "never"`, deployed on Vercel
  (`vercel.json`: bun build, `dist`). No test runner; `package.json` has `astro check`.
- `github.com/nandorocker/apps` (local `~/code/apps`) holds the Cleanmarks page and shell:
  `assets/shell.css`, `cleanmarks/cleanmarks.css`, `cleanmarks/demo.js`, `templates/shell.mjs`
  (head/nav/footer/download markup), `templates/cleanmarks.mjs` (page body), `site.config.json`
  (store links, all `null`), `scripts/check.mjs` (static assertions), and assets (avatar, icon,
  browser logos, bookmark svg, screenshot). Published via GitHub Pages with `docs/CNAME`.
- DNS: `apps.nan.do` is a Cloudflare DNS-only CNAME to `nandorocker.github.io`.
- The existing page loads Nunito Sans and Work Sans from Google Fonts, needs no JavaScript for
  content (only a progressively revealed demo button), canonicals are `https://apps.nan.do/cleanmarks/`.

## Why a separate project and not host routing in the main one

Vercel serves a matching static file before applying `vercel.json` rewrites, so a host rule
mapping `apps.nan.do/` to `/apps` could be shadowed by the portfolio's own `index.html`. Fixing
that needs Routing Middleware and a redirect for `nan.do/apps`, and puts the main site at risk.
A separate project with root directory `apps/` avoids all of it.

## Design

### Structure

```
apps/
  package.json, astro.config.mjs, tsconfig.json, vercel.json, README.md
  src/
    layouts/AppsLayout.astro      head, canonical, nav, footer
    styles/shell.css              from old assets/shell.css
    styles/cleanmarks.css         from old cleanmarks/cleanmarks.css
    scripts/cleanmarks-demo.js    from old cleanmarks/demo.js, behaviour unchanged
    components/BrowserButtons.astro
    lib/downloads.ts              validation + button model for store links
    data/apps.ts                  app list + Cleanmarks store links
    pages/index.astro, cleanmarks.astro, 404.astro
  public/assets/nando-avatar.png
  public/cleanmarks/assets/*      icon, screenshot, browser logos, bookmark.svg
  scripts/check-dist.mjs          static assertions on the built output
  tests/                          bun tests
```

File names are the builder's call within these principles: the apps project has its own
layout and stylesheet (not Tailwind, not `BaseLayout`), and the Cleanmarks CSS and demo
behaviour are carried over unchanged.

### URLs

Astro `trailingSlash: "never"`, matching the main site, and `apps/vercel.json` sets
`trailingSlash: false`. Canonicals are `https://apps.nan.do/` and
`https://apps.nan.do/cleanmarks`. The old `/cleanmarks/` redirects to `/cleanmarks`. Because a
page without a trailing slash breaks relative URLs, all local links and assets use root-absolute
paths (`/cleanmarks/assets/icon128.png`, `/assets/nando-avatar.png`).

### Cutover order

1. Build the `apps/` project on a branch; verify locally and on a Vercel preview URL.
2. Create the second Vercel project (root directory `apps`), connected to the `nan.do` repo.
3. Add the `apps.nan.do` domain to it; in Cloudflare change the `apps` record from the GitHub
   Pages CNAME to Vercel's target. This is the live switch; do it last.
4. Verify over HTTPS: `/`, `/cleanmarks`, the `/cleanmarks/` redirect, assets, fonts, demo,
   disabled download buttons, canonical tags, a 404 page.
5. Remove the old repo: clear its Pages custom domain in GitHub settings, then delete or archive
   `nandorocker/apps` and remove local `~/code/apps`. Only after step 4 passes, and only with
   Nando's explicit go-ahead at that moment.

### Reversibility

URLs are `apps.nan.do/<app>` wherever the code lives. If an app's site becomes a real project
(OCP is that kind), it can move to its own repo and be served from `apps.nan.do/<app>` with a
single Vercel rewrite to its own deployment. No visitor-facing change.

## Decisions made by Nando

- Subdomain `apps.nan.do`, not `nan.do/apps`.
- Monorepo: everything in the `nan.do` repo, shared CSS across apps.
- No consent banner on the apps pages for now.
- The old `apps` repo is removed at the end.

## Calls made by the designer (check these)

- Separate Vercel project with root `apps/`, not host routing inside the portfolio project.
- A separate Astro project in `apps/` (same Astro version, bun) rather than plain HTML.
- Own layout and stylesheet; no Tailwind, no `BaseLayout`.
- Canonicals use the no-trailing-slash form.
- Store links move to a typed data file; "null = disabled button" behaviour is kept.
- The old Node build and `check.mjs` are replaced by Astro plus a smaller `check-dist.mjs` and bun tests.

## Left to the builder

- Exact file names and component extraction.
- Whether fonts stay on Google Fonts or are self-hosted (not required).
- Vercel and Cloudflare click paths (Vercel CLI and `gh` are available locally).

## Risks

- Hobby plan terms cover personal, non-commercial use.
- Both Vercel projects rebuild on every push to the repo unless an ignored-build-step is added
  (optional, not planned).
