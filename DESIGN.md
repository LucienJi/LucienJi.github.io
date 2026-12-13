# Personal site — Design Specification

> **2026-12 redesign — read this first.** Feedback on the original "Monograph" look was that it was too ornate and the colors were not professional enough. The redesign keeps all content and the site's structure, and changes the look:
>
> - **Color follows a 70 / 20 / 10 split** (palette "teal", §2): 70% white ground; 20% a deep slate-teal for the name, headings and the footer band, plus a pale teal-gray band behind the hero; 10% teal accent, **only** for things a reader should click or notice first (links, the primary button, the "now" status pill, the award tag, focus). The old warm paper + cobalt palette is retired.
> - **One typeface** (Inter) for everything (§3); a system monospace only for code. Newsreader and IBM Plex Mono are no longer loaded.
> - **Decorations removed:** `§01` section numbers, `§ …` eyebrows, `Fig. 01` captions, the drop cap, uppercase tracked mono labels, framed and shadowed paper cards (now plain rows with hairlines), the home full-bleed photo band and the sideways photo strip (now a grid), and the numbered folios on /research.
> - **Home (§7.1):** the hero is portrait + name + one-line role + the About paragraph + status + two buttons + contacts, on the pale band. The About section at the bottom of the home is gone (its paragraph moved up).
>
> Sections §2, §3 and §7.1 below describe the new system. Elsewhere, older text that mentions mono labels, `§` markers, `Fig.`/`Plate` grammar on the light pages, card shadows, cobalt or Newsreader is historical; the gallery (/photography: dark palette, matted prints, plate captions, photo-essays) keeps its structure and only takes the new colors and type.


> A personal homepage for a Robotics + Machine Learning PhD student that makes **research credibility** and **photography** shine *at once*, by treating the whole site as a single *monograph*: a single-author scholarly study **and** a single-photographer photo-book, bound under one editorial discipline.

This document is implementation-ready. Build it with **Astro 7 (static)**, deploy to **GitHub Pages**. Content lives in **Markdown/MDX content collections** plus one central **`src/data/site.ts`**. A non-designer updates the site by editing frontmatter and dropping files in folders.

---

## 0. How this spec was decided (base + grafts)

**Base direction: "Monograph."** It won first place on 2 of 3 jury scorecards and tied first on the third. It scores highest on the brief's non-negotiable axes — academic credibility, accessibility, implementability — and solves the central challenge *structurally* (one accent hands all color to photographs; the reading measure "breathes" from a tight column to full-bleed so the scientist and artist modes never compete).

The following jury-highlighted ideas are **grafted in** (each cited by ≥2 jurors) and fully resolved into this one system:

| Graft | From | Decision |
|---|---|---|
| Dark "Plate Section" mode for photography | Rubric | **Adopt.** `/photography` + lightbox always render on the warm-charcoal palette so prints glow on gallery walls. |
| Shared card-grammar primitive | Field & Frame | **Adopt.** One `Card` chassis (hairline frame + soft shadow + mono metadata strip) powers paper cards *and* photo plates. |
| Same mono-metadata grammar for papers AND photos | REFERENCE FRAME | **Adopt the principle only.** Venue/year and place/year/EXIF share one mono voice. |
| Photo-essay editorial spreads (not a uniform grid) | Plate & Proof | **Adopt.** Series = intro + aspect-respecting diptychs/clusters. |
| Dual hero CTAs ("Read the research" / "See the photographs") | Plate & Proof | **Adopt.** |
| Numbered plates ("Plate IV") + real Colophon footer | Rubric | **Adopt.** |
| Richer marginalia (plain-language one-liners, "editor's notes") | Rubric | **Adopt** in the left margin rail. |
| Honest "NOW — seeking 2026 internships" status line | REFERENCE FRAME | **Adopt** (real data only). |
| Copy-BibTeX button + "copied" toast | Field & Frame | **Adopt** on research. |
| Pure-white mat for any photo shown over warm paper | Rubric | **Adopt** (color fidelity). |
| "Two ways of seeing" bridge (figure + photo, identical frames) | Plate & Proof / Field & Frame | **Adopt** as one home module. |
| Full-bleed photographic section dividers | Plate & Proof | **Adopt** (sparingly). |
| Build-time EXIF auto-extraction with frontmatter fallback | REFERENCE FRAME / Field & Frame | **Adopt cautiously** (`exifr`, optional, never blocks build; `alt` always required). |

**Explicitly REJECTED (resolved contradictions):**

