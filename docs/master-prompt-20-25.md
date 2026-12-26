# Poster Master Prompt — §20 Fluted Glass + §25 Subject Inside Letters

For another Muse / AI, cold. Ethan Wu, 2026-12-25.
Goal: reproduce the finish level of these two approved samples, not a summary, not a toy.

Reference samples (look at them before generating, side-by-side QC at the end):
- §20: `~/workspace/your_files/poster-samples-dec25/20-fluted-glass-dragonfruit.webp` — 1408×1760, 4:5
- §25: `~/workspace/your_files/poster-samples-dec25/25-subject-in-letters-jump-frog.webp` — 1280×1920, 2:3

Sources:
- §20 @charles.unemployed reel DhQo62AxUX4. Ethan 2026-12-23: "New poster type for future"
- §25 @kaleel.lawrence reel DhUVb8rDflV. Ethan 2026-12-24 verbatim: "New style I like also learn this, but makes you learn it to the very finish level. Don't try to make something like a toy to save token. It's really trying to learn it. I want almost exactly the same level like the texture the details the set up."
- Ethan verdict 2026-12-25 on §25 JUMP frog sample: "what is thsi style i liek it a lot" — §25 is liked a lot, approved direction. Trigger words: "jump style" / "subject in letters".
- §20 verdict: sample executed, no explicit like/dislike yet. Known flaw in sample: top-left microtext slightly rib-distorted. Do NOT copy that flaw — microtext must be razor sharp.

Label key used everywhere:
- [OBSERVED] = seen in reel / sample / transcript.
- [INFERRED] = recipe value worked out to reproduce it. Tune within range, do not treat as measured fact.
- [ETHAN] = Ethan's own rule/verdict.

---

## 0. Shared finish bar (both styles) [ETHAN]

1. Photographic subject, real material detail: seeds, pulp moisture, glass refraction, skin/eye catchlight, condensation. Flat vector / CSS shapes / clip-art = fail.
2. Right idea + rough finish = fail. Study texture, light, layering, type sharpness before generating.
3. Colors come from the subject photo. Never default palette, never purple/blue AI gradient, never neon unless subject is neon.
4. Huge type is allowed ONLY here (poster title). Microtext is tiny, sharp, real words. No fake stats, no gibberish microtext, no random CJK decoration.
5. Big word top and/or bottom, not floating center with nothing around it [ETHAN, Poster Studio rule].
6. One hero subject. No collage, no extra props, no sparkle badges, no pill labels, no watermark, no border frame unless specified.
7. Generate, inspect at full size AND thumbnail, critique hook/finish/grasp separately, redo weak output. Do not ship first draft if type is warped, subject is plastic, or texture is smooth-airbrushed.
8. If using an uploaded photo: keep subject identity, pose, and real colors; rebuild only background/grade/type/effect around it. Do not replace subject with a lookalike.

Canvas defaults [INFERRED]:
- §20: 4:5 vertical, 1408×1760 or 1200×1500 minimum. Print feel, matte.
- §25: 2:3 vertical, 1280×1920 or 1200×1800 minimum.
- Export PNG/WebP, sRGB, no compression mush on type edges.

Color extraction method (both) [OBSERVED principle, INFERRED values]:
1. Sample subject: dominant saturated hue, darkest shadow hue, lightest highlight hue.
2. Background = darkest sampled hue, lightness dropped 25-45 points, saturation kept or +10. §20 sample: deep teal field behind magenta fruit. §25 sample: near-black green behind mint/emerald.
3. Title color = lightest or most saturated sampled hue, lifted for contrast. §20 title white. §25 letters mint-green gradient, darker at bottom.
4. Clean-color rule (§23): reduce complement first before raising saturation. Teal field: reduce red/orange mud. Green letters: reduce magenta/red mud, then support cyan+yellow. Skin/fruit flesh protected from hue shift.
5. Exactly one saturated hero + one deep field + white/cream type. A third competing hue = fail.

