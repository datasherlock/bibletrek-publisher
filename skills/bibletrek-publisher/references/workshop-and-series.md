# Blueprint: Publishing a Bible Workshop or Workshop Series Hub

## 1. Publishing a New Bible Workshop (`src/content/entries/workshops/<slug>.md`)

### Step-by-Step
1. Extract 100% verbatim text & slide/printable PNG previews from the Google Drive folder using `scripts/extract_pdf_assets.py`.
2. Save cover artwork and preview images into `public/media/YYYY/MM/` (reference as `/media/YYYY/MM/<filename>`).
3. Create `src/content/entries/workshops/<slug>.md` with the exact YAML frontmatter and flush-left HTML structure below (0 leading spaces on every HTML line!).
4. Run `npm run build && python3 migration/audit_build.py` and push to `main`. The parent Series Hub, `/workshops/`, Prev/Next lesson pager, `/hindi-bible-crafts-for-kids/` (if `bilingual: true`), Pagefind search, and Sitemap all update **automatically**.

### Exact Frontmatter Schema
```yaml
---
id: 0
title: "Lesson Title"
slug: "lesson-slug"
type: "workshop"
wp_kind: "post"
path: "/lesson-slug/"
seo_title: "Topic (Verse): Free Kids Bible Lesson & Craft | Bible Trek"
seo_description: "Teach kids [core truth] ([Scripture]) with this free 60-min Sunday school workshop for ages 4–15—includes Teacher's Guides, slides, games & printables."
excerpt: "Short 140–160 char plain-text summary for series & hub cards."
image: "/media/YYYY/MM/cover-image.png"
date: "2026-12-27T10:00:00"
modified: "2026-12-27T10:00:00"
series_slug: "the-best-gift-ever"
series_name: "The Best Gift Ever"
seq_index: 3
bilingual: false
drive_urls: ["https://drive.google.com/..."]
categories: ["workshop"]
---
```