- **No reticles / bounding-boxes / EXIF telemetry drawn ON the photographs.** Juror 1 floated an AF-box hero delight; Jurors 2 & 3 warned it defaces the art and turns a fine photograph into a CV detection demo. **Decision: photographs are always shown as clean matted prints.** The "where perception research meets photography" idea is carried *instead* by the shared mono-metadata grammar, the shared card chassis, and the "Two ways of seeing" bridge.
- **No operator-console costume:** no boot sequence, no live clock, no scan-sweep, no crosshair cursor (REFERENCE FRAME). Adopt only its *honest-data principle*.
- **No second accent color.** One accent (Cobalt). Reject cinnabar/terracotta/teal as additional accents — photographs supply 100% of the site's warm color.
- **No typewriter effects, no aperture-animation toggle** (Field & Frame). The theme toggle is a quiet cross-fade.
- **Hero is research-led, not co-equal.** Research leads in reading order; photography is one explicit click away via the second CTA (hedges the "hobbyist" read flagged for co-equal heroes).

---

## 1. Design philosophy

1. **One body of work, one discipline.** Research and photography are two *sections of one monograph*, not two personalities. They are unified by (a) a single warm-neutral palette, (b) one mono-metadata voice (venue/year ≡ place/year/EXIF), and (c) one shared card chassis.
2. **The measure breathes.** Prose lives in a tight ~720px reading column; images break out to full-bleed. The page literally *widens for pictures and contracts for reading* — the change in measure is the cue that you've crossed from scientist to artist. This is the loudest "motion" on the site.
3. **Photographs supply the color.** The UI is warm paper + warm ink + exactly one Cobalt accent reserved for interaction. The accent can never out-shout an image.
4. **Mode-shift for the gallery.** The photography section flips to a warm-charcoal "plate section" so prints glow on dark gallery walls instead of fighting ivory chrome.
5. **Restraint is the flex.** Type-forward, content-first, instantly trusted by an ML/robotics audience. Speak their native visual language (mono `§01`, `Fig. 03`, venue tags) without gimmickry.
6. **Fast, accessible, maintainable by design.** Static Astro on GitHub Pages; WCAG AA; full keyboard nav; mobile-first; everything edits via content collections + one config file.

---

## 2. Color system

**The 70 / 20 / 10 rule.** Color is split by *area*, not by the number of colors:

| Share | Role | Tokens | Where |
|---|---|---|---|
| 70% | Dominant: sets the tone, lets content stand out | `--paper` | page ground |
| 20% | Secondary: gives the page structure | `--heading`, `--band`, `--footer-bg` | name, headings, section rules, hero band, footer band |
| 10% | Accent: says "look here / click here" | `--accent`, `--accent-soft` | links, primary button, status pill, award tag, focus ring |

Why it works: the eye goes first to the rarest color. **Keep the accent scarce.** A new element gets `--accent` only if it is clickable or is the one thing on its screen that matters most; everything else uses ink, muted, faint or heading. Photographs still supply all other color.

Implement as CSS custom properties in `src/styles/tokens.css`; switch by `:root` / `[data-theme="dark"]`. The dark palette is also the forced gallery palette for `/photography`.

### 2.1 Light (default, respects `prefers-color-scheme`)

| Token | Hex | Role | Contrast on `--paper` |
|---|---|---|---|
| `--paper` | `#FFFFFF` | page ground (70%) | — |
| `--band` | `#F1F5F4` | pale teal-gray band behind the hero (20%) | — |
| `--surface` | `#FFFFFF` | raised surfaces, mats | — |
| `--ink` | `#1E2526` | body text | 15.6:1 |
| `--heading` | `#1D3436` | name, headings, wordmark, section rules (20%) | 13.2:1 |
| `--muted` | `#4A5557` | secondary text | 7.7:1 |
| `--faint` | `#5C6869` | captions, dates, metadata | 5.8:1 (5.3:1 on `--band`) |
| `--line` | `#DFE6E5` | hairlines | — |
| `--accent` | `#0F766E` | teal: links, primary button, focus (10%) | 5.5:1 (5.0:1 on `--band`) |
| `--accent-press` | `#0B5D57` | hover / active | 7.7:1 |
| `--accent-soft` | `#E0F0ED` | tint behind the status pill and award tag | accent on it 4.7:1 |
| `--on-accent` | `#FFFFFF` | text on an `--accent` fill | 5.5:1 |
| `--footer-bg` | `#1D3436` | footer band | — |
| `--footer-ink` / `--footer-muted` | `#E4ECEB` / `#A3B5B3` | footer text | 11.0:1 / 6.2:1 on `--footer-bg` |

### 2.2 Dark (also the gallery palette)

