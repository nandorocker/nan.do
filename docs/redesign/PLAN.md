# nan.do redesign — work plan

Branch: `t3/professional-portfolio-redesign`
Reference prototype: [`docs/redesign/prototype/index.html`](prototype/index.html) (open it in a browser; it is the approved design, round 2, v17). Everything below ports that file into the Astro site.

Status legend: `[ ]` todo · `[~]` in progress · `[x]` done. Update the boxes as you go and commit them, so whoever picks this up next knows where things stand.

---

## 1. Decisions already made (don't re-litigate)

**Positioning.** Nando is a design engineer in Prague. Design is the core; he works inside client teams and repos (Figma + PRs, design systems in code, open source). "Prototyped in days" is *not* the hook.
**Buyers.** Startup founders and mid-size AI companies first; event/brand clients (e.g. Freelance Unlocked) second.
**Art direction.** Homepage = "Open studio" (evolution of the current lavender / cream / lime / cherry neobrutalist look, flat offset shadows). Lab page = "Salon hang" gallery wall, same fonts.
**Type.** Work Sans for everything; Instrument Serif only for gallery placards and lab titles; DM Sans only inside the Freelance Unlocked mini-card.
**Colour tokens.** `--cream #fff6ee` `--ink #262628` `--lav #c6c2f2` `--lav2 #d9d7f4` `--lavd #45438a` `--lime #d6dc82` `--cherry #d86072` `--obs #1b1b1c` `--mute #5b5a60`.

**Hero.**
- Headline: "I design the look, the logo and the app. Lately I build them too."
- Lead: independent design engineer in Prague, 20 years, Disney / Berlin Phil / TestFlight, works in your Figma and your repo.
- CTAs: Start a project → contact; See the work → work.
- Cartoon head on the right, mirrored to look left, bleeds to the right screen edge, cut at the collar, no gradient.
- Entrance: text fades up → head rotates up from fully off-screen in one smooth motion (1.1s, delay .35s) → Ask bubble pops in (1.1s).
- Scroll-linked: nothing moves until you're halfway through the hero; then he sinks into the hero's bottom edge at 0.4× your scroll speed (`SINK_START=.5`, `SINK_RATE=.4`), so mostly he scrolls away with the page. Scrolling up reverses it exactly. The bubble scales away once he starts sinking. Off on mobile and reduced motion.
- No status pill and no clock anywhere (both cut as distracting/gimmicky). Contact uses the old site's headline and paragraph verbatim.
- Nav links (Work, Lab, Writing, Contact) are bigger/bolder than the name.

**The face.** Vector only (never the PNG — it looks jagged). `docs/redesign/face/face-paths.txt` has three potrace path strings on separate lines: 1) line art (pupils + moustache removed), 2) white fill silhouette, 3) "The Nando" moustache. Line art + fill use `translate(0,1024) scale(.1,-.1)` in a 1024 box; the moustache uses `translate(440,625) scale(.1,-.1)`. Pupils are separate ellipses (cx 492/662, cy 462) that follow the cursor. Clicking the moustache cycles: The Nando, Handlebar, Walrus, Chevron, Pencil, Van Dyke, Full Beard, Clean shaven (SVG for each is in the prototype `HAIR` array), with a name tag that appears left of the face.

**Floating head (dock).** Bottom-right circle avatar, hair sticks out over the top, circle ends at the last shirt button. Hand-off rule: the dock appears the moment the hero head is completely off screen, and leaves the moment any of it comes back (on phones: when the hero is off screen). Always shown on non-home pages.
- Enter: circle pops up from the bottom, then the head jumps out of it with a bounce.
- The "Ask me …" tease bubble is hidden by default. It fades in on its own for ~1.6s only when there's something new to ask about: right after the head lands, and whenever the context changes (new section, or a new project card in view). Otherwise it only shows on hover/keyboard focus, and stays while you move onto it. Clicking/tapping the head opens the Ask box directly.
- Exit: head hops and drops, circle shrinks down (0.64s). If the hero is already on screen behind it, use the fast exit (0.3s, no hop).
- The tease text is contextual (project in view, lab, contact). Clicking opens the Ask bubble in the dock.

**Selected work.** Option B — sticky card stack (cards scale/darken as the next one stacks over). Projects: Freelance Unlocked (featured, the entire rebrand + 2026 and 2027 conferences), TestFlight, Berlin Phil Digital Concert Hall, Disney SpellStruck. Old projects are framed as samples ("how I'd do it today"); case studies are ~1-minute reads. Options A (sticker peel) and C (index rows) from the prototype are dropped.