Microtext system (both) [OBSERVED]:
- Sans, uppercase, letterspaced 0.18-0.35em, weight 300-500, size 1.0-1.6% of poster height [INFERRED].
- Real content only: origin fact, Latin/scientific name, series name, number. 3 lines max per block.
- Corners/edges only. Never center, never paragraph, never explanation.
- Razor sharp, on top of all effects. If microtext is distorted, blurred, or gibberish, regenerate/recomposite type layer separately.

Layer order rule (critical, both):
```
background field
→ subject photo / subject cutout
→ effect layer (fluted ribs §20 / halftone §25)  [photo/letters only]
→ shadows / glow
→ title type
→ microtext + number
```
Type and microtext are ALWAYS last, ALWAYS sharp, NEVER under the effect.

---

## 1. §20 FLUTED / REEDED GLASS POSTER

### 1.1 What it is [OBSERVED]
Reeded shower-door glass over a photo. Each vertical rib is a tiny lens: image breaks into vertical strips, edges step/wobble at rib boundaries, subject still instantly recognizable. Text sits on top of the glass, stays sharp. Reel steps verbatim in order: crop subject fills most of poster → grade background deeper teal → big thin serif title bottom → tiny text + number in corners → glass effect over photo, not over text.
Variants in reel: grapefruit, sunflower, poppy, jellyfish — one saturated subject on deep flat field, same system.

### 1.2 Composition ratios [OBSERVED sample + INFERRED ranges]
Canvas 4:5. Coordinate system: x = % width from left, y = % height from top.
- Subject: 65-85% of frame width, 55-75% of frame height. Sample dragonfruit: ~78% width, center x≈62% (right of center), center y≈48%, right edge cropped by frame, top spikes reach y≈12%.
- Crop touches 1-2 edges (right + near top in sample). Never subject floating small in middle with margin all around.
- Negative field: left 25-35% mostly empty deep color, ribs visible there — this empty ribbed field is part of the design, do not fill it.
- Title block: bottom, y≈86-97%, full width with 4-6% side margins. Sample "DRAGONFRUIT" spans x≈5-96%.
- Latin/micro line above title: y≈83-85%, left-aligned x≈5%.
- Fact block top-left: x≈4-28%, y≈3-9%, 3 lines max.
- Number top-right: x≈88-96%, y≈2-9%. Sample "01".
- Horizon/surface line (optional, sample has subtle dark surface under fruit y≈90%): keep faint, behind title, do not draw a table edge across type.

### 1.3 Subject + crop
- Single subject, cut in half / close crop preferred (fruit half, flower head, jellyfish bell) so interior texture shows [OBSERVED].
- Interior detail must survive ribs: seeds, pulp cells, petal veins, tentacle translucency. If subject is smooth/featureless, ribs have nothing to refract — pick another crop.
- Lighting: directional, glossy highlights on wet/glossy surface, deep shadow side. Flat even lighting = toy.
- Subject saturation high against deep field: magenta vs teal, yellow vs deep green/blue, orange vs deep teal. Complementary tension is the hook.

### 1.4 Typography [OBSERVED + INFERRED]
- Title: thin high-contrast serif (Didot/Bodoni character: hairline horizontals, thick verticals, bracketed serifs). Weight light/regular, never bold, never sans, never script.
- Size: cap height 9-13% of poster height. Sample ≈11%. One line, full width. If title word is long (10+ letters), condense tracking, do not shrink below 8% — stack or shorten word instead.
- Tracking: 0.02-0.08em. Sample near 0.01-0.03em, letters almost touching, elegant not spaced-out.
- Color: white / warm white #F5F2EA-ish [INFERRED]. No outline, no shadow, no gradient.
- Baseline margin: 3-5% from bottom edge.
- Number: same thin serif, cap height 5-7% poster height, white, "01" format.
- Microtext: sans uppercase, 1.2-1.6% height, tracking 0.25-0.4em, line-height 1.3-1.5, white 85-100% opacity.
  - Top-left fact: real 3-line fact. Sample: "A CACTUS FRUIT / NATIVE TO CENTRAL / AMERICA".
  - Above title: Latin/scientific or origin. Sample: "HYLOCEREUS UNDATUS". Must be correct spelling. If unsure, use plain origin ("CENTRAL AMERICA") — never invent Latin.

