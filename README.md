<div align="center">

# Poster Studio

### One photo in. Every poster style out — at finish level.

Upload an image and get it back as scene-first, halftone, marquee, split, fluted-glass, brutalist, subject-in-letters and sports-micrographics posters. Photographic, textured, thumbnail-readable. Big word top and/or bottom, never center. Colors come from the photo.

![Static](https://img.shields.io/badge/Static-No_build_step-111111?style=for-the-badge)
![HTML CSS JS](https://img.shields.io/badge/HTML_·_CSS_·_JS-E34F26?style=for-the-badge)
![13 styles](https://img.shields.io/badge/13_poster_styles-111111?style=for-the-badge)
![Master prompt](https://img.shields.io/badge/Master_prompt_included-111111?style=for-the-badge)

<table>
<tr>
<td width="25%"><img src="samples/dec25-25-jump-frog.webp" width="100%" alt="JUMP subject in letters"/></td>
<td width="25%"><img src="samples/dec25-20-fluted-glass.webp" width="100%" alt="Fluted glass dragonfruit"/></td>
<td width="25%"><img src="samples/dec25-24-brutalist.webp" width="100%" alt="Brutalist owl"/></td>
<td width="25%"><img src="samples/dec25-26-sports.webp" width="100%" alt="Sports micrographics sprint"/></td>
</tr>
<tr align="center"><td><b>Subject in Letters</b></td><td><b>Fluted Glass</b></td><td><b>Brutalist</b></td><td><b>Sports Micrographics</b></td></tr>
</table>

**Open `index.html` — no build, no install. Or run the master prompt and make your own.**

</div>

---

## Styles
| # | Style | Idea |
|---|---|---|
| 01 | Scene-First | Photo fills frame, subject layered in front of huge title |
| 02 | Text Outside Frame | Type breaks out of the image border |
| 03 | Halftone | Print dots, grain, misregistration |
| 05 | Focus-Blur | Real camera depth only, natural color, no glow/nodes |
| 06 | Marquee | Seamless identity ticker, doubled track, translateX -50% |
| 07 | Split | Two halves, one subject crossing the seam |
| 08 | Minecraft Background | Subject photoreal untouched, background voxel (opt-in only) |
| 09 | Geometry Symbol Postcard | Abstract geometry symbol, 4×6 postcard, bottom section only |
| 10 | §20 Fluted Glass | Reeded-glass rib refraction over photo only, type razor sharp |
| 11 | §24 Brutalist Type-Weight | B/W harsh photo, loud color field, huge stacked type, barcode/spec boxes, grain |
| 12 | §25 Subject in Letters ("jump style") | Fat halftone letters, glass subject inside/over letters, specimen repeat below — liked a lot |
| 13 | §26 Sports Micrographics | Motion-blur background, sharp athlete, giant number, spec tables/barcodes |
Dormant-Awake was tested, judged poor, and deleted — kept in gallery history only, not a style.
## Samples
`samples/` + `assets/`: AI-generated posters (dragonfruit §20, owl §24, JUMP frog §25, sprint §26, margherita set). Personal photos excluded.
## How to use
Open `index.html` (static, no build) for library/gallery/brief builder, or run `docs/master-prompt-20-25.md` with an image model for §20/§25 at the same level. QC: thumbnail-readable subject, sharp type, texture/detail, no toy/flat-CSS look.
## Status
Built Dec 2026. License: see `LICENSE-NOTE.md`.
## Privacy / safety
No credentials, emails, personal photos, account data, or databases are included. Sample media is AI-generated or placeholder. Verify rights before using third-party characters, brands, music, or photos.

## Source code
`index.html` is the complete static source (HTML/CSS/JS in one file, no build step) — open it directly. Style recipes in `docs/styles.md`, §20/§25 master prompt in `docs/master-prompt-20-25.md`, samples in `samples/` + `assets/`.

## File map — what each file is

| Path | What it is |
|---|---|
| `index.html` | The complete app: HTML/CSS/JS in one file. Code provided, runnable as-is — open in any browser, no build or install. |
| `docs/master-prompt-20-25.md` | Reproducible master prompt for the §20 fluted-glass and §25 subject-in-letters styles. |
| `docs/styles.md` | Short index of every poster style and its recipe. |
| `samples/` | Finished sample posters, one per headline style. |
| `assets/` | Source and sample images the gallery uses. |
| `LICENSE-NOTE.md` | License / usage note. |
| `.gitignore` | Keeps local databases, env files, and build output out of git. |
