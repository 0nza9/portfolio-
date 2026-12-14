# Portfolio – Onza (Nathan)

Personal portfolio of Nathan, BTS SIO student (SLAM option), looking for an alternance.
All site content is in **French**; keep new copy in French with proper typography
(’ apostrophes, `&nbsp;` before `!`/`?`/`:`).

## Stack
- Static HTML pages, no framework, no bundler. Open `index.html` directly in a browser.
- Tailwind CSS v4 + daisyUI v5 via the Tailwind CLI.
  - Source: `src/css/input.css` → compiled to `src/css/output.css` (committed, linked by every page).
  - `npm run dev` watches and rebuilds `output.css`. **Rebuild after adding new utility classes**, or they won't exist.
- One shared script: `src/js/main.js` (vanilla JS, IIFE modules keyed on `data-*` attributes).
- Fonts from Google Fonts in each page `<head>`: Fraunces (headings), Inter (body), JetBrains Mono (labels/badges), Caveat (about-page sticky notes).

## Pages
- `index.html` – home "dashboard": hero, "En bref", project slider (4 slides: RustianLife, Sound React, Point Particle, Desktop Widgets → GitHub repo), sidebar (statut + CV, Discord live widget, skills), footer "Tech talk" RSS marquee.
All pages sit at the repo root so Netlify serves them at clean URLs (`/about`, `/rustianlife`…).
- `about.html` – "Mon tableau": draggable sticky notes + polaroid board (desktop only), `#contact`.
- `parcours.html` – "Mon parcours": vertical timeline (`.parcours` in `input.css`; `li.is-current` = filled dot, dashed line to `li.is-next`). Université Gustave Eiffel, licence informatique-mathématiques 2023–2025 (L1–L2) → BTS SIO SLAM 2025–2027 (2e année) → objectif licence/bachelor puis master en alternance.
- Header nav (index, about, parcours only): Accueil · À propos · Parcours; the active tab gets `bg-base-100/30 border-b-2 border-b-accent rounded-b-none` + `aria-current="page"`.
- RustianLife project (featured, Rust game server + Node.js/Prisma dashboard + Discord bots, 300+ member community), 5 pages linked by a sub-nav:
  `rustianlife.html` (vue d’ensemble) → `rustianlife-serveur.html` (serveur & infra) → `rustianlife-plateforme.html` (plateforme & bots) → `rustianlife-wipes.html` (wipes automatisés) → `rustianlife-bilan.html` (bilan).
- Sound React (TouchDesigner GPU audio-reactive particles, built by Python scripts): `sound-react.html` → `sound-react-detail.html` (dans le détail).
- Point Particle (TouchDesigner + MediaPipe, hand-controlled point cloud): `point-particle.html`. Demo at the top: `point-particle-demo.mp4` (silent, cropped from a TouchDesigner screen recording). Its three `src/img/point-particle-*.svg` are drawn illustrations, not captures of the project.
- Every page uses the same relative paths (`src/img/...`, `src/css/output.css`, `src/js/main.js`) and links to others by file name (`about.html`), so `file://` still works.
- `_redirects` (Netlify) 301s the old `src/html/*` URLs to the new ones. Keep pages at the root: moving one into a folder changes its relative paths.

## Head / sharing
- Every page: `src/img/favicon.svg` ("N" monogram drawn as shapes, ardoise colors), `src/img/apple-touch-icon.png` (180×180), `theme-color` #313E50.
- Link preview: `og:image` = absolute URL `https://enguehardnathan.netlify.app/src/img/og-image.png` (1200×630) + `twitter:card` summary_large_image.
  The PNG is rendered from `scripts/og-image.html` with headless Edge (command in that file's header comment). Update it when the status changes (e.g. alternance trouvée).

## SEO
- Canonical domain: `https://enguehardnathan.netlify.app`, clean URLs with no `.html` (`/`, `/about`,
  `/rustianlife-serveur`...). Every page carries `<link rel="canonical">` + `og:url` on that form --
  Netlify serves both `/about` and `/about.html`, so the canonical keeps them from counting twice.
- Each page also has `og:description` (mirrors `<meta name="description">`), `og:site_name` = Onza,
  `og:locale` = fr_FR. Keep ampersands written `&amp;` inside meta `content` attributes.
- Structured data (JSON-LD, before `</head>`): `Person` on `index.html`, `BreadcrumbList` on the
  7 project pages. It is raw text inside `<script>`, so `&` stays a bare `&` there -- never `&amp;`.
- `robots.txt` + `sitemap.xml` live at the repo root; **add every new page to `sitemap.xml`**.
- One `<h1>` per page, first heading in the document. On the project pages the hero heading is an
  `<h1 class="... page-title">`: `page-title` exists only to hold the old `h2` size on phones, because
  the <=640px heading rules in `input.css` are unlayered and so beat Tailwind's `text-5xl`.

## Design system
- Active theme on every page: `data-theme="ardoise"` (dark slate: base #313E50 / #3A435E / #455561, text #E6E8EE, primary #8EAAE3). In ardoise, bold text is auto-colored primary.
- Alternate theme `boheme` (light cream + "Ember" palette: #220901, #621708, #941B0C, #BC3908, #F6AA1C) still defined in `input.css`.
- Look: daisyUI `card glass` panels over a fixed blurred animated background (`.bg-hero`, `bg-hero.avif` with GIF fallback, tinted per theme).
- Section labels: `font-mono text-xs uppercase tracking-widest text-primary`.
- Project card figures: banner image + slate gradient tint + logo, hover swaps in a video.
- Mobile overrides (≤640px) live at the end of `input.css`, outside `@layer`.

## main.js behaviours (data attributes)
- Clean URLs (http/https only): strips `#anchor` from the address bar via `history.replaceState` and handles same-page `#` links by scrolling without changing the URL. Strips `.html` / `index` only on non-local hosts: VS Code Live Server can't serve `/about`, so never rewrite links in JS. On Netlify, its Pretty URLs processing already rewrites `about.html` links to `/about` server-side.
- `.reveal` – zoom-in on scroll (toggles each time); `html.intro` – first-visit-per-session intro on home.
- `[data-slider]` – home project slider with dots.
- `[data-hover-video]` + `data-video-id` (YouTube) or `data-video-src` (local mp4) – hover preview.
- `[data-video-gate]` – "sound warning" overlay before playing a video with audio; auto-pauses off-screen.
- `[data-board]` / `[data-draggable]` – about-page drag.
- `[data-discord-widget]` with `data-guild-id` – live Discord member/online count.
- `[data-hn-widget]` – "Tech talk · Veille tech" marquee of French tech news (titles via textContent only).
  The `hn-` names are historical (it used to show Hacker News). It reads `src/data/feeds.js`
  (`window.TECH_TALK_FEEDS`), generated by `scripts/fetch-feeds.mjs` and refreshed every 4 h by
  `.github/workflows/feeds.yml` (static site → no browser-side RSS because of CORS). Loaded as a
  `<script>` so it works on `file://`. Change sources in the script's `FEEDS` list.

## Known loose ends
- CV link points to `src/cv/CV-Nathan.pdf`, which doesn't exist yet.
- `src/img/CapCut_..._installer.exe` is committed by mistake (not used by the site).
- `src/img/sound-react-showcase.mp4` is ~25 MB; heavy for a static site.
- `.claude/settings.json` has permissions pointing at an old machine (`C:\Users\rayen`, `/f/portfolio`).
- `node_modules/` isn't installed in this checkout, so `src/css/output.css` was last edited by hand
  (the `h1.page-title` rule). Run `npm install` then `npm run dev` before adding a new utility class.