### 1.5 Fluted rib effect — exact recipe [OBSERVED effect, INFERRED values]
This is the whole style. Get this wrong = fail.
- Rib direction: perfectly vertical, full height, continuous across subject + background. No horizontal ribs, no diagonal, no wavy glass.
- Rib count: 35-70 ribs across width. Sample ≈44 ribs at 1408px → rib width ≈32px ≈2.3% of width. Working range rib width 1.8-3.2% of canvas width (22-38px at 1200px).
- Each rib: bright highlight line 1-3px at one edge (sample: left edge of each rib, near-white, opacity 50-85%), dark groove 2-5px at opposite edge (opacity 25-45% black/teal-dark), center slightly lighter than field.
- Refraction/displacement: image content inside each rib shifted horizontally, offset varies across rib width like a lens: maximum shift at rib edges, near zero at rib center, OR step offset ±3-10px per rib alternating. Visible result: subject contour steps sideways at every rib boundary, seeds/petals sliced into vertical strips, straight edges become staircase. Sample: fruit outline and seed pattern clearly stepped, still readable.
- Slight blur inside strips: 0.5-1.5px, more at rib edges. Center of each rib sharper. Overall subject must NOT go soft — if you cannot see seed/petal detail, displacement/blur too strong.
- Rib highlights continuous top to bottom, uninterrupted by subject. Highlight over bright subject areas weaker, over dark field stronger [OBSERVED sample].
- NO displacement, blur, or rib lines over title, number, microtext. Type layer composited after glass.
- Grain: 3-5% fine monochrome grain over photo/field only, under type. Matte print feel, not digital gloss.

Implementation routes, best first:
1. Image model prompt (copy-paste block §1.8) + inspect. Most models understand "fluted reeded glass, vertical rib refraction" if described physically.
2. Compositing (Photoshop/Figma/canvas/WebGL): duplicate photo, displacement map = vertical gradient repeated per rib (black→white→black across each rib), displace horizontally 6-14px, overlay rib highlight/groove stripes at low opacity, mask effect to photo area, type on top.
3. FAIL route: CSS repeating-linear-gradient stripes over a flat photo with no displacement. Stripes without refraction = toy, Ethan will catch it.

### 1.6 Color grade [OBSERVED + INFERRED]
- Background field: deepen sampled hue, lightness -15 to -30, saturation +10-20. Sample teal approx #06333B to #0A4A52 gradient, darker at edges/bottom [INFERRED from sample].
- Subject: saturation +5-15, contrast +10-20, highlights kept glossy white, blacks deep but detail retained.
- Vignette: subtle, corners -10-20% brightness. No spotlight circle.
- White balance: cool field, warm subject. That temperature split is the depth.

### 1.7 Negative prompt / toy failures §20
No: horizontal ribs, frosted blur hiding subject, stripes only without refraction, rib lines over text, warped title letters, bold sans title, gradient background, neon glow, cartoon fruit, clip-art, plastic 3D render look, extra fruits/props, leaves decoration, border frame, watermark, gibberish microtext, fake Latin, centered small subject, drop shadow on title.
Fail signs: subject unrecognizable at thumbnail; ribs invisible at arm's length; title soft; microtext distorted (sample flaw, do better); field flat pure black with no color story.

