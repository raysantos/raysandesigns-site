# raysandesigns.com — notes for Claude

Plain static site: HTML, one stylesheet (`assets/css/site.css`), one script (`assets/js/site.js`). No build step. Pushing to `main` deploys.

This file is the single source of truth for the site. Keep **Current state** and **Open items** up to date whenever a change lands, so the next session starts from the facts.

## How Ray works on this site

- **Where the work happens.** Since 2026-10-11 every site change is made in Claude Code on this repo. Before that, it was done in Ray's claude.ai Project "Raysan Designs"; that Project's `raysandesigns-site-handoff.md` is a frozen snapshot, and this file wins if they disagree.
- **Why the site is hand-coded.** It used to be WordPress with an Elementor template whose license expired. Ray chose a lightweight hand-coded rebuild on Material Design fundamentals that keeps his original site's look. Don't suggest moving back to a CMS or adding a build step.
- **How a request runs.**
  1. Ray describes the change and says **dev** or **live**. If he doesn't, ask before touching anything.
  2. Pull, make the change, bump `?v=` if CSS or JS changed, commit and push.
  3. If it went live, re-apply it on `dev` (see Hosting and branches).
  4. Update **Current state** / **Open items** below in the same push.
  5. Reply with one or two sentences on what changed and the URL to check (dev preview or live). No step-by-step recap.
- **Portfolio direction.** Fewer portfolio items, focused on Ray's own apps, with Iconic as the centerpiece for his Google icon designer application. Some pages are built for a specific job application (e.g. `asthma-assistant.html`); keep those unlisted until he says otherwise.
- **Source material Ray supplies.** CheQRboard (first called TRAKID) comes from his Trakid Figma file (`figma.com/design/dvkeDHFYYEUelhlfSKWEzU/Trakid`); the 37 older low-res exports in his claude.ai Project "Raysan Designs" are superseded. He also has OSG icon set files for showing icon work. ProAxion = the Industrial IoT App (Zero Copy Labs client work), where he refined the icons.
- **His own conventions.** The icon-only sun/moon theme toggle (no words) is Ray's signature element across all his projects; keep it as is.
- **GitHub account:** `raysantos` (username raydiculous; same account).

## Hosting and branches

- **Cloudflare Pages** project `raysandesigns-site`, deploying automatically on push.
  - `main` → live: raysandesigns.com, www.raysandesigns.com, raysandesigns-site.pages.dev
  - `dev` → private preview: dev.raysandesigns-site.pages.dev
  - The free plan builds one deploy at a time, so a push can take a few minutes when others are queued.
- Ray says whether a change goes on **dev** (preview) or **live** (`main`). If he doesn't say, ask.
- When a change goes live, apply the same change to `dev` as a normal commit on top of `dev` (cherry-pick or re-apply). Never force-push, and don't merge `main` into `dev` from a shallow clone; it conflicts.
- Other branches: `archive-cheqrboard` (old long CheQRboard case study), `case-study-templates-draft` (eight placeholder pages for the old small work cards). Leave them alone unless asked.
- **Caching** (`_headers`): HTML is no-cache, `/assets/*` caches for 5 minutes. That's why the `?v=` bump below matters.
- **DNS** is on Cloudflare; the registrar is Bluehost. The mail, imap, pop, smtp and ftp records point to Bluehost and must stay "DNS only". Don't touch them, and don't suggest cancelling Bluehost without checking whether @raysandesigns.com email is in use.

## Current state (2026-10-21)

