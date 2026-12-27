# Blueprint: Publishing an Object Lesson or Sunday School Game

* **Object Lesson path:** `src/content/entries/object-lessons/<slug>.md` (`type: "object-lesson"`, `categories: ["object-lesson"]`) → auto-updates `/object-lessons/`, Homepage `/`, Pagefind, Sitemap.
* **Sunday School Game path:** `src/content/entries/games/<slug>.md` (`type: "game"`, `categories: ["game"]`) → auto-updates `/games/`, Homepage `/`, Pagefind, Sitemap.

---

## 1. Exact Frontmatter Schema
```yaml
---
id: 0
title: "Lesson or Game Title"
slug: "item-slug"
type: "object-lesson" # or "game"
wp_kind: "post"
path: "/item-slug/"
seo_title: "Title: Topic Bible Object Lesson for Kids (Verse) | Bible Trek"
seo_description: "Teach kids about [topic] ([Scripture]) in 5 minutes using [everyday object]! Free step-by-step Sunday school & family devotional object lesson."
excerpt: "Short 140–160 char plain-text summary for hub cards."
image: "/media/YYYY/MM/cover-image.png"
date: "2026-12-27T10:00:00"
modified: "2026-12-27T10:00:00"
series_slug: ""
series_name: ""
seq_index: 999
bilingual: false
drive_urls: []
categories: ["object-lesson"] # or ["game"]
---
```

---

## 2. Exact Body Blueprint (Flush-Left HTML)
```html
<div class="bt-cf-wrap">
<div class="bt-cf-hero">
<div class="bt-cf-pillrow"><span class="bt-cf-pill">5-Minute Bible Object Lesson • All Ages</span></div>
<h1 class="bt-cf-h1">Title Here</h1>
<p class="bt-cf-obj"><strong>Objective:</strong> Clear one-sentence biblical takeaway kids will remember.</p>
<div class="bt-cf-meta">
<span class="bt-cf-mpill">🎯 <strong>Focus:</strong> Core Theme</span>
<span class="bt-cf-mpill">⏱️ <strong>Duration:</strong> 5–10 Minutes</span>
<span class="bt-cf-mpill">👥 <strong>Group:</strong> Small or Large Class</span>
</div>
</div>

<div class="bt-cf-verse">
<div class="bt-cf-vlbl">📜 Key Memory Verse &amp; Scripture Truth</div>
<p class="bt-cf-vq">“Exact Scripture verse here.” — Reference</p>
<p class="bt-cf-vnote">Short warm connection between the demonstration/game and God’s Word.</p>
</div>

<div class="bt-cf-grid2">
<div class="bt-cf-card-in">
<h3 class="bt-cf-h3">📦 What You Will Need</h3>
<div class="bt-supply-chips">
<span class="bt-supply-chip">Everyday prop 1</span>
<span class="bt-supply-chip">Everyday prop 2</span>
</div>
</div>
<div class="bt-cf-card-in">
<h3 class="bt-cf-h3">🛠️ Quick Setup</h3>
<p class="bt-cf-p">Simple 2-minute prep instructions before class begins.</p>
</div>
</div>

<div class="bt-cf-card">
<h2 class="bt-cf-h2">🎬 Step-by-Step Demonstration / How to Play</h2>
<div class="bt-cf-steps">
<div class="bt-cf-step">
<div class="bt-cf-snum">1</div>
<h4 class="bt-cf-sh4">Hook the Kids</h4>
<p class="bt-cf-sp">Preserve the family’s warm conversational voice (“Begin by saying...”).</p>
</div>
<div class="bt-cf-step">
<div class="bt-cf-snum">2</div>
<h4 class="bt-cf-sh4">The Visual Moment / Main Round</h4>
<p class="bt-cf-sp">Exact demonstration or gameplay rules.</p>
</div>
<div class="bt-cf-step">
<div class="bt-cf-snum">3</div>
<h4 class="bt-cf-sh4">Scripture Application</h4>
<p class="bt-cf-sp">Connect what the kids saw/played directly to Jesus and daily life.</p>
</div>
</div>
</div>

<div class="bt-cf-callout">
<div class="bt-cf-qtitle">🙏 Closing Takeaway &amp; Prayer</div>
<p class="bt-cf-p">“Dear God, help us remember... Amen.”</p>
</div>

<div class="bt-cf-rel">
<div style="flex:1 1 320px;">
<div class="bt-cf-relkicker">Want the Full 60-Minute Lesson?</div>
<div class="bt-cf-reltitle">Related Workshop Title</div>
<div class="bt-cf-reldesc">Explore the full Sunday school workshop with slides, crafts, and Teacher’s Guides.</div>
</div>
<div class="bt-cf-relbtnwrap"><a class="bt-cf-relbtn" href="/related-workshop-slug/">Explore Workshop →</a></div>
</div>
</div>
```
