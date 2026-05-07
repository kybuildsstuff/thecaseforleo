# READ ME FIRST — Lander Deploy Package

Hi Kai. This is a one-page personal landing site (a satirical "magazine article" called *Mama Metzger Quarterly*). It is the destination of a private DM funnel. Total deploy time: ~30 minutes if everything below is squared away first.

---

## 1. What's in this folder

```
deploy_package/
├── README.md          ← you are here
├── lander.html        ← the entire site (single self-contained HTML file)
├── image_prompts.md   ← prompts for the 4 AI images that still need generating
└── images/
    ├── hero.jpg
    ├── reason2_mom.jpg
    ├── reason3_partner.jpg
    └── reason7_quiet.jpg
```

That's it. No build step, no framework, no dependencies. Just a static site.

---

## 2. What's READY vs. what's OPEN

### ✅ READY
- All copy is final and approved
- 4 of 8 image slots are filled with real photos (hero + reasons 2, 3, 7)
- Layout, fonts, mobile responsive — done
- All CSS inline, no external assets except Google Fonts (Poppins + Caveat)

### 🟡 OPEN — must be handled before going live

1. **Instagram handle.** The string `@leo_handle` appears in 3 places in `lander.html`. Find/replace with the real handle. Same for the `https://instagram.com/leo_handle` URLs (also 3 spots, all in the final CTA section).
   - Quick check: `grep -c "leo_handle" lander.html` — should return `0` after you swap.

2. **4 missing images.** Reasons 1, 4, 5, 6 currently show placeholder gradient boxes with notes inside them. The AI prompts to generate these are in `image_prompts.md` — they're written for **Higgsfield Soul** (deliberately cheesy/hyperreal AI aesthetic, that's the joke, do not "fix" the cheese).
   - Once generated, save each as `images/reason1.jpg`, `images/reason4.jpg`, `images/reason5.jpg`, `images/reason6.jpg`.
   - Then in `lander.html`, find each placeholder div (search for `class="reason-image placeholder r1"`, `r4`, `r5`, `r6`) and replace it with:
     ```html
     <div class="reason-image"><img src="images/reasonX.jpg" alt="..." /></div>
     ```
   - All slots are locked to 4:3 aspect ratio via CSS — output the AI images at 4:3 (1600×1200 or any 4:3 multiple) so they fit cleanly.

3. **Domain.** Pick one and point it at the deployment. Recommended order:
   - `mamametzgerquarterly.com` (primary, the URL is the joke)
   - `mamasaidso.com` (short fallback / redirect)
   - `thecaseforleo.com` (editorial register, also fine)

---

## 3. Deploy (recommended path: Vercel)

The site is plain static HTML + 1 folder of images. Any static host works. Vercel is fastest and free.

### Option A — Vercel (recommended)
```bash
# from inside this deploy_package/ folder:
npx vercel --prod
```
First run will ask you to log in and pick a project name. Done. You'll get a `*.vercel.app` URL immediately. Then add the custom domain in the Vercel dashboard → Settings → Domains.

### Option B — Netlify (drag-and-drop)
1. Go to https://app.netlify.com/drop
2. Drag this entire `deploy_package/` folder into the drop zone
3. You get a live URL in ~10 seconds. Add custom domain in Site Settings → Domain Management.

### Option C — Cloudflare Pages / GitHub Pages / S3
Any of these work too. Just upload the folder contents at the root.

### Local preview (before deploy)
Just open `lander.html` directly in a browser, or:
```bash
cd deploy_package
python3 -m http.server 8000
# then open http://localhost:8000/lander.html
```

---

## 4. File-by-file overview

### `lander.html`
- Single self-contained file. All CSS is inline in the `<style>` block at the top.
- Two Google Fonts loaded via CDN: **Poppins** (body, headlines) and **Caveat** (mom's red-pen notes, handwritten accents).
- No JavaScript. No build process. No external dependencies beyond the fonts.

### `images/`
- All photos used by the lander, referenced via relative paths (`images/hero.jpg`, etc).
- Photos are JPEGs from iPhone camera roll. EXIF orientation is preserved — modern browsers will auto-rotate correctly. If anything looks sideways after deploy, run `sips --rotate 0` on the file or re-export from Photos app.

### `image_prompts.md`
- Higgsfield Soul prompts for the 4 missing reason images. Each one specifies position in the page, character anchor (use `images/reason7_quiet.jpg` for any prompt featuring the subject's face), comedy beat, and full prompt text.
- Output dimensions: 4:3 (1600×1200 recommended).

---

## 5. Pre-launch checklist

Before you mark this done, verify:

- [ ] `grep -c "leo_handle" lander.html` returns `0`
- [ ] All 7 reason image slots show real images (no remaining gradient placeholders)
- [ ] `<a href="https://instagram.com/...">` links go to the right account
- [ ] Site loads on mobile (test at 375px width — should be no horizontal scroll)
- [ ] Headline reads: *"7 Reasons Why Girls In 2026 Are Fighting For A Date With Leo"*
- [ ] Drop cap "E" renders cleanly on the first paragraph (not a layout glitch)
- [ ] Final CTA section shows: *Sunday · 9:00am — Lion's Head walk-up*
- [ ] Domain points to the deployment, https/SSL active

---

## 6. Notes / FAQ

**Q: Why does the Mama Metzger thing look weird? Should I clean it up?**
A: Don't. It's a joke. The whole frame is "this article was edited by his mother." The handwritten margin notes in red are intentional. The "issue 1 of 1" tag is intentional. The footer says "all opinions are hers" — that's intentional.

**Q: The AI images in `image_prompts.md` look intentionally cheesy. Bug?**
A: Feature. The aesthetic direction is "deliberately overproduced AI / looks so unrealistic it's funny." Do not prompt for "natural" or "photorealistic" — that defeats the joke. If a generation comes back too clean, regenerate with more cinematic-cliché language.

**Q: Is there analytics / tracking?**
A: Not by default. If needed, add a single `<script>` block in the `<head>` of `lander.html` (Plausible, Fathom, GA4, etc.) — your call.

**Q: Indexing?**
A: This is a private/personal funnel. Add `<meta name="robots" content="noindex, nofollow" />` in the `<head>` if you want it hidden from search engines.

---

Anything weird, ping Leo directly. Should be a fast deploy.