### Exact Workshop Body Blueprint (Flush-Left HTML, Uses Unified `content-components.css`)
```html
<div class="bt-workshop">
<div class="bt-hero">
<div class="bt-hero-inner">
<div>
<div class="bt-hero-badge"><img src="/media/2022/07/hike-flag-300x300.webp" alt="Bible Trek Hike Flag" width="20" height="20" /><span>Series Name • Lesson N</span></div>
<h1>Lesson Title</h1>
<p>One-sentence warm summary of what kids will discover in this 60-minute Bible workshop.</p>
<div class="bt-hero-stats">
<span class="bt-stat-chip"><img src="/media/2024/12/bible-icon.png" alt="Scripture" width="18" height="18" /><strong>Scripture:</strong> Book Ch:V</span>
<span class="bt-stat-chip"><img src="/media/2024/12/blobid4.png" alt="Duration" width="18" height="18" /><strong>Duration:</strong> 60 Mins</span>
<span class="bt-stat-chip"><strong>Ages:</strong> Beginners (4–6) &amp; Primary (7–15)</span>
</div>
</div>
<div class="bt-hero-cover">
<img src="/media/YYYY/MM/cover-image.png" alt="Lesson Title Cover" />
</div>
</div>
</div>

<div class="bt-goal-card">
<h2>Trailhead Compass: Lesson Goal &amp; Memory Verse</h2>
<div class="bt-goal-grid">
<div class="bt-goal-item">
<div class="bt-icon-circle"><img src="/media/2024/12/blobid2.png" alt="Goal" width="24" height="24" /></div>
<h3>What Kids Will Discover</h3>
<ol class="bt-goal-list">
<li><strong>Truth 1:</strong> Verbatim goal point.</li>
<li><strong>Truth 2:</strong> Verbatim goal point.</li>
</ol>
</div>
<div class="bt-goal-item">
<div class="bt-icon-circle"><img src="/media/2024/12/blobid3.png" alt="Memory Verse" width="24" height="24" /></div>
<h3>Memory Verse</h3>
<div class="bt-verse-box">
<div class="bt-verse-label">Key Scripture</div>
<p class="bt-verse-text">“Exact verse text here.” — Reference</p>
</div>
</div>
</div>
</div>

<div class="bt-flow-bar">
<span class="bt-flow-step">1. Worship (10m)</span>
<span class="bt-flow-step">2. Intro Activity (10m)</span>
<span class="bt-flow-step">3. Bible Story (15m)</span>
<span class="bt-flow-step">4. Memory Verse &amp; Game (10m)</span>
<span class="bt-flow-step">5. Craftivity (15m)</span>
</div>

<div class="bt-switcher-banner">
<strong>Choose Your Age Track Below:</strong> Switch seamlessly between <strong>Beginners (4–6 yrs)</strong> and <strong>Primary (7–15 yrs)</strong> Teacher’s Guides—every script, game, and printable is preserved verbatim!
</div>

<div class="bt-tabs">
<div class="bt-tab-bar" role="tablist">
<button type="button" class="bt-tab-btn" role="tab" aria-selected="true">Beginners Trail (4–6 Years)</button>
<button type="button" class="bt-tab-btn" role="tab" aria-selected="false">Primary Trail (7–15 Years)</button>
</div>

<div class="bt-tab-panel" role="tabpanel">
<div class="bt-class-banner">
<span class="bt-class-badge">Beginners Trail (4–6 Years)</span>
<span>Teacher’s Guide &amp; Printables (PDF)</span>
<a class="bt-pill-btn bt-pill-drive" href="https://drive.google.com/..." target="_blank" rel="noopener">📄 Download Beginners Guide PDF ↗</a>
</div>

<div class="bt-stop-card">
<div class="bt-stop-header">
<span class="bt-stop-badge">Trail Stop 1 • 10 Mins</span>
<h3>1. Worship &amp; Intro Activity</h3>
</div>
<div class="bt-supply-chips">
<span class="bt-supply-chip">Supply item 1</span>
<span class="bt-supply-chip">Supply item 2</span>
</div>
<div class="bt-script-callout">
<div class="bt-script-title">Teacher Script (Say Verbatim)</div>
<p>Exact teacher opening script...</p>
</div>
</div>

<div class="bt-stop-card">
<div class="bt-stop-header">
<span class="bt-stop-badge">Closing</span>
<h3>Takeaway Points &amp; Closing Prayer</h3>
</div>
<div class="bt-prayer-box">
<div class="bt-prayer-header">Closing Prayer</div>
<p class="bt-prayer-text">“Dear Jesus, thank You for... Amen.”</p>
</div>
</div>
</div>

<div class="bt-tab-panel" role="tabpanel" hidden>
<!-- Mirror the exact same Trail Stop structure for Primary (7–15 Years) -->
</div>
</div>

<div class="bt-download-card">
<div class="bt-dl-info">
<h5>📥 Complete Presentation Slide Deck &amp; Printables</h5>
<p>Download all slides, activity sheets, and craft templates from Google Drive.</p>
</div>
<a class="bt-dl-btn" href="https://drive.google.com/..." target="_blank" rel="noopener">Open Drive Pack ↗</a>
</div>
</div>
```

---

## 2. Launching a New Workshop Series Hub
1. Save the Series banner artwork to `public/media/YYYY/MM/<series-slug>-banner.png`.
2. Create `src/content/entries/series/<series-slug>.md`:
   ```yaml
   ---
   id: 0
   title: "New Series Title"
   slug: "new-series-slug"
   type: "series-hub"
   wp_kind: "page"
   path: "/new-series-slug/"
   seo_title: "New Series Title — Free Kids Sunday School Curriculum Series | Bible Trek"
   seo_description: "Explore our free New Series Title Bible workshop series for kids (ages 4–15), complete with interactive stories, slide decks, memory verse games & printable crafts."
   excerpt: "Short evergreen series summary (never hardcode lesson count!)."
   image: "/media/YYYY/MM/new-series-slug-banner.png"
   date: "2026-12-27T10:00:00"
   modified: "2026-12-27T10:00:00"
   series_slug: "new-series-slug"
   series_name: "New Series Title"
   seq_index: 999
   bilingual: false
   drive_urls: []
   categories: []
   ---
   ```
   *(Body can be empty—`src/pages/[slug].astro` automatically renders the Series Banner Card, "Start Lesson 1" CTA, and ordered Lesson Grid!)*
3. Register the new series in 3 places:
   * `SERIES_ORDER` in `src/lib/catalog.ts` (put new series at index 0 to feature it first)
   * `trekItems` in `src/layouts/BaseLayout.astro` (adds it to the `TREKS` header dropdown)
   * `series_slug` select options in `.pages.yml` (so Sandra sees it in Pages CMS)
4. Run `npm run build && python3 migration/audit_build.py` and push to `main`.