| Token | Hex | Contrast on `--paper` |
|---|---|---|
| `--paper` | `#121817` (teal-tinted charcoal, not pure black) | — |
| `--band` / `--surface` | `#18201F` | — |
| `--ink` / `--heading` | `#E6ECEA` | 15.0:1 |
| `--muted` | `#A7B4B2` | 8.4:1 |
| `--faint` | `#8E9C9A` | 6.3:1 |
| `--line` | `#26302F` | — |
| `--accent` | `#5FB8AD` | 7.7:1 |
| `--accent-press` | `#86CDC4` | 9.9:1 |
| `--accent-soft` | `#173431` | accent on it 5.7:1 |
| `--on-accent` | `#121817` (dark text on the light-teal fill) | 7.7:1 |
| `--footer-bg` | `#0B100F` | — |
| `--mat` | `#0B100F` (near-black mat so prints glow) | — |

### 2.3 Contrast rule

All pairs above were checked on 2026-12-12 (WCAG relative luminance). **Any new pairing must be re-checked to AA (4.5:1 text, 3:1 large text / UI) before merge.**

---

## 3. Typography

**One family: Inter** (variable, self-hosted via `@fontsource-variable/inter`). A system monospace (`--font-mono`) is used only for code. Hierarchy comes from size and weight, never from a second display face, uppercase tracking or monospace labels.

```css
--font-sans: "Inter Variable", "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
--font-mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
```

### 3.1 Type scale (root 16px, body 17px)

| Role | Token / size | Weight | Color |
|---|---|---|---|
| Name in hero | `--fs-display` `clamp(2rem, 4.5vw, 2.75rem)` | 700, −0.02em | `--heading` |
| H1 (page title) | `--fs-h1` `clamp(1.875rem, 3.5vw, 2.5rem)` | 700, −0.02em | `--heading` |
| H2 (section, with a 2px `--heading` rule under it) | `--fs-h2` `1.375rem` | 700 | `--heading` |
| H3 (paper title, CV role) | `--fs-h3` `1.0625rem` | 600 | `--ink` |
| Body / prose | `--fs-body` `1.0625rem`, leading 1.65 | 400 | `--ink` |
| UI text, nav | `--fs-ui` `1rem` / `--fs-caption` `0.9375rem` | 400–600 | `--ink` / `--muted` |
| Authors, captions | `--fs-caption` `0.9375rem` | 400 | `--muted` |
| Meta (venue, dates, links) | `--fs-meta` `0.875rem` | 400–600 | `--faint` / `--heading` / `--accent` |

### 3.2 Measure & rhythm

- Prose capped at ~720px (`--measure-read`); lists and grids at 1080px (`--measure-wide`).
- Tabular figures in the CV date rail.
- No uppercase labels, no letter-spaced small caps.

---

## 4. Spacing & sizing scale

8px spatial unit, 4px half-step. Tokens (use everywhere; no magic numbers):

| Token | px | rem |
|---|---|---|
| `--space-1` | 4 | 0.25rem |
| `--space-2` | 8 | 0.5rem |
| `--space-3` | 12 | 0.75rem |
| `--space-4` | 16 | 1rem |
| `--space-6` | 24 | 1.5rem |
| `--space-8` | 32 | 2rem |
| `--space-12` | 48 | 3rem |
| `--space-16` | 64 | 4rem |
| `--space-24` | 96 | 6rem |
| `--space-32` | 128 | 8rem |

- **Section vertical rhythm:** `clamp(64px, 10vw, 128px)` (mobile 64 → desktop 96–128). Sections separated by a 1px `--line` hairline + a mono `§`-marker.
- **Card padding:** 24px desktop / 16px mobile.
- **Radius:** `--radius: 2px` (hairline-era restraint; near-square). Photo mats and buttons share it.
- **Hairline:** always `1px solid var(--line)`.

---

## 5. Layout & grid

### 5.1 Three container widths — the "breathing" device (core idea)

| Container | Max width | Used by |
|---|---|---|
| `--measure-read` | **720px** (~65–72ch) | Prose: bio, abstracts, research statement, notes, project body |
| `--measure-wide` | **1140px** | Home overview, research list, CV, photo-essay index |
| Full-bleed | **100vw** | Photography plates, full-bleed section dividers, lightbox |

### 5.2 Margin-notes grid (desktop ≥1024px)

Two tracks borrowed from scholarly typesetting (Tufte / Distill margins):

```css
.spread {
  display: grid;
  grid-template-columns:
    [rail-start] minmax(160px, 200px) [rail-end]
    var(--space-12)                                 /* 48px gap */
    [main-start] minmax(0, var(--measure-read)) [main-end];
}
/* Left rail = mono marginalia: §-number, label, date, venue,
   plain-language one-liners, cobalt "editor's notes".
   Main = content. */
```

