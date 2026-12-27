# Blueprint: Adding Letters from God & Custom Landing / Utility Pages

---

## 1. Adding a New "Letter from God" (`/letters-from-god/`)

1. Save the full-resolution Letter artwork to `public/media/letters/letter-<NN>.png` (or `.jpg`).
2. Open `src/pages/letters-from-god.astro` and append a new object to the `letters` array:
   ```ts
   {
     num: '06',
     title: 'Letter Title',
     subtitle: 'One warm sentence describing the heart of this letter.',
     image: '/media/letters/letter-06.png',
     downloadName: 'BibleTrek-Letter-06-Letter-Title.png',
   },
   ```
3. Update the `/ 05` counter string in `src/pages/letters-from-god.astro` to `String(letters.length).padStart(2, '0')` (or the new total).
4. Run `npm run build && python3 migration/audit_build.py` and push to `main`.

---

## 2. Creating a New Custom Landing or Utility Page (`src/pages/<slug>.astro`)

Use a dedicated `.astro` page (instead of a Markdown entry) whenever building a custom interactive landing page (like `/about-us/`, `/start/`, or a seasonal VBS / Christmas campaign hub):

1. Create `src/pages/<slug>.astro` wrapping content in `<BaseLayout>`:
   ```astro
   ---
   import BaseLayout from '../layouts/BaseLayout.astro';
   ---

   <BaseLayout
     title="Page Title | Bible Trek"
     description="135–158 char SEO meta description."
     ogImage="/media/YYYY/MM/share-image.png"
     canonicalPath="/<slug>/"
   >
     <section class="bt-page-hero">
       <div class="bt-container">
         <div class="bt-breadcrumb">
           <a href="/">Home</a> <span>/</span> <span>Page Title</span>
         </div>
         <span class="bt-badge bt-badge-gold" style="margin-bottom:8px;">Kicker</span>
         <h1>Page Heading</h1>
         <p>Short warm intro paragraph.</p>
       </div>
     </section>

     <section class="bt-section">
       <div class="bt-container">
         <!-- Use .bt-card, .bt-grid-2/3/4, .bt-btn-primary, .bt-btn-outline -->
       </div>
     </section>
   </BaseLayout>
   ```
2. If a Markdown file with the same slug exists under `src/content/entries/pages/`, add `'<slug>'` to `dedicatedSlugs` in `src/pages/[slug].astro` so Astro doesn't generate a duplicate route.
3. **Design & UX Checklist for Custom Pages:**
   * Keep the mountain backdrop breathing through `.bt-section` (use solid `#ffffff` or translucent `rgba(255,255,255,0.92)` cards).
   * Always use `object-fit: contain` on illustrations/artwork with baked-in text or faces (never crop!).
   * Ensure WCAG AA/AAA contrast on every dark banner (`#ffffff` / `#fbf6ef` / `#ffd57e`) and light card (`#2b1d0e` / `#3b220c`).
   * Run `npm run build && python3 migration/audit_build.py` and push to `main`.
