# geeks0n-byte.github.io

Static HTML, CSS, and JS. No build step, package manager, test runner, or export script. Open `index.html` in a browser, or serve the repo root. A push to `main` publishes the repo root (Pages: branch `main`, folder `/`). Live: https://geeks0n-byte.github.io/. Keep this file in `.github/` so Pages does not serve it.

Small readable changes. Subtract before adding. Prove it works before claiming done. Land on `main` via a short-lived PR. Never commit secrets or API keys.

## Pages and copy

- Marketing pages live under `/spaceblox/` (home, guide, about, contact, devlog, press kit, assets, CSS/JS, 404). Guide is `/spaceblox/guide/`. Play stays `/spaceblox/play/`. Keep root `404.html`, `sitemap.xml`, and `.nojekyll`.
- Root redirects to `/spaceblox/` and keeps `ads.txt` and `app-ads.txt` (AdMob and AdSense authorization; site root only, not under a game folder), `google03499aee60edbd13.html`, `robots.txt`, and `ga.js`. Do not link `ads.txt`, `app-ads.txt`, or the Search Console file from pages.
- Old `/about/`, `/contact/`, and `/devlog/` are not pages. Root `404.html` lists the real pages and, when JavaScript runs, sends those old paths there.
- The only privacy policy is `/spaceblox/privacy-policy.html` (Play/AdSense URL). Root `/privacy-policy/` does not exist. Controller details must match the Play listing; change that text only on Giga's say-so.
- The site is only the game: no studio name or location in the copy. Header brand is "Spaceblox". Giga Sichinava appears only as the creator ("Made by Giga Sichinava"). No "The creator" panel or section. Credit lives in the footer, short "Made by…" lines, the structured-data author, and the About intro.
- One home per fact. Do not copy a fact to a second page; link to its home. Home (`/spaceblox/`): hero, "What is Spaceblox?", Features, devlog and release notes, "Made by" band; pitch, feature list, platforms, languages, accessibility. Guide (`/spaceblox/guide/`, nav label "Guide"): How to play, rules, stars and hints, controls, tips, gameplay FAQ, trailer. About: creator, how it is built and tested, privacy approach, funding. Devlog posts: design reasoning.
- Footer Learn more: Guide, Devlog, About, Contact, Press kit. Footer Legal: Privacy policy only, one link to `/spaceblox/privacy-policy.html`.
- `spaceblox/press/`: factsheet and descriptions in the HTML. Logo, icon, key art, screenshots, and gameplay GIF stay in `spaceblox-press-kit.zip`. Linked from the home hero links line and the footer Learn more column.
- About and contact: mark later marketing sections `<!-- COPY: Mark -->`. They load the AdSense script with the other content pages and have no ad unit.
- New content page: copy an existing one (`spaceblox/index.html` head, skip link, header, footer) and add it to `sitemap.xml`. Header nav: Home, Guide, Tips, FAQ, Devlog, About, Contact. Social card `spaceblox/og-image.png` (1200×630) on every page.
- One breakpoint at 720px (`spaceblox/site.css`, Mira's STYLE-SPEC, "soft pixel space"). Inter (body) is self-hosted in `spaceblox/assets/fonts/`; PressStart2P (headings, buttons) is `spaceblox/assets/PressStart2P.ttf`. `spaceblox/shared.css` adds the /spaceblox/ page layout on top of `/spaceblox/site.css`. `spaceblox/site.js`: mobile menu, screenshot carousel (manual only), click-to-load trailer.

## Ads and analytics

- Analytics config lives in root `/ga.js` only: GA4, Consent Mode v2, defaults denied. `ga.js` does not load the AdSense library. Consent is Google's CMP (AdSense > Privacy & messaging); no home-made banner.
- Content pages load `ga.js`, then `adsbygoogle.js`. The player, the privacy policy, and both 404 pages do not.
- Every `.ad-band` ships `hidden` and stays hidden while `ADS_LIVE = false`. After AdSense approval, add each band's `data-ad-slot` and flip `ADS_LIVE`. No slot id, unfilled, or not filled within 5 s: stay hidden (`ga.js`).
- Placements: home between Features and "From the devlog"; the guide after Rules and before FAQ; each devlog post after the article. No AdSense script and no display ad unit on the play page, the privacy page, or either 404.

## Background

`spaceblox/space-bg.js` and `space-bg.css` on home, `/spaceblox/`, devlog, about, contact, and 404. Not on the privacy page (kept unchanged) or the play page (the game draws its own sky). Fixed, behind everything, z-index -1. CSS transform/opacity only. Small screens: 2 layers and shooting stars only. Reading pages: a dimmer 2-layer sky with no effects. Parallax drifts left+up (game `base_scroll_speed` −15,−5). FX (comets, shooting stars, asteroids) spawn on the right and travel left/down (game `SpaceBackgroundFx`), on a random line through a random on-screen point, cross the screen, and are removed. Intervals: 3.8–8.2 s on desktop, 9–16 s on phones and reading pages, at most 3 or 2 at once. No fixed comet or asteroid art. Layers and FX freeze when the tab is hidden, and stay static under `prefers-reduced-motion` or Save-Data.

## Icons and screenshots

- From the spaceblox repo `resources/icons/app_icon_cosmos_256.png` (64×64 pixel art at 4×). `assets/icon-64.png` is the native 64×64 art (header and footer logo, shown at 32 px, pixelated). `favicon.ico` (16/32/48), `assets/icon-192.png` (3×), `assets/icon-512.png` (8×), and `apple-touch-icon.png` (180, corners filled with void) are nearest-neighbour scales. Regenerate them all if the app icon changes.
- WebP screenshots (`spaceblox/assets/shot_*.webp`, 600px wide) are derived from the PNGs. Regenerate both if a screenshot changes.

## Play export

- `spaceblox/play/` is a Godot web export. Never hand-edit `index.pck` or `index.wasm`. Replace them only by copying a fresh non-Mono web export from the spaceblox repo.
- `spaceblox/play/index.service.worker.js` is network-first for `index.pck` and `index.wasm`, and cache-first for `index.html`. If you hand-edit `spaceblox/play/index.html`, change `CACHE_VERSION` too, or returning players keep the old page. Mirror any such edit in the spaceblox repo's `web/shell.html`, because the next export overwrites `index.html`.
- `web/shell.html` must not load `/consent.js` (removed). The game has no in-game consent screen on web. The player page must not load the AdSense library. A fresh web export still copies `web/spaceblox_ads.js` and may put the account meta back on `play/index.html`. Strip both before the player is published again, and bump `CACHE_VERSION` if `play/index.html` changes.
- The play export keeps cross-origin isolation off so AdSense and Analytics can load.
- The loader matches the in-game `LoadingOverlay` (spaceblox `scenes/loading_overlay.tscn`): 35% black dim, white Press Start "LOADING" with 1-2-3-blank dots every 0.45 s, no progress bar. Keep it that way in `web/shell.html`.
- Site top bar is 56px (44px on mobile), plus a short text band above the canvas. `fitPlayCanvas` subtracts the whole chrome height. Keep nothing on top of the canvas (the game's own pause button sits top-left). There is no display ad rail.