### 1.8 Copy-paste generation prompt §20
Replace bracketed parts. Keep physical description, do not shorten.
```
Finish-level editorial poster, vertical 4:5, photorealistic. One [SUBJECT, e.g. halved dragonfruit with magenta skin, white pulp, black seeds] cropped huge, filling 75% of frame width, right of center, right edge cropped by frame, interior texture in sharp detail, glossy directional light, wet highlights, deep shadow side. Background is a deep [FIELD COLOR sampled from subject, e.g. teal] flat field, darker at edges, left third mostly empty. The entire photo — subject and background — is seen through fluted reeded glass: 40-50 perfectly vertical ribs full height, each rib a tiny lens, image sliced into vertical strips, subject contour stepping sideways at every rib boundary, thin bright highlight line on each rib edge and dark groove beside it, slight blur at rib edges, subject still instantly recognizable, seed/petal detail visible inside strips. Typography sits ON TOP of the glass, completely sharp, no ribs over text: bottom full-width title "[TITLE]" in thin high-contrast Didot-style serif, white, cap height 11% of poster, tight tracking, baseline near bottom edge; above title left, tiny letterspaced sans uppercase "[LATIN OR ORIGIN]"; top-left tiny letterspaced sans uppercase 3-line fact "[FACT LINE 1 / LINE 2 / LINE 3]"; top-right thin serif number "01". Fine matte print grain over photo only. Museum poster, cinematic, no cartoon, no gradient, no extra props, no watermark, correct spelling on all text.
```
Negative:
```
horizontal ribs, frosted glass blur, stripes without refraction, distorted text, warped letters, bold font, sans-serif title, cartoon, illustration, plastic render, neon, gradient background, gibberish text, watermark, border, extra objects
```

### 1.9 QC checklist §20 — all must pass
- [ ] Thumbnail test: subject named in 1 second.
- [ ] Ribs visible at arm's length, vertical, continuous, refracting content (contour steps), not just overlay stripes.
- [ ] Title/number/microtext razor sharp at 100% zoom, zero rib lines crossing type.
- [ ] Title thin serif, bottom, 9-13% height, correct spelling.
- [ ] Subject 65-85% width, touches/crops 1-2 edges, left field breathing room kept.
- [ ] Field deep sampled color, not pure black, not gradient rainbow.
- [ ] Microtext real, correct, 3 lines max, corners only.
- [ ] Grain matte, subject detail (seeds/veins) still visible inside ribs.
- [ ] Side-by-side vs dragonfruit sample: same calm, same contrast, same type elegance. If yours looks busier or cheaper, redo.

---

## 2. §25 SUBJECT INSIDE LETTERS + REPEAT UNDERNEATH

### 2.1 What it is [OBSERVED]
Plain small subject → poster where title is huge fat rounded letters filling top ~55-65%, subject enlarged and placed INSIDE/over the letterforms (limbs/antennae/legs crossing letter edges), same subject repeated underneath smaller as outline/glass specimen, halftone dots fading away from subject and denser at bottom, soft shadows behind letters, colors taken from photo. Reel steps: subject way bigger → title huge fat rounded font → colors from photo → subject inside letters + again underneath → halftone fade + letter shadows. Variants blue/orange/purple/yellow/pink/red, same system, glass-bug subjects.
Ethan verdict on JUMP frog sample: liked a lot. This is a proven winner style. Do not dilute it.
Difference vs scene-first (§7): §7 subject in FRONT of huge title. §25 subject INSIDE letterforms + duplicate specimen underneath + halftone fade. Different styles, do not merge.

### 2.2 Composition ratios [OBSERVED sample + INFERRED ranges]
Canvas 2:3. x = % width, y = % height.
- Micro number top-center: y≈3-5%, sample "NO. 18".
- Title block: y≈8-74%, x≈7-93%. Two stacked lines, 2 letters per line for 4-letter word. Sample JU / MP. Title block height 55-65% of poster.
- Main subject: centered over title block, width 45-65% frame, height 35-50%. Sample frog x≈12-82%, y≈18-62%, diagonal body, head upper-right, legs spread to letter edges. Subject overlaps BOTH title lines.
- Specimen repeat: below title, center x=50%, y≈78-92%, width 22-32%. Sample outline frog ≈28% width.
- Series microtext bottom-center: y≈95-97%, sample "OBJECT SERIES / STAINED GLASS".
- Halftone field: strongest bottom corners/edges, fading up toward subject. Bottom band y≈82-100% densest dots.
- Margins: title letters never touch frame edge; 6-10% side margin of dark field frames the block. Dark field visible all around = depth.