**Sections, in order.** Hero → Services ("Design is the core…") → Selected work → From the lab (teaser that matches the Lab page) → Writing (with CTA) → Contact (a small tilted cream tag with a pulsing green dot, "Open to projects for March 2027", above the old site's copy: "Let's Collaborate! Reach Out for a Quote or Project Discussion." + "I'm available for freelance design projects, consulting, workshops and giving talks. I also offer mentoring on ADPList.", then social icons; form on the right).

**Nav.** A thin 1px ink line under the nav, inset to the page margins (like the old site), not full-bleed. It only shows while the page is scrolled to the very top, and fades out as soon as you scroll.
**Footer.** Modelled on the old site's footer: it continues the contact band's colour (cherry), opens with a 1px ink rule, then four columns (Sections, Services, Legal, Elsewhere) with bold link lists, and the old centred legal line ("© Fernando Rossi. All rights reserved. Images and content from featured works…"). Contact also shows the social icon row (LinkedIn, Threads, Dribbble, GitHub, ADPList) using the existing icons in `public/assets/images/social-*`.

**Lab.** bounce.nan.do (BouncyGen), ocp.nan.do (OCP), warp.nan.do (Warp & Shear), FU brand system https://fun-branding-system.pages.dev/ — hung as a salon wall.

**Writing / dislikes.** No "Proof:" lines, no corny headings ("four from twenty years"), no Tetris-dense layouts, minimal type styles. Never invent facts (dates, clients, numbers).

---

## 2. Architecture

- Astro 5 static site (keep). Drop AOS and the old components once the new pages replace them.
- Global CSS ported from the prototype into `src/styles/site.css` (tokens on `:root`). Tailwind stays installed for now but new components use the plain CSS from the prototype — don't spend time translating it to utilities.
- Components (`src/components/v2/`): `Nav`, `Face` (vector face + pupils + facial hair, props: viewBox, flip, interactive), `AskBubble`, `Dock`, `Hero`, `Services`, `WorkStack`, `LabTeaser`, `WritingList`, `Contact`, `Footer`.
- Client scripts as small modules in `src/scripts/` (`face.ts`, `bubble.ts`, `dock.ts`, `hero-peek.ts`, `work-stack.ts`, `nav-colour.ts`). No framework.
- Content: project data in `src/data/projects.ts` (name, kind, title, summary, meta, link, questions, image). Writing as an Astro content collection `src/content/writing/*.md`.
- Pages: `/` home, `/lab`, `/writing`, `/writing/[slug]`, `/work/[slug]` (short case studies: `freelance-unlocked`, `testflight`, `digital-concert-hall`, `disney-spellstruck`; keep existing slugs so old links keep working), `/cookies` (keep).

### 2a. Ask-my-portfolio (AI) — deferred, needs an API decision
Build the UI fully now, against an interface:
```ts
// src/scripts/ask.ts
export interface AskProvider { ask(q: string, ctx: AskContext, onText: (t: string) => void, signal: AbortSignal): Promise<{ text: string; go?: string }> }
```
Ship with `CannedProvider` (the canned answers `A` + `CTX` chips from the prototype; unknown questions get a friendly "I'll answer that properly soon — email me" with the contact link). The `GO: <key>` convention (answer can navigate to a section/project) is part of the contract. Later: a Vercel function `/api/ask` streaming from Claude with `FACTS` as the system prompt — to be discussed (model, cost cap, rate limiting, abuse).

### 2b. Contact form — needs a backend decision
Build the form (name, email, "What do you need?" as a single-choice 2×2 radio grid defaulting to "Not sure yet", message) with validation and a success state. Until a backend is chosen, submit via `mailto:` fallback. Candidates: Vercel function + Resend, or Formspree. Decide with Nando.

---

## 3. Work breakdown

### Phase 0 — groundwork
- [x] Commit plan + prototype reference (this file)
- [ ] `src/styles/site.css` with tokens, base, buttons, nav, bands (from prototype)
- [ ] New `BaseLayout` v2: fonts (Work Sans, Instrument Serif, DM Sans), SEO/canonical/OG kept from current layout, reduced-motion handling
- [ ] `Face.astro` + `face.ts` (vector paths, pupils follow cursor, facial-hair cycle + tag)

### Phase 1 — home
- [ ] Nav (sticky, background colour follows the section under it via `data-nav`)
- [ ] Hero (layout, entrance, Ask bubble, scroll-linked peek)
- [ ] AskBubble component + CannedProvider (chips on focus, answer replaces input, GO navigation)
- [ ] Services section
- [ ] WorkStack (Option B) with 4 projects; "ask about this" buttons
- [ ] Lab teaser
- [ ] Writing list + CTA
- [ ] Contact (headline, one lead line, social icons, form) + footer
- [ ] Dock (enter/exit animations, contextual tease, fast exit near hero)

### Phase 2 — other pages
- [ ] `/lab` salon hang
- [ ] `/work/[slug]` short case-study template + 4 entries (reuse existing images in `public/assets/images/work/`)
- [ ] `/writing` index + post template; 1–2 placeholder posts clearly marked draft (Nando writes the real ones)

### Phase 3 — polish & ship
- [ ] Mobile pass at 375px (stack: bubble, head, headline)
- [ ] Accessibility: focus states, labels, reduced motion, contrast
- [ ] Remove old components/scripts no longer used (AOS, bg_scroll, copy_email, etc.)
- [ ] `bun run build` clean; Lighthouse check
- [ ] Open PR to `main`

### Later (needs Nando)
- [ ] AI backend for Ask (see 2a)
- [ ] Contact form backend (see 2b)
- [ ] Freelance Unlocked images/visuals (not supplied yet — use the brand-system link + placeholder)
- [ ] Real writing posts
- [ ] Round off the nose/lip cut ends left where the moustache was erased (shows on "Clean shaven")

---

## 4. Continuing on another machine
```
git fetch origin && git checkout t3/professional-portfolio-redesign
bun install && bun run dev
```
Open `docs/redesign/prototype/index.html` next to the dev server and match it. Tick boxes in this file as you finish items.

---

## 5. Notes from the current codebase (read before starting)

- **Keep analytics + consent.** `BaseLayout.astro` loads GA4 (`G-ZW8YK10J0Q`) with consent defaulting to denied, and `public/assets/js/cookie_consent.js` grants it via a banner with ids `#cookie-consent` / `#cookie-accept`. Restyle the banner to the new look (bottom-left, so it never collides with the floating head bottom-right), keep the ids and the script, keep `/cookies`.
- **Keep SEO.** Canonical URL, OG tags and `/assets/images/nando_rossi_og.jpg` from `BaseLayout.astro`; update title/description to the design-engineer positioning.
- **Email.** `talk@nan.do` — the old site assembles it in JS (`copy_email.js`) to dodge scrapers; do the same for the mailto fallback.
- **Real profile links.** GitHub `https://github.com/nandorocker`, LinkedIn `https://www.linkedin.com/in/thenandorossi/`, ADPList `https://adplist.org/mentors/nando-rossi`, Dribbble `https://dribbble.com/thenandorossi`, Threads `https://www.threads.net/@nandorocker`.
- **Card images.** The prototype's `tf-char.jpg`, `dch-tv.jpg`, `ss-ui.jpg` (in `docs/redesign/prototype/`) are the optimised card crops; copy them to `public/assets/images/work/cards/`. Case-study galleries can reuse what's already in `public/assets/images/work/{testflight,digital-concert-hall,spellstruck}/`.
- **Case-study facts** to draw from (from the old pages, all confirmed): TestFlight — 2011, at 23 Divide / Burstly, founder Ben Satterfield, Neven Mrgan's propeller-blueprint icon concept, illustrator Vanja Mrgan, TestFlight Guy, designing for developers and testers, crash logs, acquired by Apple. DCH — streaming since 2008, via Ox, tvOS app rebuilt with the Smart TV team and Apple, App of the Year (Japan), platform-agnostic design system, helped build an in-house team. SpellStruck — Artist Arcade + David Bettner (Words With Friends), Disney partnership, Apple Arcade, phone/tablet/TV, touch/keyboard/gamepad, localisation, modular content, topped charts, WWDC + Disney 100th campaign.
- **Needs Nando's words:** each case study's "How I'd do it today" line. Only TestFlight has an approved one (in the prototype's canned answers). Don't write the others for him without review.
- **Fonts.** The current site loads Work Sans only; add Instrument Serif and DM Sans (prototype `<head>` has the Google Fonts URL).
- **Old stuff to remove at the end:** AOS, `bg_scroll.js`, `copy_email.js` (after porting), `mobile_nav.js`, `scroll_to_top.js`, `fslightbox.js`, old `components/*` and `CaseStudyLayout.astro`, once nothing imports them.
