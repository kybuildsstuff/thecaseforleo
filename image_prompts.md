# Lander Image Prompts — "Cheesy AI" Edition

**Aesthetic direction:** these images should look *deliberately, hilariously AI-generated*. Hyperreal. Over-cinematic. Skin a little too smooth. Lighting too perfect for the mundane subject. The kind of image a LinkedIn productivity guru would post unironically — but we know exactly what we're doing.

The joke: Mama Metzger Quarterly hired a "creative director" who only knows how to use AI. Everything is overproduced. The contrast between the editorial-polished body copy and the absurd AI imagery IS the comedy.

**All slots are 4:3 aspect ratio.** Output dimensions: 1600×1200 px (or any 4:3 multiple).

---

## Slots already filled (do not regenerate)

- **Hero** → `images/hero.jpg` (you in bed, sleep mask + beanie + smile — the candid is doing all the work)
- **Reason 2** → `images/reason2_mom.jpg` (you + mom, Christmas market)
- **Reason 3** → `images/reason3_partner.jpg` (you + business partner in car)
- **Reason 7** → `images/reason7_quiet.jpg` (close-up contemplative face)

---

## Character anchor

For any prompt featuring Leo, build a Higgsfield character first using:
- Primary: `images/reason7_quiet.jpg`
- Secondary: `images/hero.jpg`
- Fallback: `images/reason3_partner.jpg`

---

## Slot 1 — REASON 1: "I'm Not On Instagram"

**Position in lander:** Top of Reason 1 section (first reason in the listicle).

**Comedy beat:** Hyperreal cinematic portrait of a man dramatically realizing he has zero Instagram posts. Treat a non-event like it's a Christopher Nolan scene.

**Higgsfield Soul prompt:**
```
Hyperreal cinematic AI-generated stock photo, deliberately overproduced. A young man, mid-twenties, light brown hair, blue eyes, looking down at his iPhone with an exaggerated expression of dramatic concern, as if he has just received life-altering news. The phone screen — clearly visible to camera — shows an empty Instagram profile with "0 posts" and a generic gray placeholder grid. Lighting: a single hero spotlight from above, godrays through some unseen window, dust particles suspended in the air. Background: an out-of-focus modern apartment, painfully tasteful. Skin: too smooth, slightly waxy, that unmistakable AI sheen. Color grading: heavy teal-and-orange, blockbuster movie poster aesthetic. Composition: dead-center, symmetrical, "this is a Big Moment" energy. Aspect ratio: 4:3.
```

---

## Slot 2 — REASON 4: "Same Restaurant Every Night"

**Position in lander:** Top of Reason 4 section.

**Comedy beat:** A steakhouse scene shot like a perfume commercial. Leo gazing pensively into middle distance over a steak. The wine glass is suspiciously well-lit. Everything is too cinematic for what is, fundamentally, a man eating dinner alone.

**Higgsfield Soul prompt:**
```
Hyperreal AI-generated cinematic photograph, deliberately overproduced restaurant ad aesthetic. A young man (mid-twenties, light brown hair, blue eyes, charcoal button-down, wearing the expression of someone in a Lexus commercial) sits alone at a corner table in an opulent, almost theatrically lit steakhouse. In front of him: a perfectly seared ribeye on white china, a glass of red wine catching impossibly clean light, a single candle flickering in soft focus. The whole scene is bathed in golden hour light despite being indoors at night. Background: dark wood paneling, racks of wine bottles, two gorgeous out-of-focus diners laughing in the distance. He is gazing meaningfully off-camera as if remembering a dead grandfather. Color grading: warm amber, cinematic teal shadows, a single hero rim-light on his face. Skin: that smoothed AI quality. Composition: steady-cam slow-zoom feel. Aspect ratio: 4:3.
```

---

## Slot 3 — REASON 5: "I'm German"

**Position in lander:** Top of Reason 5 section.

**Comedy beat:** A profile portrait so over-the-top serious it loops back into funny. Like the AI was asked to render "the most German man imaginable" and it took the brief too literally. Editorial lighting, faintly intense gaze, possibly a watch visible.

**Higgsfield Soul prompt:**
```
Hyperreal AI-generated editorial portrait, deliberately overproduced fashion magazine aesthetic. A young man, mid-twenties, light brown hair, sharp jawline, blue eyes, wearing a perfectly tailored black turtleneck, photographed in a Berlin gallery interior. Pose: slightly turned to three-quarter profile, looking directly into the camera with absolute, unblinking seriousness — as if he is about to deliver bad news in a thriller. A single chunky silver-faced wristwatch visible on his wrist, the time clearly readable as exactly 8:00 (he is exactly on time). Lighting: a single softbox at 45 degrees, dramatic shadow on the opposite cheek, every pore lit. Background: cool concrete-gray wall, slightly out of focus, with the faintest hint of a German flag in negative space. Skin: smooth, faintly waxy, AI-cinematic. Color grading: cool desaturated tones, almost black-and-white but not quite. Mood: too serious for the subject, intentionally bordering on absurd. Aspect ratio: 4:3.
```

---

## Slot 4 — REASON 6: "Specific Standards"

**Position in lander:** Top of Reason 6 section.

**Comedy beat:** A productivity-bro Instagram desk flat-lay, but cranked to 11. Every object suspiciously, geometrically aligned. Lighting from a ring light. The image SCREAMS "I have a podcast about morning routines."

**Higgsfield Soul prompt:**
```
Hyperreal AI-generated top-down flat-lay photograph, deliberately overproduced "5am productivity Instagram" aesthetic. Pale oak wood desk, perfectly clean. Centered with mathematical precision: one black hardcover Moleskine notebook (closed), one matte black fountain pen placed *exactly* parallel on top of the notebook with millimeter-perfect spacing, one off-white ceramic mug of black coffee (steam visible, clearly added in post), one small leather coaster underneath the mug aligned to the millimeter. Off to one side: a pair of designer reading glasses, also placed too perfectly. Lighting: ring-light bounce, every object too evenly lit, no real shadow. Color palette: warm wood, deep matte black, cream, faint amber from the mug. Skin/object texture: that unmistakable AI smoothness — the wood grain looks slightly too consistent, the coffee surface is too still. Composition: dead overhead, perfect grid alignment. Mood: someone is selling a course about this desk. Aspect ratio: 4:3.
```

---

## Generation order (recommended)

1. Build Leo character anchor in Higgsfield first using `images/reason7_quiet.jpg`.
2. Generate **Slot 4 (Reason 6 — desk)** first. No character, fastest win, sets the cheesy-AI tone.
3. Generate **Slot 3 (Reason 5 — German portrait)** next — character-focused, the joke depends most on hyperreal lighting.
4. Generate **Slot 2 (Reason 4 — steakhouse)** — most complex composition.
5. Generate **Slot 1 (Reason 1 — Instagram dramatic moment)** last. Phone screen text rendering is the riskiest part. May need 3-4 generations. If text won't render cleanly, you can composite a real screenshot afterward — but for this version, AI text imperfections actually *help* the joke.

## After generation

Save each as `images/reason1.jpg`, `images/reason4.jpg`, `images/reason5.jpg`, `images/reason6.jpg`. Then in `lander.html`, replace each placeholder div with:

```html
<div class="reason-image"><img src="images/reasonX.jpg" alt="..." /></div>
```

(The 4:3 box is already locked via CSS — no aspect math needed.)