Word choice [INFERRED, critical]:
- 3-5 letters, one word, verb/noun tied to subject action: JUMP (frog), GLOW (beetle), SWIM, FLY, BLOOM, HUNT. 4 letters ideal → 2+2 stack.
- Letters with counters (O, P, A, D) and open shapes (U, J, C) give subject limbs places to cross/enter. All-straight letters (E, F, H, I) read flatter — avoid word made only of those.
- Never two words, never sentence, never title at bottom only. Title IS the stage.

### 2.3 Typography — fat rounded letters [OBSERVED + INFERRED]
- Font character: ultra-bold rounded display, inflated/balloon terminals, uniform stroke, rounded corners radius ≈15-25% of stroke width, no serifs, no sharp corners. Think Cooper Black pushed fatter / rounded grotesque black weight.
- Stroke width: 16-22% of letter height. Counters small but open (P counter in sample clearly readable).
- Letter height per line: 26-32% of poster height. Line-height 0.78-0.88, lines overlap/touch slightly, no visible gap band between JU and MP in sample.
- Tracking: -0.02 to +0.02em, letters in a line touch or nearly touch, block reads as one mass.
- Letter fill: NOT flat. Vertical gradient sampled from subject: light mint top → saturated emerald mid → deep green bottom [OBSERVED sample]. Plus halftone dot texture inside letters (see 2.5), plus soft inner highlight top edge (rim light 2-6px, white/mint, opacity 40-70%) giving inflated gel/glass volume.
- Letter edge: crisp silhouette with slight bevel/highlight, drop shadow behind (2.6). No outline stroke, no chrome, no 3D extrusion depth >2% — inflated front face, not extruded block letters.
- Known sample deviation: JUMP letters more inflated 3D jelly than reel's flatter halftone print. Ethan liked sample a lot anyway. Target = sample level or slightly flatter: gel volume yes, balloon-toy no. If letters look like pool floaties / candy, reduce inflation, increase halftone print texture.

### 2.4 Subject inside letters — exact placement [OBSERVED + INFERRED]
- Subject material: glass/translucent/glossy preferred (glass frog, glass beetle) — translucency lets letter color show through body, fusing subject+type. Opaque subject works if glossy/wet with strong rim light; matte flat subject fails.
- Subject detail: photoreal macro — eye catchlight + iris texture, toe pads, veins, condensation droplets, internal refraction, specular streaks. Sample frog eye gold/brown, body emerald glass with blue/yellow refraction flecks. Plastic toy animal = instant fail [ETHAN].
- Pose: diagonal, dynamic, limbs spread wide reaching letter edges. At least 3-4 contact/crossing points where limb crosses a letter boundary or counter: sample front foot on U, back foot on M, toes over P counter, hand on J stem. Subject must interact with letters, not paste on top center.
- Layering trick: most of subject over letters, but 1-2 small parts (toe, antenna, wing tip) tucked BEHIND a letter edge or into a counter for inside-the-letters depth [INFERRED from reel "inside the letters"]. If every part is simply on top, it reads as sticker.
- Subject scale vs letters: subject body covers center junction of 4 letters, head/tail/legs break letter silhouettes. Letters still readable at thumbnail despite overlap — if word unreadable, subject too big / wrong pose.
- Cutout edge: feather 1-2px, no white halo, rim light matching letter highlight direction (top light). Contact shadow where limbs touch letters: soft dark blur 8-20px, opacity 25-40%, offset down 4-10px.
- Color fusion: subject hue family = letter hue family (emerald frog on mint/emerald letters). One accent only (gold eye). Subject in clashing hue = fail.