**Live home page.** Focused on Ray's own apps, with Iconic as the centerpiece (it supports his Google Senior Icon Designer application).
- Flagship: Iconic (`iconic.html`), full-width `.feature.flagship` card, overline "FEATURED · ICON DESIGN SOFTWARE". Its image (since 2026-10-20) is `assets/img/iconic-hero-ui.webp`, also the lead image of `iconic.html`: the live Iconic app at 1600×1000 with sixteen of Iconic's own interface icons from `src/icons.ts` in the Iconic repo (select, pen, pencil, hand, zoom, path, eye, lock, layers, design, rotate, artboard, copy, trash, component, keyboard), picked so no two share a shape; keylines and audit off. Captured with headless Edge over CDP, since the browser pane only screenshots at half size. `iconic.html` (2026-10-20) is paragraphs only, no bullets: four story sections (problem + process, Material mode + export + testing, booleans and badges, type-design tools) plus one-paragraph Revisions and Things to improve. **No phone angle yet** (Ray: "it's not there yet"): the PC and phone section and `iconic-mobile.webp` were removed, and the Iconic copy doesn't mention phones. The "All icons" overview and the badge clip still show the old file/folder sample set.
- Then `.app-grid` (`#work-grid`), image on top in a 16:9 frame: The Iconic logo, Puffer, Kids Week, Resin Matrix, AppFill, Float Video.
- `iconic-logo.html` (live 2026-10-12): the Iconic logo case study. Since 2026-10-20 it uses the short format, like `error-proof-revisions.html`: sidebar without lede or contents list, the morph figure, one `.cs-copy` section ("Fifteen versions in twenty minutes") of exactly two paragraphs on how the logo was revised, then the final v3 sizes row. No story sections, Revisions or Things to improve (Ray's call; the longer versions are in git history before this change). Its lead figure is an inline SVG that morphs through six real versions (JS at the bottom of the page; respects reduced motion). Icons live in `assets/img/iconic-logo/` as SVG, pulled from the Iconic repo history. Linked from its home card and a "The logo story" button on `iconic.html`.
- Card chips are varied on purpose; The Iconic logo: Logo design, Icon design, Brand. never repeat "AI-assisted build" or "Mobile web app". Iconic: Icon design, Icon systems, Tool design. Puffer (formerly Asthma Log, page `asthma-log.html`): Health UX, Mobile UX, Real-time sync. Kids Week: Information design, Schedule design, Mobile UX. Resin Matrix: Data design, Comparison UX, Decision support. AppFill: Interaction design, Chrome extension, Automation. Float Video: Video UX, Browser tools, Self-hosted updates.
- **Problem / Solution / Result format (2026-10-21, Ray's ask: "Keep it short Problem Solution Result").** `float-video.html` and `appfill.html` use it: lead figure, then exactly three sections with ids `problem`, `solution`, `result` (contents icons `report`, `lightbulb`, `task_alt`), no Revisions or Things to improve. AppFill's longer version (7 sections, Revisions, Things to improve, the read/field clips and settings image) is in git history before this change; those assets are still in `assets/`. AppFill (1.2, 2026-10-26): code `github.com/raysantos/appfill`; download page `raysantos.github.io/appfill/` (the "Get AppFill" button and GitHub icon under the lede, same as Float Video).
- `float-video.html` (live 2026-10-21, home card after AppFill): Float Video, a Chrome extension that floats Netflix and other videos in a Document Picture-in-Picture window with subtitles and its own controls, plus a GitHub update checker. Code: `github.com/raysantos/netflix-overlay`; download page `raysantos.github.io/netflix-overlay/` (the "Get Float Video" button). Images `float-video-hero.webp` (also the card), `-compare.webp`, `-update.webp` are HTML mockups rendered with headless Edge: made-up night scene and subtitles, no real Netflix footage or UI. Keep it that way.
- `craftflow.html` (live 2026-11-06, home card after Float Video; chips Hardware workflow, Cross-platform, Background utility): CraftFlow, Ray's background script that makes his Logitech Craft keyboard follow his MX Master 4 between his Mac mini and PC (Logitech Flow never supported the Craft). Problem / Solution / Result format. Images `craftflow-hero.webp` (also the card; HTML diagram, generic devices, no Logitech logos) and `craftflow-log.webp` (the real first successful log lines), rendered with headless Chromium. No code link or download yet; the scripts live on Ray's machines (`~/craftflow` on the Mac, `Downloads\craftflow` on the PC).
- After AppFill (live 2026-10-12): Branded Document System (`document-system.html`, chips Brand systems, Design to code, Document design), then the seven older client projects as `.feature.text-only` stories with no image: Fintech Icon System, Three Brand Launches, Painting Pro Platform, Interactive Statements with Orion AI, Agency Website Refresh, Websites & Intranets, Ventilation & IAQ Launches. Four link out to client sites in a new tab; the rest are `<article>`s. Kickers are discipline · client (e.g. "ICON DESIGN · OSG").
- After Branded Document System (live 2026-10-19): Error-Proof Revisions (`error-proof-revisions.html`, formerly `markup-to-revision.html` titled Markup to Revision, which now 301s here via `_redirects`; title only, no lede; kicker CASE STUDY · AI WORKFLOW, chips Workflow design, Print production, Human + AI). An anonymized case study of a price-list revision round run with AI: no client, product, project numbers or people named, and the page says "AI", never "Claude" (Ray's call). Keep it that way. Ray chose a short format on 2026-10-19: hero plus one section of two paragraphs framed around eliminating human error (no story sections, no Things to improve). Lead image `assets/img/error-proof-diagram-light.webp` (simplified node-graph diagram in the site palette, styled after an n8n-type agent canvas Ray liked, rendered from HTML; Ray asked for it simple) is also the card image.
- `cheqrboard.html` (live 2026-10-21, after Error-Proof Revisions as the last image card before the text-only stories; kicker CASE STUDY · CLIENT WORK, chips Design systems, Product UI, Icon set), rebuilt short: client work (Zero Copy Labs, 2024–2025), 8 story sections plus Things to improve, no Revisions section (client work, like `industrial-iot.html`). **CheQRboard was first called TRAKID** (Ray, 2026-10-20); the lede and problem section say so. Source of truth is the Trakid Figma file (`figma.com/design/dvkeDHFYYEUelhlfSKWEzU/Trakid`, pages CMS, Content Types, Survey, Stripe, UI Kit). On 2026-10-20 every still and clip was re-exported from that file at full resolution, and a Surveys & payments section (survey field picker, results, Stripe payment link editor) plus a Link Tree visitor mockup, template picker and color ramps were added; Pixelay design QA moved into the design system section. Eight looping clips (`cheq-build`, `cheq-poll`, `cheq-mc`, `cheq-warning`, `cheq-schedule`, `cheq-presets`, `cheq-sidebar`, `cheq-card`), each with a `-poster.webp`; the poll and multiple choice clips are phone-preview crops in `.media.phone`.
- `asthma-log.html` (live 2026-10-20): the app was renamed **Puffer** with a purple-to-pink look; the case study, home card, every screenshot and the walkthrough clip were redone in the new colors (rendered from the real app code with made-up dose data; the scripts are not in this repo). The page keeps its `asthma-log.html` address. Earlier, 2026-10-19: the Sharing section is now **Accounts** ("Private, with a login for each caregiver") with a new image `assets/img/asthma-accounts.webp` (sign-in and admin approval screens, rendered from the app with made-up people, no real health data). Added a Revisions section (7 changes) and updated Things to improve. `assets/img/asthma-lock.webp` is no longer used.
- `industrial-iot.html` (ProAxion, live 2026-10-20, still no home card on `main`): trimmed to the length rules, title accent on "IoT", and a new **Sign-in** section ("Errors that point at the fix") with `proaxion-login-error.webp` and `proaxion-login-toast.webp`, cropped from the Figma file's Login Screen frames. Seven story sections plus Things to improve; no Revisions (client work).
- **Show more work:** only the first row of `#work-grid` shows (3 on desktop, 2 under 1100px, including tablets and phones); a pill button under the grid opens the rest and turns into "Show less". `site.js` adds `.collapsed`, so without JS everything shows.
- **Shuffle on every load (live 2026-11-06, Ray's ask: "Shuffle my projects on load, even the main one"; replaces the 2026-10-21 daily shuffle):** `site.js` shuffles all image case study cards with `Math.random` on each page load, the flagship included. The first card takes the lead slot (`.flagship` moves to it, it moves above `#work-grid`, and its kicker's "CASE STUDY" becomes "FEATURED"; the old lead goes back to "CASE STUDY"). The lead media sits in a 16:10 cover-cropped frame so any card fits there. Text-only older work stays last in written order. The order in `index.html` (Iconic on top) is only the no-JS fallback. Current versions: `site.css` / `site.js` `?v=20261106a`.

**Work section layout (live since 2026-10-12, Ray's BBC news reference).** No card fills. Iconic is the lead story: text left, big media right (stacked, media first, under 840px). The rest sit three across (two under 1100px; exactly four items go four across), each with a small-radius image, green kicker, title, description and a gray meta line of tags split by thin dividers, closed by a hairline rule; a rule separates the lead from the row. No "Read the case study" link; the title underlines on hover. 600–839px goes two across. Under 600px the row goes two across with image and title only (text-only stories span the row and keep their description). CSS block after `.app-grid` in `site.css`. Current versions: `site.css?v=20261021a`, `site.js?v=20261019a`. Earlier tries: navy cards with full-bleed media (dev `3b4bb45`), no-fill single column (dev `74766ac`).

- **Creative Technologist update (live 2026-12-23).** Ray is focusing his job search on Creative Technologist roles; the to-dos come from a draft brief he hasn't signed off on.
  - Hero: "Creative / Design / Brand" rotates above "Technologist" (still glitches into "Reliable Human" after 10 seconds); the note opens with "A designer who builds." About lede, first paragraph and the meta descriptions match.
  - "Built by me" (`.app-grid.built-grid`, inside `#work`, above Selected Work) holds three looping demos in fixed order: Iconic (`iconic-badges.mp4`), Art Studio, AppFill. They are not in the Selected Work grid.
  - Art Studio links to the public app (`raysantos.github.io/copic-inventory/`, repo `raysantos/copic-inventory`) in a new tab; no case study page yet. `art-studio-card.mp4` is the real app recorded with headless Chromium. **Don't show the job tracker on the site** (Ray, 2026-12-23).
  - Selected Work still shuffles on every load, but inside tiers set by `data-tier` on each card: 1 build, 2 product, 3 brand. The lead slot always goes to a tier 1 card. New image cards need a `data-tier`.
  - Case study meta now names the tools everywhere: "Built with" for things Ray built, "Designed in" for client design work. Versions: `site.css` / `site.js` `?v=20261222a`.
  - Where the older notes above say Product / Visual / Icon Designer, the old About lede, or Iconic as the flagship, this entry wins.

**On dev only, waiting for Ray's approval.**
- Home page on dev: Industrial IoT App card (chips IoT, Dashboards, Icon design). On dev the cards are ordered differently from `main`; `main` is the reference for the Work grid.
- `asthma-assistant.html`: model UX case study for the Google DeepMind Senior Model UX Designer application. Unlisted and `noindex`. Don't add a home card or merge to `main` until its "To do" sections are filled in.

## Design decisions

- **Foundation:** Material Design 3 tokens and components in the original site's look. Animated hero gradient. Sofia Sans headings (300–700), Google Sans Text body. Navy and white cards, 30px radius. Type uses the `--fs-*` tokens on an 8px line-height rhythm.
- **Header:** "Raysan Designs" wordmark on a cream fade (#ffecce), running to the left edge on phones. In dark mode the fade is a vibrant coral-to-orange (`--wordmark-fade` in the dark tokens; made brighter 2026-10-21 at Ray's ask). Icon nav pills that expand to labels on hover; LinkedIn is an icon-only pill at the far right. A progress bar starts after the hero.
- **Phone nav:** under 600px the top nav hides and a bottom `.nav-bar` (Work, Experience, About, Contact) shows, on every page. Case studies link to `index.html#…` with Work active.
- **Page slide (live 2026-10-21, Ray's ask):** leaving a case study for the home page (back arrow, browser Back, logo, nav) slides the case study off to the right while the home page slides in from the left; opening a case study from the home page does the reverse. 560ms. The header and phone `.nav-bar` have their own `view-transition-name`, so they stay put and only the Work highlight fades. Cross-document view transitions with the `back` / `forward` types: `pageswap` in `site.js` picks the direction and skips every other navigation, and an inline `pagereveal` script in every page's `<head>` (right after the theme script; copy it to new pages) plays the incoming half. Browsers without them (Firefox) get a JS fallback on link clicks (`html.slide-back` / `.slide-forward` with `.out` / `.in`). The back arrow links to `index.html` (top of the page), not `#work`. Reduced motion skips it.
- **Touch:** no tap highlight and no sticky hover states (`@media (hover: none)` block at the end of `site.css`).
- **Hero:** left-aligned, vertically centered. Eyebrow "— HI, I'M A", then a rotating Sofia Sans Light word (Product / Visual / Icon, every 4.6s) above "Designer". After 10 seconds the headline glitches (scramble plus RGB-split jitter, `.glitching` in `site.css`) into "Reliable Human" and stays there (live 2026-10-21, Ray's idea; reduced motion swaps it with no glitch). At the same moment the gradient glitches into a random New York graffiti photo (eight free Unsplash photos in `assets/img/graffiti/`, named by Unsplash photo ID, list and photographers in `site.js`; refreshed 2026-10-23 with a new set of eight, 1920px WebP at about 300 KB or less, none with crude or political slogans) under a dark scrim, with a small "Photo by … on Unsplash" credit bottom right. Status line: "Currently designing at Panasonic North America." No buttons, no down arrow.
- **Never call Ray "Senior"** in his own voice (hero, About). Past job titles in Experience keep their real names.
- **Anonymized projects** (e.g. `error-proof-revisions.html`): no Client field in the meta, and no client, product or people named anywhere.
- **Code links:** "View the code" is GitHub's official mark on its own as the link (`.gh-btn`, no button outline), not a text button. Ray tried Octocat character art and settled on the logo.
- **Work cards:** title-case titles, then the description. No logos.
- **Case studies:** multi-step flows are looping MP4 clips, not wide strips of frames.
- **Experience:** company logo bubbles. Raysan Designs is a cream-fade bubble with a black R, which is also the favicon. Education: Pratt and SVA NYC, stacked.
- **About:** a one-sentence `p.big` lede ("I'm Ray Santos, a visual designer with 15+ years in iconography, brand identity and UX/UI, trained in communication design at Pratt."), then three paragraphs: skills, versatility, hobbies.
- **Contact card:** email and LinkedIn only, icon and value, no labels or copy button. No phone number anywhere.
- **Tried and reverted, don't bring back:** a "Kitchen Confidential" voice for About, a Marvel-card power-ratings chart, logos on work cards.

## Open items

- Ray to confirm "15+ years", and confirm who built CheQRboard and ProAxion so those pages can say what he designed versus what developers built.
- Ray to review Industrial IoT on dev, then merge it to `main`.
- Trim `document-system.html` to the case study length rules below.
- Fill in the "To do" sections of `asthma-assistant.html`: instructions v1→v3, eval results, control screens, live playground.
- Add a résumé link once the Google Senior Icon Designer resume is built.
- Suggested, not started: an icon showcase strip, an og:image social preview.

## Case studies

Every case study page follows the same shape. Use an existing one (`asthma-log.html`, `kids-week.html`) as the template.

**Keep it short.** A reader should get the whole story by skimming headings, first sentences and captions.
- Lede: two sentences at most (about 40 words).
- Six to eight story sections, not counting Revisions and Things to improve. Merge thin sections rather than adding new ones.
- Each section body: one short paragraph (about 60 words) **or** one lead sentence plus up to four one-line bullets. Lead with the decision or outcome, not the backstory.
- The `h2` carries the point on its own; the body backs it up rather than restating it.
- Captions: one line, about 15 words, starting with a bold phrase.
- Revisions and Things to improve items: one sentence each after the bold title.

**Sidebar layout (live 2026-10-19, Ray's pick).** Every case study uses `.cs-layout`: a sticky left `aside.cs-side` (icon-only back arrow, overline, Title Case h1 in Sofia Sans 400 with a `--md-secondary` accent, lede, any `.actions` buttons, a `dl.cs-meta` of details (one column on desktop, two when stacked), and `nav.cs-toc`, a table of contents of the section labels with icons) and a right `div.cs-main` (lead media, then every section). Section labels live only in the contents list, not above each h2. Stacks under 960px, where the contents list hides. Figures (`.fig.col`, `.fig.narrow`) start at the left edge of `.cs-main`; the old 252px label-column offset was removed 2026-10-20. On `iconic-logo.html` the grey `.icon-row` panels run full width with the icons aligned left. **Media panels (live 2026-10-20, Ray's pick, after the Error-Proof Revisions diagram canvas):** every case study `.fig .media` (not `.bare`) and the `.morph` / `.icon-row` panels on `iconic-logo.html` get a light dot grid (16px, `--md-outline` at 25%) on white (`--md-surface-container-lowest`), 20px corners (`--shape-l`), no border and no padding (Ray tried grey, a hairline edge and 30px padding, then dropped them). Text inside a dotted panel (icon captions, the morph label and Pause button) sits on a patch of the panel color so the dots don't run through it. **Phone screens (live 2026-10-20):** every full phone screen in a case study has `.phone` on its `.media` and shows at one size, 280px wide, in the same frame (3px `--md-outline-variant` border, 28px corners); a `.duo` with a phone gets a 280px first column. Two-phone composites (the Puffer screen pairs) get `.phones-2`, capped at 580px so each phone lands at about the same size. Add `.phone` to any new phone screen. `site.js` highlights the contents link for the section in view. CSS block at the end of `site.css`. Pages were converted with a script; the old `.cs-hero` / `.step` markup is gone from case studies.

1. Sidebar: back arrow, overline, title, lede, meta, contents.
2. Story sections (`<section class="cs-sec" id="…">` with `.cs-text` > `div` > `h2` + `.copytext`, inside `.cs-main`). Each section's label and icon go in the contents list as `<li><a href="#id"><span class="ms">icon</span>Label</a></li>`.
3. **Things to improve** (always the last content section, right before the contact block). Use this markup:

```html
<section class="cs-sec improve" id="whats-next">
  <div class="cs-text">
    <div>
      <h2>Things to improve</h2>
      <div class="copytext">
        <ul>
          <li><span class="ms" aria-hidden="true">radio_button_unchecked</span><span><b>Short title.</b> One or two sentences: what falls short today and what would fix it.</span></li>
        </ul>
      </div>
    </div>
  </div>
</section>
```

   Aim for three to five honest items: gaps in the current version, lessons learned, and what you'd do next. Write them as plain statements, not apologies.

   **Keep it current.** When a project gets revised, check off the items the revision addresses: give the `<li>` `class="done"`, swap the icon to `check_circle`, and start the text with "Done:" plus what shipped. Never delete a checked item. If only part is done, check off the done part and add a new unchecked item for what's left. Add new items as new gaps show up.

   **Revisions section.** Right before Things to improve, a `<section class="cs-sec" id="revisions">` listed in the contents as `history` / "Revisions" and the h2 "What changed since launch" lists changes in groups, each a `<p><b>Group</b></p>` followed by a `<ul>`: New features (icon `new_releases`), Improvements (`auto_fix_high`), Fixes (`build`), and Tried and taken back out (`undo`). Add to it on every revision, and update any story section, caption, screenshot or clip the change made out of date. To keep the page short, the `.copytext` opens with one sentence naming the biggest changes, and the grouped lists sit inside a collapsed `<details class="changes"><summary><span class="ms" aria-hidden="true">expand_more</span>All N changes (or "1 change")</summary> … </details>`. Update N when adding items.
4. Contact block and footer, copied from the home page.

## Working rules

- Several conversations edit this site at once. Pull before every change, touch only the files the task is about, and rebase before pushing.
- When `site.css` or `site.js` changes, bump its `?v=` value (date plus a letter, e.g. `20261011b`) on every page that links it, so browsers load the new version.
- Images live in `assets/img/` (WebP), clips in `assets/video/` (H.264 MP4, muted, looping, with a WebP poster).

## Light / dark mode

- Light is the default. The footer has a sun/moon `.theme-toggle` button, and `site.js` sets `data-theme="dark"` on `<html>` and saves the choice in `localStorage`.
- Every page needs the one-line theme script right after the `theme-color` meta (it prevents a light flash), plus the toggle button in `.site-foot`. Copy both from `index.html`.
- Use the `--md-*` color tokens, not hard-coded colors, so new sections work in both modes. Dark values live under `:root[data-theme="dark"]` at the end of `site.css`.