**Full-bleed breakout** inside a constrained page uses the content-grid pattern:

```css
.content-grid {
  display: grid;
  grid-template-columns:
    [full-start] minmax(var(--space-6), 1fr)
    [wide-start] minmax(0, calc((1140px - 720px) / 2))
    [read-start] min(720px, 100% - 2*var(--space-6)) [read-end]
    minmax(0, calc((1140px - 720px) / 2)) [wide-end]
    minmax(var(--space-6), 1fr) [full-end];
}
.content-grid > *            { grid-column: read-start / read-end; } /* default: reading column */
.content-grid > .wide        { grid-column: wide-start / wide-end; }
.content-grid > .full-bleed  { grid-column: full-start / full-end; }
```

### 5.3 Mobile (< 1024px)

Single column. Margin-rail labels **stack above** their content as inline mono kickers. Bleeds stay edge-to-edge. Whitespace is treated as a primary material.

### 5.4 Page chrome

- **Masthead** (top): wordmark left (mono small-caps), nav + theme toggle right, 1px rule beneath. Sticky is OPTIONAL; default static.
- **Colophon footer** (every page): name, email, social links, theme toggle, and the print-craft line: `Set in Newsreader & IBM Plex Mono · Built with Astro · Last revised {DATE}`.

---

## 6. Component inventory & guidance

> All interactive components: visible 2px focus ring (`--focus`, 2px offset), `:focus-visible` parity with `:hover`, ≥24px (ideally 44px) touch target, no color-only meaning.

1. **`BaseLayout.astro`** — `<html>` shell; inline no-flash theme script (sets `data-theme` before paint from `localStorage` → else `prefers-color-scheme`; honors `data-force-theme` on photography routes); `<head>` SEO/OG; font preloads; skip-link; renders Masthead + `<slot/>` + Colophon. Wraps content in `.content-grid`.
2. **`Masthead.astro`** — wordmark (mono small-caps `{NAME}`), nav (`Research · CV · Photography · About`), `ThemeToggle`. On photography routes the toggle is replaced by a static mono label `§ PLATES — gallery dark`.
3. **`Colophon.astro`** (footer) — links from `site.ts`; `Last revised` from build date or frontmatter.
4. **`ThemeToggle.astro`** — sun/moon button; `aria-pressed`; toggles `data-theme` + persists to `localStorage`; cross-fades via CSS-variable transition (~200ms). Hidden where `data-force-theme` is set.
5. **`SkipLink.astro`** — "Skip to content" → `#main`; visible on focus.
6. **`SectionMarker.astro`** — mono `§NN` + UPPERCASE label + hairline rule; precedes each major section. Props: `number`, `label`.
7. **`Eyebrow.astro`** — mono UPPERCASE cobalt kicker (e.g. `§ ROBOT LEARNING · MACHINE LEARNING`).
8. **`MarginRail.astro` / `Sidenote.astro`** — renders into the left rail on desktop; collapses to an inline tappable footnote toggle (`number ⊕` reveals note in flow) below 1024px. Carries dates, venues, one-liners, editor's notes.
9. **`Card.astro`** — **the shared chassis.** 1px `--line` frame, `--radius`, soft shadow, optional mono metadata strip. Slots: `media`, `body`, `meta`. PaperCard, PhotoPlate, ProjectCard, TimelineEntry all compose this. *Same chassis, different cargo.*
10. **`PaperCard.astro`** — title (Newsreader), authors (self **bold**), venue+year (mono `VenueBadge`), optional teaser figure, optional award badge, plain-language one-liner (margin), link row: `PDF · arXiv · Code · Project · BibTeX`.
11. **`VenueBadge.astro` / `Tag.astro`** — mono chip; cobalt on `--accent-soft` when active (filters).
12. **`CopyBibTeX.astro`** — button copies BibTeX to clipboard → `Toast` "Copied ✓"; `aria-live="polite"`.
13. **`Toast.astro`** — transient confirmation, polite live region, auto-dismiss ~2s.
14. **`PhotoPlate.astro`** — `ResponsiveImage` on a mat (`--mat`) inside a 1px keyline frame; mono caption (`Plate IV — {place}, {year}`) + optional EXIF marginalia. Click opens `Lightbox`. Hover/focus: 2px lift + softened shadow (no overlay drawn on the photo).
15. **`ResponsiveImage.astro`** — wraps astro:assets `<Image>`; enforces explicit `width`/`height` (aspect-ratio box, zero CLS), AVIF+WebP srcset, LQIP blur-up placeholder, `loading="lazy"` below fold / `eager` + `fetchpriority="high"` for hero/LCP. **`alt` is a required prop.**
16. **`Gallery.astro`** — justified-rows layout honoring true aspect ratios (Lightroom-style) for a series, OR the essay composer (below).
17. **`PhotoEssay.astro` / `SeriesSpread.astro`** — series header (roman numeral + title + intro paragraph + mono meta: location · year · frame count), then an aspect-respecting sequence of full-bleed singles, 2-up diptychs, and small clusters driven by per-image `span`/`aspect`.
18. **`Lightbox.astro`** — full-screen on `--lightbox-backdrop` (always dark); image fills viewport; mono caption + counter (`04 / 28`) pinned bottom-left; `← → Esc` keys; **focus-trapped**, `role="dialog"` `aria-modal="true"`, labelled; restores focus to the trigger on close. FLIP scale+opacity from thumbnail via View Transitions.
19. **`Hero.astro`** (home) — see §7.1.
20. **`TwoWaysOfSeeing.astro`** — bridge module: one research figure beside one photograph in **identical** keyline frames, with the *same* mono caption grammar; one line of copy ("Two ways of seeing the same world.").
21. **`FullBleedDivider.astro`** — a single full-bleed photographic band used as a section divider (sparingly: home + research only). Caption optional, mono, bottom-left.
22. **`Timeline.astro` / `TimelineEntry.astro`** — vertical timeline; mono dates (tabular figures) in the margin rail; role (Newsreader) + org + location + one-line summary; grouped Education / Industry / Service / Awards.
23. **`ContactBlock.astro`** — Email · Google Scholar · GitHub · LinkedIn · CV (PDF), each a mono link with cobalt underline-on-hover; pulls from `site.ts`. Includes inline SVG social icons (no icon font).
24. **`NowStatus.astro`** — honest one-line status from `site.ts` (e.g. `NOW — Seeking summer 2026 internships`); small cobalt dot + mono text. **Real data only; never fake.**
25. **`CTAButton.astro`** — `variant="primary"` (cobalt fill, `--surface` text) or `variant="ghost"` (1px frame, ink text). Used for the dual hero CTAs and `Download CV (PDF)`.
26. **`TableOfContents.astro`** (home) — numbered, leader-dotted list of sections (mono `01 / 02 / 03`) with tiny preview thumbnails. Optional.
27. **`Prose.astro`** — `.prose` wrapper for MDX (sets measure 720px, serif body, link styling, drop-cap option for bio/notes).

