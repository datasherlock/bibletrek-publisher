---
name: bibletrek-publisher
description: >-
  Official end-to-end publishing system for bibletrek4kids.com (Astro 5 + Cloudflare Workers + D1 + Markdown Content Collections). Transforms Google Drive folders, PDFs, docs, notes, and photos into mobile-first, SEO-optimized Markdown entries and pages using the Bible Trek outdoor-adventure design system. Use whenever creating, publishing, updating, or auditing a Bible Workshop, Workshop Series Hub, Printable Craftivity, Object Lesson, Sunday School Game, Letter from God, or Landing Page on bibletrek4kids.com.
---

# Bible Trek Publisher (`bibletrek4kids.com` — Astro + Cloudflare Workers)

This is the single authoritative publishing skill for **Bible Trek 4 Kids** (`https://bibletrek4kids.com`, GitHub repo `datasherlock/bibletrek4kids.com`, local workspace `/home/ubuntu/.gemini/antigravity/scratch/bibletrek-web`, deployed automatically via Cloudflare Workers Builds on every push to `main`).

Follow these rules on **every** publish or update across any agent, session, or machine to guarantee 100% consistent branding, high-contrast UX, uncropped artwork, SEO, and zero-error deploys.

---

## 1. Route by Content Type (Progressive Disclosure)

Before writing any file, read [references/seo-and-site-registry.md](./references/seo-and-site-registry.md) AND the matching category blueprint:

| Content Category | Read This Reference First | Target File Path | Auto-Updated Hubs (Zero Manual Sync!) |
| :--- | :--- | :--- | :--- |
| **New Bible Workshop** (Drive folder with Teacher's Guides, Slides, Craftivities, Activity Sheets) | [workshop-and-series.md](./references/workshop-and-series.md) | `src/content/entries/workshops/<slug>.md` | Parent Series Hub, `/workshops/`, `/hindi-bible-crafts-for-kids/` (if `bilingual: true`), Prev/Next pager, Pagefind search, Sitemap |
| **New Workshop Series Hub** (Launching a new multi-lesson Series) | [workshop-and-series.md](./references/workshop-and-series.md) | `src/content/entries/series/<slug>.md` + add slug to `SERIES_ORDER` (`src/lib/catalog.ts`), `trekItems` (`src/layouts/BaseLayout.astro`), and `.pages.yml` | Homepage `/`, `/workshops/`, `TREKS` header dropdown, Pagefind, Sitemap |
| **New Printable Craftivity** (PDF printable + photos/video) | [craftivity-guide.md](./references/craftivity-guide.md) | `src/content/entries/craftivities/<slug>.md` | `/craftivity/`, Homepage `/`, `/hindi-bible-crafts-for-kids/` (if `bilingual: true`), Pagefind, Sitemap |
| **New Object Lesson** (5-min prop demonstration) | [object-lesson-and-game.md](./references/object-lesson-and-game.md) | `src/content/entries/object-lessons/<slug>.md` | `/object-lessons/`, Homepage `/`, Pagefind, Sitemap |
| **New Sunday School Game** (Rules + objective + diagram) | [object-lesson-and-game.md](./references/object-lesson-and-game.md) | `src/content/entries/games/<slug>.md` | `/games/`, Homepage `/`, Pagefind, Sitemap |
| **New Letter from God** (Devotional artwork) | [pages-and-letters.md](./references/pages-and-letters.md) | `public/media/letters/<file>` + append entry to `src/pages/letters-from-god.astro` | `/letters-from-god/` interactive deck |
| **Custom Landing / Utility Page** (e.g., `/about-us/`, `/start/`, campaign page) | [pages-and-letters.md](./references/pages-and-letters.md) | `src/pages/<slug>.astro` (+ add slug to `dedicatedSlugs` in `src/pages/[slug].astro`) | Standalone route + Sitemap |

---

## 2. Six Non-Negotiable Golden Rules

### Rule 1: Evergreen Copy Everywhere (Never Hardcode Counts)
* Bible Trek continuously publishes new lessons. **NEVER** hardcode site totals like `"9 Series"`, `"77 Workshops"`, or `"16 Craftivities"` on hubs or landing pages. Use evergreen phrasing (*"Explore Our Bible Workshop Series"*, *"with new lessons added regularly"*).

### Rule 2: 100% Verbatim Content Fidelity
* **Workshops:** Preserve **100% verbatim text** from Sandra's source PDFs/Docs (`Teacher's Guide`, `Presentation Deck`, `Pick & Stick`, `Craftivity`, `Activity Sheet`). Never summarize or omit teacher scripts, verses, chits, or supplies—structure them cleanly into Trail Stops.
* **Craftivities:** Expand printables into complete **600–800-word Sunday School Craftivity Guides** (Memory Verse, Supplies + Drive Download Box, Story Intro, Numbered Step Cards, Gallery, Table-Talk Questions, Related Workshop Banner).
* **Object Lessons & Games:** Preserve the family's warm conversational voice (`"Begin by saying..."`) with clean Objective, Supplies, Setup/How to Play, Visual Illustration, and Scripture Application.

### Rule 3: Zero Leading Indentation in `.md` HTML Blocks
* Astro compiles `.md` files with CommonMark, which turns 4-space-indented lines into `<pre><code>` blocks!
* **ALWAYS flush-left every HTML tag line** inside `.md` bodies (0 leading spaces). Never indent HTML inside Markdown files.

### Rule 4: Bulletproof Contrast & Uncropped Artwork
* **Contrast:** Use ONLY our semantic classes in `src/styles/content-components.css` (`.bt-hero`, `.bt-cf-hero`, `.bt-switcher-banner`, `.bt-verse-banner`, `.bt-cf-rel` are dark surfaces with light text; `.bt-class-banner`, `.bt-goal-card`, `.bt-stop-card`, `.bt-verse-box`, `.bt-prayer-box`, `.bt-script-callout`, `.bt-download-card`, `.bt-cf-card` are light surfaces with dark text). **NEVER** add inline `style="color:..."` that contradicts the surface!
* **Zero Cropped Artwork:** Bible Trek covers and banners have text baked into the artwork. Always use `object-fit: contain` (never `object-fit: cover`) on any card, cover, gallery, or featured artwork.
* **Local Media Only:** Store all images under `public/media/YYYY/MM/<filename>` and reference them as `/media/YYYY/MM/<filename>`. Never hotlink external WordPress URLs. (PDFs & slide decks remain on Google Drive via `drive_urls`.)

### Rule 5: Complete SEO Frontmatter & Trailing-Slash URLs
Every `.md` entry MUST include complete YAML frontmatter:
* `slug`: concise, lowercase, keyword-focused (no spaces)
* `path`: `"/<slug>/"` (always leading & trailing slash)
* `seo_title`: `50–60 chars`, ending with `| Bible Trek`
* `seo_description`: `135–158 chars`, actionable summary mentioning free printables/ages (and English & Hindi if bilingual)
* `excerpt`: `140–165 chars` plain text
* `image`: `"/media/YYYY/MM/<cover>"` (with descriptive `alt` on every `<img>`)

### Rule 6: Local Build + Automated QA Before Every Push
Never push unverified content. Always run:
```bash
cd /home/ubuntu/.gemini/antigravity/scratch/bibletrek-web
npm run build && python3 migration/audit_build.py
```
Verify **0 missing routes, 0 missing title/desc/h1, 0 leftover `[fusion_*]`, 0 accidental `<pre><code>`, 0 broken local `/media/` images, Pagefind OK, Worker bundle OK** before pushing to `main`.

---

## 3. Official Bible Trek Brand Palette, Fonts & Local Icons

| Role | Hex | Usage |
| :--- | :--- | :--- |
| **Trek Forest Green** | `#427200` | Primary buttons, active tab gradient end, trail checkpoints, links |
| **Trail Lime Green** | `#86ba1f` | Beginners (4–6 yrs) accent, active tab gradient start, card hover borders |
| **Campfire Terracotta** | `#c45b19` | Primary (7–15 yrs) accent, eyebrows/kickers, Teacher Script callouts |
| **Timber Wood Brown** | `#6d3c00` | Signpost borders (`2px solid`), wooden trail framing |
| **Deep Espresso Bark** | `#3b220c` | Hero banner gradients, track switcher bar, dark headings (`#2b1d0e`) |
| **Warm Parchment Sand** | `#fbf6ef` / `#e7ccb6` | Card surfaces, step boxes, soft borders |
| **Sunshine Compass Gold** | `#f9a513` / `#ffd57e` | Memory verse left border, hero pill badges, active highlights |
| **Trek Sky Blue** | `#0284c7` / `#e0f2fe` | Closing prayer boxes, devotional accents |

* **Typography:** Header nav & brand: `'Gloria Hallelujah', 'KoHo', cursive`. Headings/Badges: `'KoHo', sans-serif`. Body copy: `'ABeeZee', sans-serif`. Homepage hero display: `'Raleway'` italic 800.
* **Local Brand Icons (`public/media/`):**
  * Hike Flag: `/media/2022/07/hike-flag-300x300.webp`
  * Bible Icon: `/media/2024/12/bible-icon.png`
  * Goal Target Icon: `/media/2024/12/blobid2.png`
  * Memory Verse Scroll: `/media/2024/12/blobid3.png`
  * Duration Clock: `/media/2024/12/blobid4.png`

---

## 4. Standard 5-Step Publishing Workflow

1. **Ingest Source Assets:**
   * Pull latest repo: `git -C /home/ubuntu/.gemini/antigravity/scratch/bibletrek-web pull --ff-only`.
   * If given a Google Drive folder/file URL, download PDFs/Docs via `gdrive` CLI and run `python3 scripts/extract_pdf_assets.py <pdf_or_dir> <output_dir>` to extract 100% verbatim text and PNG previews.
2. **Save Media Locally:**
   * Copy cover artwork and preview PNGs/WebPs into `public/media/YYYY/MM/` (keep each file well under 20 MB; prefer WebP/PNG).
3. **Author the Markdown Entry (or Page):**
   * Use the exact YAML frontmatter + semantic component structure from the matching file in `references/`.
   * Flush-left all HTML tags (0 leading indentation).
4. **Build & Run Automated QA Audit:**
   * Run `npm run build && python3 migration/audit_build.py`. Fix any reported issue until `ALL QA CHECKS PASSED!`.
5. **Commit, Push & Verify Live:**
   * `git add -A && git commit -m "Publish <type>: <title>" && git push origin main`
   * Cloudflare Workers Builds automatically builds and deploys in ~30–45 seconds.
   * Verify HTTP `200` on the live URL (`https://bibletrek4kids.com/<slug>/` or staging `workers.dev`) and return the live link + Pages CMS edit note to the user.
6. **Keep Skill Synced:**
   * Whenever you refine this skill, run `bash ~/.gemini/config/plugins/bibletrek/skills/bibletrek-publisher/scripts/sync_to_github.sh "Describe update"`.
