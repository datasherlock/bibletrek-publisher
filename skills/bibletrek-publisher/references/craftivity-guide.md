# Blueprint: Publishing a Printable Bible Craftivity

Target path: `src/content/entries/craftivities/<slug>.md`
Auto-updates: `/craftivity/`, Homepage `/`, `/hindi-bible-crafts-for-kids/` (if `bilingual: true`), Pagefind search, Sitemap.

---

## 1. Content Standards
* Expand every printable PDF into a complete **600–800-word Sunday School Craftivity Guide**.
* Include: Hero with metadata pills, Memory Verse box, Supplies + Google Drive Download Box, Teacher Story Intro, Numbered Step Cards (`.bt-cf-steps` / `.bt-cf-step`), Optional Kids Photo Gallery (`.bt-gallery`), Table-Talk Questions (`.bt-cf-qbox` / `.bt-cf-qitem`), and Related Workshop Banner (`.bt-cf-rel`).
* Save cover & sample craft photos to `public/media/YYYY/MM/` and flush-left all HTML tags (0 leading spaces).

---

## 2. Exact Frontmatter Schema
```yaml
---
id: 0
title: "Craftivity Title"
slug: "craftivity-slug"
type: "craftivity"
wp_kind: "post"
path: "/craftivity-slug/"
seo_title: "Craft Name (Verse) Free Printable Bible Craft for Kids | Bible Trek"
seo_description: "Download our free Craft Name printable Bible craft (Scripture) for kids ages 4–12—with step-by-step instructions, supplies list & discussion prompts."
excerpt: "Short 140–160 char plain-text summary for cards."
image: "/media/YYYY/MM/craft-cover.png"
date: "2026-12-27T10:00:00"
modified: "2026-12-27T10:00:00"
series_slug: ""
series_name: ""
seq_index: 999
bilingual: false
drive_urls: ["https://drive.google.com/..."]
categories: ["craftivity"]
---
```

---

## 3. Exact Craftivity Body Blueprint (Flush-Left HTML)
```html
<div class="bt-cf-wrap">
<div class="bt-cf-hero">
<div class="bt-cf-pillrow"><span class="bt-cf-pill">Free Printable Bible Craft • Ages 4–12</span></div>
<h1 class="bt-cf-h1">Craftivity Title</h1>
<p class="bt-cf-obj"><strong>Big Idea:</strong> One-sentence Bible truth kids take home with this craft.</p>
<div class="bt-cf-meta">
<span class="bt-cf-mpill">📖 <strong>Scripture:</strong> Book Ch:V</span>
<span class="bt-cf-mpill">⏱️ <strong>Time:</strong> 15–20 Minutes</span>
<span class="bt-cf-mpill">✂️ <strong>Prep:</strong> Print &amp; Cut</span>
</div>
</div>

<div class="bt-cf-verse">
<div class="bt-cf-vlbl">📜 Key Memory Verse &amp; Scripture Truth</div>
<p class="bt-cf-vq">“Exact memory verse here.” — Reference</p>
<p class="bt-cf-vnote">Short warm application note connecting the craft to the verse.</p>
</div>

<div class="bt-cf-dlbox">
<div>
<strong style="font-family:var(--bt-font-display);font-size:1.1rem;color:var(--bt-espresso);">📥 Free Printable Craft Template (PDF)</strong>
<p style="margin:4px 0 0;font-size:0.92rem;color:var(--bt-muted);">Print on standard A4/Letter paper or cardstock—free for churches and families.</p>
</div>
<a class="bt-cf-dlbtn" href="https://drive.google.com/..." target="_blank" rel="noopener">Download Free PDF ↗</a>
</div>

<div class="bt-cf-grid2">
<div class="bt-cf-card-in">
<h3 class="bt-cf-h3">📦 Supplies You’ll Need</h3>
<div class="bt-supply-chips">
<span class="bt-supply-chip">Printed craft template</span>
<span class="bt-supply-chip">Safety scissors</span>
<span class="bt-supply-chip">Glue stick</span>
<span class="bt-supply-chip">Crayons or markers</span>
</div>
</div>
<div class="bt-cf-card-in">
<h3 class="bt-cf-h3">💬 Teacher Story Intro</h3>
<p class="bt-cf-p">Warm 3–4 sentence intro Sandra/teachers can say aloud as kids gather around the craft table.</p>
</div>
</div>

<div class="bt-cf-card">
<h2 class="bt-cf-h2">✂️ Step-by-Step Craft Instructions</h2>
<div class="bt-cf-steps">
<div class="bt-cf-step">
<div class="bt-cf-snum">1</div>
<h4 class="bt-cf-sh4">Print &amp; Color</h4>
<p class="bt-cf-sp">Detailed step 1 instructions.</p>
</div>
<div class="bt-cf-step">
<div class="bt-cf-snum">2</div>
<h4 class="bt-cf-sh4">Cut &amp; Assemble</h4>
<p class="bt-cf-sp">Detailed step 2 instructions.</p>
</div>
<div class="bt-cf-step">
<div class="bt-cf-snum">3</div>
<h4 class="bt-cf-sh4">Share &amp; Pray</h4>
<p class="bt-cf-sp">Detailed step 3 instructions.</p>
</div>
</div>
</div>

<div class="bt-cf-qbox">
<div class="bt-cf-qtitle">🗣️ Table-Talk Discussion Questions</div>
<div class="bt-cf-qitem">1. Question for younger kids?</div>
<div class="bt-cf-qitem">2. Question applying the verse to home or school?</div>
<div class="bt-cf-qitem">3. Prayer prompt to close craft time?</div>
</div>

<div class="bt-cf-rel">
<div style="flex:1 1 320px;">
<div class="bt-cf-relkicker">Teach A Complete 60-Minute Sunday School Lesson</div>
<div class="bt-cf-reltitle">Related Workshop Title</div>
<div class="bt-cf-reldesc">Pair this craftivity with our full Bible workshop—complete with Teacher’s Guides, slides, and games.</div>
</div>
<div class="bt-cf-relbtnwrap"><a class="bt-cf-relbtn" href="/related-workshop-slug/">Explore Workshop →</a></div>
</div>
</div>
```
