# CLAUDE.md: El Valle Studios site

Read automatically by Claude Code in this repo. This is Daniel Williams-Lopez's own studio site.

**Naming:** the business is now **El Valle Marketing** (formerly El Valle Film Co., renamed 2026-11-23). Most site copy still says "El Valle Studios" and the page links to elvallemarketing.com. Do not rename anything on the site unless Daniel asks.

## How changes ship (house rules)

`main` is the live site. Netlify publishes every push to `main` within about a minute, so nothing goes to `main` directly.

1. **Branch first.** Never commit or push to `main`.
   - Visible changes (copy, design, photos, new sections): use the preview branch `elvalle`. Bring it up to date first: `git fetch origin && git checkout elvalle && git merge origin/main`. Then commit and push. Preview at https://elvalle.preview.elvallemarketing.com about a minute later.
   - Internal fixes (typo, broken link, small tweak): a short-lived branch off `main` is fine.
2. **Review before main.** Run `/code-review` on the change and fix what it finds before opening or merging a pull request into `main`.
3. **Sign-off, then merge.** Open a pull request into `main` and merge it only after Daniel approves. Merging publishes the live site.
4. No Netlify Drop or manual deploys. They skip review and the next push overwrites them.

## Content and design rules

- **Never invent facts.** No made-up credits, films, festivals, awards, clients, stats or testimonials. If a value is missing, leave a visible `TODO: <what is needed>` placeholder and list it in `GAPS.md` (create it if it does not exist).
- **Brand tokens are locked.** Use the values below exactly. Never approximate a color or swap a font silently. If you need a token that is not listed, stop and ask.
- **Real photos and stills only.** No stock or AI-generated imagery. Where a still is missing, leave a labeled placeholder.
- **No em-dashes** in copy or code comments.
- **Quality floor:** works at 360px wide, visible keyboard focus, WCAG AA contrast, respects `prefers-reduced-motion`, Lighthouse performance 95+ on mobile. New images go in as optimized files, not base64.
- **Contact form** uses Netlify Forms. Keep `data-netlify="true"`, the form `name`, and the honeypot field; the AJAX submit swaps in an inline confirmation.

## What's here

- `index.html`: home page (hero, About, Films, Team, Contact form). About 1 MB because several images are inlined as base64 (palm silhouettes, filmmaker figure, V watermark, BTS photo). Moving those to files would help page speed.
- `contact.html`: standalone contact page. Not linked from the homepage nav (the homepage has its own form), but reachable by URL, so keep it styled in sync.
- `social-launch/`: launch carousel images. Wordmark, favicon, portrait and still images sit in the root.
- `_headers` (security headers) and `_redirects` (hides `CLAUDE.md`; add any new non-web file there).

One file per page, no build step. All CSS and JS inline.

## Design system (light studio redesign, 2026-07)

- **Light studio palette.** Do not reintroduce dark backgrounds.
  - `--paper: #f2eadc` warm cream background
  - `--ink: #171009` near-black warm brown type
  - `--red: #A8221C` brick-crimson accent (ident-sampled `#881918` is kept only as the `.hero-ident` fallback background)
  - `--paper-deep: #0d0805` reserved for the fixed "An El Valle Ventures Company" strip
- **Hero:** screen one is a full-bleed video ident (`.hero-ident`, `hero-logocard.mp4` with `hero-logocard.jpg` as poster). Below it, the `.hero` header carries only the meta line (Independent Studio, Est. 2019, Los Angeles and Atlanta). The older giant "EL VALLE / STUDIOS" wordmark and coastal photo band (`.hero-photo`, `hero-coast.jpg`) are no longer in the markup; their CSS is still in the file.
- **Type:** Fraunces (serif italic accents), Archivo (sans), Archivo Black (display caps), JetBrains Mono (labels), Allura (cursive V).
- **Texture:** fine ink-noise paper grain via `body::before` (multiply, 5%).
- **Palm and filmmaker art:** black-ink PNGs placed directly on cream with a slight sepia filter (no `invert()`).
- Red emphasis in display caps uses `<em>` (not italic). Spanish flourishes use `.es` (Fraunces italic, red).

## Local preview (Daniel's Mac)

launch.json entry `el-valle` serves `/tmp/el-valle/` on port 4324. Edit here, then copy changed files to `/tmp/el-valle/` (the macOS sandbox blocks serving from ~/Desktop).

## Outstanding

- Existing site copy still uses `&mdash;` in places (for example the hero meta line and the BTS caption). Replace them when you touch those lines.
- `brownie-still.jpg` and `conspiracy-still.jpg` are in the repo but not used on the homepage.