---

## 7. Page-by-page layouts

> Placeholders (`{NAME}`, `{UNIVERSITY}`, `{LAB}`, `{ADVISOR}`, thesis line, NOW line, socials) all resolve from `src/data/site.ts`.

### 7.1 `/` — Home

Purpose: 60-second orientation for advisors, collaborators, recruiters; routes to depth. The hero alone should answer "who is this and what are they looking for".

1. **Masthead** — white bar with a hairline: the name in `--heading` 700 left; nav (`Research · CV · Photography · About`) + theme toggle right. The current page is marked by weight and a 2px `--accent` underline.
2. **Hero** on the `--band` color, with a hairline under it:
   - **Portrait** left (the About entry's `portrait`, ~220px wide, rounded corners, no mat); stacks above the text on narrow screens.
   - **Name** (the page's only `<h1>`), then one muted line: `{role}, {university} · {field}`.
   - **Bio**: the first paragraph of the About note (one source of truth).
   - **`NowStatus`** pill (`--accent` on `--accent-soft`), only when `site.now` is set.
   - **Two buttons:** `Read the research →` (primary, accent fill) · `See the photographs →` (secondary, white with a hairline).
   - **`ContactBlock`** row: Email · Google Scholar · GitHub · CV (PDF).
3. **Selected research** — section heading with `All publications →` on the right; 3–4 `PaperCard` rows from `selected: true`, a hairline between rows.
4. **Selected photographs** — section heading with `View all photographs →`; every `selected: true` photo in a grid (3 / 2 / 1 columns), cover-cropped to 3:2, no mat; click opens the Lightbox.
5. **Footer** — the `--footer-bg` band: name, contact row, "Last revised", copyright.

Content model: auto-curates from `selected: true` entries in `publications` + `photos`, the About entry and `site.ts`. Refreshing the home needs **no bespoke editing**.

### 7.2 `/research` — Research (The Record)

Purpose: establish credibility with a complete, scannable body of work.

- Short **research-statement lede** (reading column).
- Optional **Research themes** (2–4 areas, one diagram each).
- **Publications grouped by year** (newest first; year as a large mono folio in the rail). Each row = `PaperCard`: title (serif), authors (self **bold**), venue+year (mono badge), margin one-liner, links `PDF · arXiv · Code · Project · BibTeX` (BibTeX = `CopyBibTeX`), optional award badge.
- **Selected / All** toggle; mono **tag** filters (robot learning, manipulation, RL, perception).

Content model: `src/content/publications/*.yaml`. Add a paper = append one entry.

### 7.3 `/research/[slug]` — Project deep-dive (optional)

Purpose: deep-dive a flagship project. Reads like a mini paper page: teaser figure, abstract, method figures (mono `Fig. N`), results, BibTeX block, links. Reading column for prose; figures may go `wide`/`full-bleed`.

Content model: `src/content/projects/[slug].mdx` (full MDX so figures/captions/embeds are authored inline).

### 7.4 `/cv` — CV / Experience

Purpose: timeline of education, internships, employment + downloadable CV.

- **`Timeline`**: mono dates in margin rail; sections Education / Industry & Internships / Service & Teaching / Awards.
- Prominent **`Download CV (PDF)`** `CTAButton`.
- Optional skills/tools line (mono tags).

Content model: `src/content/timeline/*.yaml`. CV PDF in `/public`, path in `site.ts`.

### 7.5 `/photography` — Photography (Plates index) — **forced dark "Plate" mode**

Purpose: the artist side, as an exhibition / photo-book. **This route always renders on the Nocturne palette** regardless of the global theme (gallery walls). Toggle replaced by `§ PLATES — gallery dark`.

- Index of **series as essays** (`PhotoEssay` headers): roman numeral + title (e.g. `I — Northern Light`), one-line intent paragraph, mono meta (location · year · frame count), then an **aspect-respecting mosaic** (mix of full-bleed singles, diptychs, small clusters — never a uniform tile dump).
- Each plate: near-black `--mat`, 1px keyline, italic-serif + mono caption. Click → `Lightbox`.

Content model: `src/content/series/*` + `src/content/photos/*`.

### 7.6 `/photography/[series]` — Photo essay — **forced dark**

Purpose: immersive single-series gallery like a printed portfolio.

- Full-bleed **hero plate**; art-directed sequence of singles/diptychs/clusters honoring each image's aspect; mono plate captions (`Plate IV — Kyoto, 2024`) + optional EXIF marginalia (`35mm · 1/125s · f/2.8 · ISO 400`); keyboard `Lightbox`.

### 7.7 `/about` — About (Author's Note + contact hub)

Purpose: personality + the human; the contact hub.

- Framed **portrait** plate (pure-white mat, keyline).
- Longer **first-person bio** in Newsreader prose (reading column), optional 3-line cobalt **drop cap**.
- **Interests / Hobbies** list (mono labels + short serif lines; optional small line-icons).
- **`ContactBlock`** — Email, Google Scholar, GitHub, LinkedIn, CV — mono links from `site.ts`.

Content model: `src/content/about.mdx` for prose; socials from `site.ts` (identical to footer).

### 7.8 `/notes` — Notes / Writing (optional, feature-flagged OFF)

Reverse-chron list (mono date + serif title); posts render in the 720px reading column. Flag in `site.ts` (`features.notes`) keeps it OFF until there's content so the site never looks empty.

### 7.9 `/404`

Minimal, on-brand: mono `§ 404 — PAGE NOT FOUND`, one serif line, link home. No gimmicks.

---

## 8. Photography gallery treatment (the central-challenge solution)

1. **Mode-shift.** `/photography` + `/photography/[series]` + the lightbox render on the warm-charcoal **Nocturne** palette in both global themes, so prints glow on gallery walls and never fight ivory chrome. (Set `data-force-theme="dark"` on `<html>` for these routes; restore the user's theme on navigation away.)
2. **Editorial sequencing, not a grid.** Work is grouped into **named series** and composed as **photo-essays** (intro + aspect-respecting diptychs/clusters). Curation is mandatory — an uncurated dump breaks both the photo-book concept and the calm.
3. **Every image is a hung print.** Each plate sits on a mat (`--mat`) inside a 1px keyline frame. Over warm paper (home hero, teaser strip) the mat is **pure white** for color fidelity; in plate mode it is **near-black** so prints glow. **No reticles, boxes, or telemetry are ever drawn on a photograph.**
4. **Mono caption grammar (the unifier).** Captions use the *same* mono voice as research metadata: `Plate IV — Kyoto, 2024` and optional EXIF `35mm · 1/125s · f/2.8 · ISO 400`. This is what makes a photo's metadata rhyme with a paper's venue/year — the "one instrument" effect — **without** any HUD costume.
5. **Lightbox.** Full-screen on `--lightbox-backdrop`; image fills viewport; mono caption + counter (`04 / 28`) bottom-left; `←/→/Esc`; focus-trapped, `aria-modal`, screen-reader labelled; restores focus on close; FLIP morph from the thumbnail.
6. **Homepage stays calm.** Only a curated strip of ~6 `selected: true` plates (scroll-snap full-bleed) appears, with `View all photographs →`.
7. **Performance.** astro:assets + sharp emit responsive **AVIF/WebP** srcsets at build time; explicit aspect-ratio boxes + **LQIP blur-up** → zero CLS; lazy-load below the fold; preload only the hero plate.
8. **EXIF pipeline (optional, non-blocking).** Add `exifr` as a dev dependency; at build, read camera/lens/focal/shutter/ISO/date from the file and merge under any frontmatter values (frontmatter wins). If `exifr` is absent or a file lacks EXIF, fall back silently to frontmatter. **`alt` is always a required content field** and never auto-derived.

---

## 9. Motion guidelines

Instrument-grade and quiet — motion confirms actions, it never performs. Default easing `cubic-bezier(0.2, 0.65, 0.3, 0.9)`; standard duration 200–420ms.

| Motion | Spec |
|---|---|
| Section / list reveal | Fade up 8–12px over ~420ms on scroll-in (IntersectionObserver), staggered ~60ms, once only |
| Links & mono labels | Cobalt underline draws left→right via `scaleX` on hover **and** focus (keyboard-equal) |
| Theme toggle | Cross-fade all colors via CSS-variable transition (~200ms); no hard flip, no aperture animation |
| Cross-page nav | Astro **View Transitions** — soft shared-element feel; most striking when a plate expands into its lightbox (FLIP scale+opacity) |
| Gallery hover/focus | Plate lifts 2px, shadow softens (no overlay on the image) |
| Hero plate | Cross-fades through ~3 plates every ~6s |
| Loudest "motion" | **The layout breathing** — measure contracting for reading, expanding to full-bleed for images |

**`prefers-reduced-motion: reduce`** collapses all transforms to instant opacity-only, freezes the hero rotation, disables View-Transition movement. **Never:** parallax, scroll-jacking, custom cursor, boot sequence, scan-sweep, live clock, typewriter.

---

## 10. Accessibility (WCAG AA — hard gate)

- **Contrast:** all pairs in §2.4 meet AA; re-verify any new pair.
- **Keyboard:** full nav; `SkipLink` first; visible 2px `--focus` ring (2px offset) on every interactive element; logical tab order; `:focus-visible` parity with `:hover`.
- **Lightbox:** focus trap, `role="dialog"` + `aria-modal="true"` + label; `Esc` closes; focus returns to trigger.
- **Landmarks:** one `<header>`, `<main id="main">`, `<nav aria-label>`, `<footer>`; one `<h1>` per page; ordered headings.
- **Images:** `alt` required by schema; decorative images `alt=""`. Captions are not a substitute for alt.
- **Color is never the only signal:** active filters/nav also carry an underline or weight change, not just cobalt.
- **Forms** (if any): visible labels, `aria-describedby` for hints, error text with `aria-live`.
- **Reduced motion** fully honored (§9).
- **Targets:** ≥24px (aim 44px) hit areas, especially mono nav/links on mobile — re-check mono tracking/size and AA at mobile widths.
- **Theme:** set before paint (inline script) to avoid a flash; respects `prefers-color-scheme` on first visit.
- **Plate mode** dark palette is AA-verified, so forcing dark on photography never drops below AA.

---

## 11. Content model (collections + central config)

Astro **content collections** (Content Layer API, `src/content.config.ts` with `glob` loaders, Zod schemas) + one central **`src/data/site.ts`**. Adding a paper/photo = append frontmatter + drop a file. **Only `alt` is hard-required on photos.**

### `src/data/site.ts`
```ts
export const site = {
  name: "{NAME}",
  shortName: "{NAME}",            // wordmark
  tagline: "{thesis line}",
  role: "PhD Candidate",
  field: "Robot Learning · Machine Learning",
  university: "{UNIVERSITY}",
  lab: "{LAB}",
  advisor: "{ADVISOR}",
  now: "Seeking summer 2026 internships",   // honest status; "" to hide
  email: "name@university.edu",
  socials: {
    scholar: "https://scholar.google.com/...",
    github:  "https://github.com/...",
    linkedin:"https://www.linkedin.com/in/...",
  },
  cvPdf: "/cv.pdf",
  nav: [
    { label: "Research", href: "/research" },
    { label: "CV", href: "/cv" },
    { label: "Photography", href: "/photography" },
    { label: "About", href: "/about" },
  ],
  features: { notes: false },     // feature flags
  accent: "cobalt",
};
```

### Collections (`src/content.config.ts`)

| Collection | Loc | Key frontmatter (Zod) |
|---|---|---|
| `publications` | `src/content/publications/*.yaml` | `title, authors[], venue, year, type, links{pdf?,arxiv?,code?,project?,bibtex?}, oneLiner?, tags[]?, teaser?, award?, selected?(bool)` |
| `projects` | `src/content/projects/*.mdx` | `title, slug, summary, year, cover?, tags[]?, links{}?` + MDX body |
| `timeline` | `src/content/timeline/*.yaml` | `role, org, location?, start, end?, type(education\|industry\|service\|award), summary?, logo?` |
| `series` | `src/content/series/*.{yaml,mdx}` | `id, title, roman, intro?, cover, location?, year?, order` |
| `photos` | `src/content/photos/*.yaml` | `src, alt(REQUIRED), caption?, location?, year?, series, order, exif?{camera,lens,focal,shutter,iso}, aspect?, span?, selected?(bool)` |
| `about` | `src/content/about.mdx` | prose (+ optional `portrait`) |
| `notes` | `src/content/notes/*.mdx` | `title, date, summary?, draft?` (feature-flagged) |

Images live in `src/assets/...` (so astro:assets/sharp optimize them). CV PDF in `public/`.

---

## 12. Build, performance & deployment

- **Astro static** (`output: "static"`). Already present: `@astrojs/mdx`, `@astrojs/sitemap`, `sharp`. Add: `astro.config.mjs` with `site: "https://{user}.github.io"`, `base: "/{repo}"` (or root if user/org pages), `integrations: [mdx(), sitemap()]`. Add `exifr` (dev) for the EXIF pipeline.
- **GitHub Pages:** GitHub Action using `withastro/action`; output `dist/`; add `public/.nojekyll`. All internal links/asset paths must respect `base` (use Astro's `import.meta.env.BASE_URL` / `<a href>` helpers).
- **Performance budget:** fonts **< 100 KB** total (2 preloaded WOFF2 + Inter); **LCP < 2.5s** (hero image preloaded, dimensioned, AVIF/WebP); **CLS ≈ 0** (aspect-ratio boxes + LQIP everywhere); JS only as small islands (theme toggle, lightbox, copy-BibTeX, IntersectionObserver reveals).
- **SEO:** per-page `<title>`/description, Open Graph + Twitter cards (default OG = a strong photograph or the wordmark), sitemap, canonical URLs.

### Suggested file structure
```
src/
  assets/                 # images optimized by astro:assets
  components/             # see §6 inventory
  content/
    publications/  projects/  timeline/  series/  photos/  notes/
    about.mdx
  content.config.ts       # collections + Zod schemas + glob loaders
  data/site.ts            # central config
  layouts/BaseLayout.astro
  pages/
    index.astro
    research/index.astro
    research/[slug].astro
    cv.astro
    photography/index.astro
    photography/[series].astro
    about.astro
    notes/index.astro   notes/[slug].astro   # behind features.notes
    404.astro
  styles/tokens.css       # all CSS custom properties (§2,§3,§4)
public/  cv.pdf  .nojekyll  favicon
astro.config.mjs
```

---

## 13. Font loading (concrete)

Preferred: **self-host** via Fontsource (`@fontsource-variable/newsreader`, `@fontsource/ibm-plex-mono`, `@fontsource-variable/inter`), subset Latin, preload Newsreader + IBM Plex Mono. If linking Google Fonts directly instead, use these exact CSS2 URLs (and `preconnect` to `fonts.gstatic.com`):

- `https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;0,6..72,600;1,6..72,400&display=swap`
- `https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&display=swap`
- `https://fonts.googleapis.com/css2?family=Inter:wght@400;500&display=swap`

---

## 14. Definition of done (acceptance)

- [ ] All six required content areas present: research/papers, projects, experience timeline, photography gallery, interests/hobbies, about+portrait+contact (email, Scholar, GitHub, LinkedIn, CV PDF).
- [ ] Light + dark themes; no-flash theme init; `/photography` forces dark plate mode; lightbox always dark.
- [ ] Measure "breathes": prose ≤720px, images full-bleed.
- [ ] One Cobalt accent only; all contrast pairs AA.
- [ ] Full keyboard nav; focus-trapped lightbox; visible focus rings; `prefers-reduced-motion` honored.
- [ ] AVIF/WebP + LQIP + aspect-ratio boxes → CLS ≈ 0; LCP < 2.5s; fonts < 100 KB.
- [ ] Home auto-curates from `selected: true`.
- [ ] A non-designer can add a paper (one YAML entry) or a photo (drop file + `alt`) with no layout edits.
- [ ] Builds static and deploys to GitHub Pages with correct `base`.