### 2.5 Halftone system [OBSERVED + INFERRED]
Two halftone layers, both required:
1. Inside letters: fine dot screen over letter fill, dot diameter 2-5px at 1280px wide, spacing 5-9px, 45° grid, dots darker than fill, opacity 25-45%. Visible at 100% zoom, texture at thumbnail. Sample letters clearly dotted, denser toward letter bottoms/edges.
2. Background fade: dots in dark field, diameter growing 1px near subject → 4-7px at bottom corners, spacing 8-14px, color = letter hue darkened, opacity 60% bottom → 5-10% near title top. Fade away from subject [OBSERVED reel step], denser bottom band. Sample bottom corners strong dot field, top corners near clean black-green.
- Halftone must be print-like regular grid, not noise, not bokeh, not stars/sparkles. Irregular dots = AI mush, redo.
- Grain over all: 2-4% fine grain unifying letters+subject+field, under microtext.

### 2.6 Light, shadow, background [OBSERVED + INFERRED]
- Background: near-black version of subject hue. Sample approx #02120B center → #000000 corners [INFERRED]. Radial glow behind title block: subject hue at 8-15% opacity, center behind subject, falling to black at edges. No gradient rainbow, no spotlight cone.
- Letter drop shadow: blur 18-40px at 1280px, opacity 35-55% black, offset y +10-24px, x 0-8px. Letters float above field.
- Subject shadow on letters: smaller, tighter (2.4). Two shadow scales = depth. One flat shadow for everything = sticker fail.
- Top rim light consistent: letter top edges, subject back/eye, specimen outline all lit from above.

### 2.7 Specimen repeat underneath [OBSERVED + INFERRED]
- Same subject, smaller, centered below title, width 22-32%, symmetrical front/top view if main pose is diagonal (sample: main frog diagonal side view, specimen top-down symmetrical).
- Treatment: outline/glass wireframe — thin luminous contour lines 1-3px, translucent fill 5-15% subject hue, internal vein/structure lines visible, toe/antenna detail kept. Like scientific specimen / stained-glass diagram.
- Faint ground glow/reflection under specimen: horizontal soft ellipse, subject hue 10-20% opacity.
- Specimen is quiet: no fill saturation competing with main subject, no shadow drama. If specimen reads as second hero, too big/too bright.
- Never skip specimen. Title+subject without repeat underneath is §7, not §25.

### 2.8 Microtext [OBSERVED]
- Top-center: "NO. 18" format — number can change per series, format fixed. Sans uppercase, tracking 0.3-0.45em, size 1.0-1.3% height, white 80-95%.
- Bottom-center: "OBJECT SERIES / STAINED GLASS" format — series + material. Adapt material truthfully: STAINED GLASS / GLASS SPECIMEN / MACRO STUDY. Tracking 0.25-0.4em, size 1.0-1.3% height.
- No other text. No fact block, no Latin, no corner labels — §25 microtext is center-axis only, unlike §20 corners. Do not mix systems.

### 2.9 Negative prompt / toy failures §25
No: flat vector letters, thin font, serif font, subject sticker pasted on top with white halo, plastic toy animal, cartoon frog/beetle, clay render, balloon letters with specular candy shine, chrome letters, extruded 3D block type, missing specimen repeat, specimen same size as hero, halftone missing, random noise dots, sparkles, bokeh, rainbow gradient, busy background scene, extra animals, gibberish microtext, word unreadable, letters touching frame edge.
Fail signs [ETHAN]: "toy" — smooth airbrush, no macro detail, letters like inflatable pool toy, subject like figurine product shot on type. Fix: more halftone print texture, more subject micro-detail (droplets/veins/eye), reduce letter gloss, deepen shadows.

