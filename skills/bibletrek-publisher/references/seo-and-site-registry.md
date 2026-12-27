# Reference: SEO Formulas & `bibletrek4kids.com` Cloudflare Workers Site Registry

Always check this registry for exact paths, series slugs, SEO metadata formulas, and infrastructure details on `bibletrek4kids.com`.

---

## 1. Infrastructure & Deployment Registry
* **Live Domain:** `https://bibletrek4kids.com`
* **Cloudflare Staging URL:** `https://bibletrek4kids.jerome-rajan1987.workers.dev`
* **GitHub Repository:** `https://github.com/datasherlock/bibletrek4kids.com` (`main` branch auto-deploys via Cloudflare Workers Builds)
* **Local Workspace:** `/home/ubuntu/.gemini/antigravity/scratch/bibletrek-web`
* **Cloudflare Worker Name:** `bibletrek4kids` (build: `npm run build`, deploy: `npx wrangler deploy`)
* **Cloudflare D1 Database:** `bibletrek-db` (`9fa2e7b0-2fe9-49c9-8aca-426858cbc370`, APAC) — stores `comments`, `reactions`, and `/about-us/` contact messages
* **Google Analytics 4 (GA4):** `G-KWG548H8T6` (Property `475202322`, active on `bibletrek4kids.com` production only)
* **Non-Technical Visual CMS:** Pages CMS (`https://app.pagescms.org`, configured via `.pages.yml`)
* **Search:** Pagefind static search index (`dist/pagefind/`, rebuilt automatically by `npm run build`)

---

## 2. SEO Metadata Formulas (Required in YAML Frontmatter on 100% of Entries)

Teachers and Christian parents rarely search internal lesson titles alone (e.g., `"Puffed Up"` or `"The Big Reveal"`). Always engineer `seo_title`, `seo_description`, and `excerpt` around real search intent:

| Content Type | `seo_title` Formula (`50–60 chars`) | `seo_description` & `excerpt` Formula (`135–158 chars`) |
| :--- | :--- | :--- |
| **Workshop** | `[Topic/Bible Story] ([Verse]): Free Kids Bible Lesson & Craft \| Bible Trek` | `Teach kids [core truth] ([Scripture]) with this free 60-min Sunday school workshop for ages 4–15—includes Teacher's Guides, slides, games & printables.` *(mention English & Hindi if bilingual!)* |
| **Series Hub** | `[Series Name] — Free Kids Sunday School Curriculum Series \| Bible Trek` | `Explore our free [Series Name] Bible workshop series for kids (ages 4–15), complete with interactive stories, slide decks, memory verse games & printable crafts.` |
| **Craftivity** | `[Craft Name] ([Verse]) Free Printable Bible Craft for Kids \| Bible Trek` | `Download our free [Craft Name] printable Bible craft ([Scripture]) for kids ages 4–12—with step-by-step instructions, supplies list & discussion prompts.` |
| **Object Lesson** | `[Title]: [Topic] Bible Object Lesson for Kids ([Verse]) \| Bible Trek` | `Teach kids about [topic] ([Scripture]) in 5 minutes using [everyday object]! Free step-by-step Sunday school & family devotional object lesson.` |
| **Game** | `[Title]: [Zero-Prep / Team] Sunday School Bible Game \| Bible Trek` | `Play [Title]—a fun, high-energy Sunday school Bible game teaching kids [lesson truth] ([Scripture]), with easy rules and discussion takeaways.` |

---

## 3. Core Hub & Dedicated Pages Registry

| Page Role | Source File | Live URL | Notes |
| :--- | :--- | :--- | :--- |
| **Homepage** | `src/pages/index.astro` | `/` | Multi-layer native `<ParallaxHero />`, Quick Paths, auto-updating Series Grid, Bilingual Banner, Latest Craftivities/Object Lessons/Games. **100% evergreen—no counts!** |
| **Workshops Library** | `src/pages/workshops.astro` | `/workshops/` | Auto-generated from `src/content/entries/series/*.md` in `SERIES_ORDER`. |
| **Craftivity Hub** | `src/pages/craftivity.astro` | `/craftivity/` | Auto-generated from `src/content/entries/craftivities/*.md`. |
| **Object Lessons Hub** | `src/pages/object-lessons.astro` | `/object-lessons/` | Auto-generated from `src/content/entries/object-lessons/*.md`. |
| **Games Hub** | `src/pages/games.astro` | `/games/` | Auto-generated from `src/content/entries/games/*.md`. |
| **Hindi & English Hub** | `src/pages/hindi-bible-crafts-for-kids.astro` | `/hindi-bible-crafts-for-kids/` | Auto-generated from all entries with `bilingual: true`. |
| **Instagram Link-in-Bio Hub** | `src/pages/start.astro` | `/start/` | Mobile-first social landing page for `@bibletrek`. |
| **Letters from God** | `src/pages/letters-from-god.astro` | `/letters-from-god/` | Interactive 5+ letter devotional deck + downloadable prints. |
| **About Us** | `src/pages/about-us.astro` | `/about-us/` | Family story (Jerome, Sandra & Katie) + D1 contact form (`/api/contact/`). |

---

## 4. Existing Workshop Series Slugs (`series_slug`)

| Series Title | `series_slug` | Live URL |
| :--- | :--- | :--- |
| **The Best Gift Ever** | `the-best-gift-ever` | `/the-best-gift-ever/` |
| **God – From A To Z** | `god-from-a-to-z` | `/god-from-a-to-z/` |
| **The New You** | `the-new-you` | `/the-new-you/` |
| **Fruit of the Spirit** | `the-fruit-of-the-spirit` | `/the-fruit-of-the-spirit/` |
| **The Genesis** | `the-genesis` | `/the-genesis/` |
| **Walking With God** | `walking-with-god` | `/walking-with-god/` |
| **Salvation** | `salvation` | `/salvation/` |
| **Giving** | `giving` | `/giving/` |
| **Thanksgiving** | `thanksgiving` | `/thanksgiving/` |

---

## 5. Redirects (`public/_redirects`)
All legacy WordPress category/tag archives, `/wp-content/uploads/*` → `/media/:splat`, and `/sitemap_index.xml` → `/sitemap-index.xml` are permanently redirected (`301`) in `public/_redirects`. If you ever rename a slug, ALWAYS add `/old-slug/ /new-slug/ 301` to `public/_redirects`.