### 2.10 Copy-paste generation prompt §25
Replace bracketed parts. Keep physical description, do not shorten.
```
Finish-level editorial poster, vertical 2:3, photorealistic macro, dark stage. Background near-black [HUE, e.g. deep green], faint radial glow of same hue behind center, black corners. Huge title word "[WORD, 4 letters]" stacked two letters over two letters, filling top 60% of poster, ultra-bold fat rounded display letters, inflated gel volume, stroke very thick, rounded terminals, letters touching, line spacing tight, letter fill vertical gradient light [LIGHT HUE] at top to saturated [MID HUE] to deep [DARK HUE] at bottom, fine halftone dot screen texture inside letters, soft white rim highlight on letter top edges, deep soft drop shadow behind letters. One photorealistic translucent glass [SUBJECT, e.g. emerald tree frog] enlarged over the center of the letters, diagonal dynamic pose, limbs spread wide crossing letter edges and counters, toe pads gripping letterforms, one foot tucked into a letter counter, macro detail: [eye catchlight and iris texture, condensation droplets, veins, internal glass refraction, specular streaks], subject color same hue family as letters, contact shadows where limbs touch letters, letters still readable. Below the title, same [SUBJECT] repeated smaller, centered, symmetrical top view, thin luminous outline glass specimen with internal structure lines, translucent, quiet, faint glow beneath. Halftone dot field in background fading away from subject, dots larger and denser at bottom corners, sparse at top. Tiny letterspaced sans uppercase microtext top-center "NO. 18" and bottom-center "OBJECT SERIES / STAINED GLASS", sharp white. Fine print grain. Museum poster, cinematic top light, no cartoon, no toy, no plastic, no extra animals, no watermark, correct spelling.
```
Negative:
```
cartoon, toy figurine, plastic, clay render, flat vector letters, thin font, serif, balloon candy letters, chrome, sticker cutout, white halo, missing specimen, sparkles, bokeh, rainbow gradient, busy background, gibberish text, watermark, extra animals
```

### 2.11 QC checklist §25 — all must pass
- [ ] Word readable at thumbnail despite subject overlap.
- [ ] Letters fat rounded, gradient + halftone inside, rim highlight, drop shadow — not flat, not candy balloon.
- [ ] Subject photoreal macro glass/gloss detail, eye alive, droplets/veins visible at 100%.
- [ ] 3+ limb/letter crossing points, at least one part inside counter/behind edge.
- [ ] Specimen repeat underneath, outline/glass, smaller, quiet, centered.
- [ ] Halftone fade: dense bottom, sparse top, regular print grid both layers.
- [ ] Colors from subject, one hue family + one small accent, background near-black hue.
- [ ] Microtext center-axis only, sharp, correct: NO. __ top, OBJECT SERIES / __ bottom.
- [ ] Toy test: squint — if it could be a kids' sticker/pool toy, redo with more texture/detail, less gloss.
- [ ] Side-by-side vs JUMP frog sample: same darkness, same letter mass, same subject fusion. Ethan liked that level a lot — match or beat, never simplify to save effort [ETHAN].

---

## 3. Which style when

- §20 Fluted glass: calm, elegant, editorial. Fruit, flower, jellyfish, product, architecture detail, any subject with interior texture + saturated color vs deep field. Title thin serif bottom, fact corners.
- §25 Subject in letters: loud, playful-premium, collectible series. Animal/insect/object with action word, glass/glossy material. Title is stage, specimen underneath.
- Uploaded photo, Ethan says "fluted / reeded / glass poster" → §20. "jump style / subject in letters / inside letters" → §25. All-styles Poster Studio batch → do both, do not merge systems (no ribs on §25, no specimen on §20, microtext systems stay separate).
- Big word rule both: §20 bottom, §25 top block. Never center-floating title with empty top+bottom.

## 4. Delivery format

Deliver: image file + one line naming style/section + honest flaw if any (e.g. microtext distortion, letter too inflated, coordinates invented). Ethan judges finish himself; do not claim "perfect". If QC checklist fails, redo before delivering — right idea, rough finish is a fail [ETHAN 2026-12-19].
