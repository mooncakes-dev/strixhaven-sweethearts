# Strixhaven Sweethearts Diary — Component Reference

A developer reference for the project structure, components, data model, and how to add content.
Everything here reflects the **spike phase** — hardcoded dummy data, no content collections yet.

---

## Project Structure

```
src/
├── components/
│   ├── DossierCard.astro        # Tabbed card shell (Info / Links tabs)
│   ├── FloatingParticles.astro  # Ambient hearts + butterflies layer
│   ├── NpcCard.astro            # Hub-page NPC card (portrait + name + quote)
│   ├── NpcInfoTab.astro         # Info tab content (bio, sessions, notes)
│   ├── NpcRelationshipsTab.astro# Links tab content (With Me + Observed Dynamics)
│   └── StarChain.astro          # Fixed decorative star-chain header
├── layouts/
│   └── Layout.astro             # HTML shell, font imports, global styles
├── pages/
│   ├── index.astro              # Hub page (landing / NPC list)
│   └── npcs/
│       └── [slug].astro         # Dynamic NPC dossier page
└── styles/
    ├── global.css               # Design tokens (CSS vars) + base reset
    ├── animations.css           # All @keyframes definitions
    └── components.css           # Shared component styles (.tag, .card-corner, etc.)
```

---

## CSS Architecture

All three stylesheets are imported globally via `Layout.astro` — every page gets them automatically.

### `global.css`
Design tokens only. Every colour, font, spacing value, shadow, and radius lives here as a CSS custom property. If you want to change the palette or spacing scale, this is the only file to touch.

Key variables:
```css
--clr-accent           /* Mountbatten pink — used for headings, icons, interactive */
--clr-accent-soft      /* Silver pink — used for hover states, borders */
--clr-text-primary     /* Dark plum — main headings */
--clr-text-secondary   /* Old lavender — body text */
--clr-text-muted       /* Mountbatten pink — labels, meta */
--clr-gold             /* #C9A96E — stars, ornaments */
--clr-bg               /* #EDE0D8 — page background (warm almond) */
--font-display         /* Cormorant Garamond — italic serif for names/headings */
--font-body            /* Nunito — rounded sans for labels/body */
```

### `animations.css`
All `@keyframes` blocks. Nothing else. Any new animations go here so they're available everywhere.
Notable keyframes: `floatHeart`, `floatButterfly`, `wingFlap`, `goldShimmer`, `pendantSway`, `twinkle`, `sessionBorderPulse`.

### `components.css`
Globally reusable classes (not scoped to a component):
- `.btn-glass` — frosted glass button/link pill
- `.tag` — small uppercase pill (used for NPC tags)
- `.ornament-divider` — the `——✦——` divider line
- `.card-corner` + `.card-corner--tl/tr/bl/br` — gold shimmer L-bracket ornaments for card corners

---

## Data Model

### NpcEntry (defined in `[slug].astro`)

```typescript
type NpcEntry = {
  name: string;               // Display name
  role: string;               // Short descriptor (e.g. "Court Mage")
  tags: string[];             // Trait pills (e.g. ['Ally', 'Mysterious'])
  quote: string;              // One-liner shown on the hub card
  bio: string;                // Multi-paragraph bio (paragraphs split by \n\n)
  sessions: {
    slug: string;             // Links to /sessions/{slug} (page not yet built)
    title: string;            // Session display title
    date: string;             // ISO date string (YYYY-MM-DD)
  }[];
  notes: string;              // PC's private notes (multi-paragraph, \n\n split)
  imageSrc?: string;          // Path to portrait image — omit for placeholder silhouette
  relationship: {
    friendship: number;       // 0–5 star rating
    flirting: number;         // 0–5 heart rating
  };
  observedDynamics?: {
    name: string;             // Other character's name
    slug?: string;            // Links to /npcs/{slug} if provided
    friendship?: number;      // 0–5 star rating (optional)
    flirting?: number;        // 0–5 heart rating (optional)
    notes?: string;           // Expandable observation notes (optional)
  }[];
};
```

**Relationship labels** (defined in `[slug].astro` — update these to change what text appears next to the stars/hearts):
```
Friendship: — / Acquaintance / Familiar / Friend / Trusted Friend / Confidant
Flirting:   — / Noticed / Intrigued / Flustered / Smitten / Head over Heels
```

---

## Components

---

### `Layout.astro`

**Purpose:** The HTML shell that wraps every page. Handles `<head>`, font loading, and global stylesheet imports.

**Props:**
```typescript
title?: string  // Browser tab title. Defaults to "Strixhaven Sweethearts Diary"
```

**What it does:**
- Loads Cormorant Garamond + Nunito from Google Fonts
- Imports `global.css`, `animations.css`, `components.css` globally
- Enables Astro View Transitions via `<ClientRouter />` — this powers the name/photo morph animation when navigating from hub card → dossier

**Usage:**
```astro
<Layout title="My Page Title">
  <!-- page content -->
</Layout>
```

---

### `FloatingParticles.astro`

**Purpose:** The ambient background layer of rising ♥ hearts and SVG butterflies. Fixed-position, covers the full viewport, `pointer-events: none` (never blocks clicks).

**Props:** None.

**How it works:**
- Two arrays of hardcoded objects (`hearts`, `butterflies`) define each particle's left position, animation delay, duration, drift amount, and size.
- Each heart is a `♥` Unicode character styled with `animation: floatHeart`.
- Each butterfly is an inline SVG with a separate wing-flap animation (`wingFlap`) layered on top of the float animation.
- Particles loop infinitely — they start below the viewport and float upward until they fade out.

**To adjust density/positions:** Edit the `hearts` and `butterflies` arrays at the top of the component frontmatter.

---

### `StarChain.astro`

**Purpose:** The decorative chain of stars fixed to the top of the viewport — like jewelry hanging from the top of the screen.

**Props:** None.

**How it works:**
- `chains` array: each entry is a pendant — a vertical column of dashed gold line with ✦ stars overlaid at specific pixel positions along it. Each pendant sways gently via `pendantSway`.
- `catenaries` array: SVG bezier curves drawn between pendant connection points, creating the drooping garland arcs between chains.
- The SVG uses `preserveAspectRatio="none"` and `vector-effect="non-scaling-stroke"` so the curves stretch to full viewport width while keeping stroke thickness consistent.
- Star sizes: `sm` (10px), `md` (14px), `lg` (18px). Each size class has a different `twinkle` animation delay so they don't all pulse at the same time.

**Height:** Fixed at 130px. Pages should have `padding-top` of at least 130px to avoid content hiding behind it (the dossier page uses 130px).

---

### `NpcCard.astro`

**Purpose:** The card shown on the hub page for each NPC. Styled as a physical stationery card — warm white gradient, portrait attached with a silver SVG paperclip, polaroid-style photo frame.

**Props:**
```typescript
name: string
role: string
tags: string[]
quote: string
slug: string      // Used for the /npcs/{slug} link and View Transition names
imageSrc?: string // Portrait image path — omit for silhouette placeholder
```

**Structure:**
```
article.npc-card
  ├── .card-corner × 4           (gold shimmer corner ornaments — from components.css)
  ├── .card-photo-area
  │   ├── .paperclip (SVG)       (silver metallic paperclip SVG)
  │   └── .card-photo            (portrait image or placeholder silhouette)
  └── .card-body
      ├── .ornament-divider
      ├── h2.card-name           (transition:name="npc-name-{slug}" — morphs to dossier)
      ├── p.card-role
      ├── .card-tags             (tag pills)
      ├── blockquote.card-quote
      └── .card-footer
          └── a.btn-glass        → /npcs/{slug}
```

**View Transitions:** The `transition:name` attributes on the photo area and name heading are what enable the smooth morph animation when navigating to the dossier. The matching `transition:name` values must exist on the corresponding elements in `[slug].astro`/`DossierCard.astro`.

**Animation:** Entrance via `anime.js` in `NpcCard.astro`'s own `<script>` — fade up + scale, staggered if multiple cards.

---

### `DossierCard.astro`

**Purpose:** The full dossier card UI — bookmark tabs on the right edge, scrollable card body, persistent header, and named slots for tab content. This is the shell; the actual tab content lives in `NpcInfoTab` and `NpcRelationshipsTab`.

**Props:**
```typescript
name: string
role: string
tags: string[]
slug: string
imageSrc?: string
```

**Named slots:**
```astro
<DossierCard ...>
  <NpcInfoTab slot="info" ... />
  <NpcRelationshipsTab slot="rel" ... />
</DossierCard>
```

**Structure:**
```
div.dossier-wrapper          (position: relative — context for tab strip)
  ├── div.tab-strip          (absolutely positioned at right: -38px)
  │   ├── button.tab-btn[data-tab="info"]  ← ✦ Info
  │   └── button.tab-btn[data-tab="rel"]   ← ♥ Links
  └── div.dossier-panel      (the scrollable card)
      ├── .card-corner × 4
      ├── a.dossier-back     (← Back)
      ├── .portrait-mobile   (portrait shown on mobile only)
      ├── header.dossier-header
      │   ├── h1.dossier-name  (transition:name="npc-name-{slug}")
      │   ├── p.dossier-role
      │   └── .dossier-tags
      ├── .ornament-divider
      ├── div#panel-info.tab-panel        ← slot="info" renders here
      └── div#panel-rel.tab-panel         ← slot="rel" renders here (display:none initially)
```

**Tab switching logic (`<script>`):**
- On click, sets `is-active` class on the clicked tab button and removes it from the other.
- Toggles `style.display` directly on the panel divs (`''` to show, `'none'` to hide).
- Adds `is-entering` class to the revealed panel — CSS `@keyframes tabFadeIn` plays, then the class is removed via `animationend`.
- Scrolls the card back to top smoothly on switch.

**Tab animation:** CSS-only (`tabFadeIn` keyframe defined in the component `<style>`). The `animationend` listener removes the class so the animation can replay on future tab switches.

**Entrance animations:** Not handled here — delegated to `[slug].astro` which controls the page-level `anime.js` timeline.

**Desktop layout:** Tabs protrude `40px` to the right of the card (`right: -38px` with `2px` left overlap to cover the card border). The page adds `48px` of extra right padding to accommodate this.

**Mobile (≤640px):** Tab strip becomes a horizontal row of pill buttons above the card, `position: static`.

---

### `NpcInfoTab.astro`

**Purpose:** The Info tab content — rendered inside `DossierCard`'s `#panel-info` slot. Contains the three main information sections.

**Props:**
```typescript
bio: string       // Multi-paragraph, \n\n separated
sessions: { slug: string; title: string; date: string }[]
notes: string     // Multi-paragraph, \n\n separated
```

**Structure (direct children of the tab panel):**
```
section.dossier-section        About
.ornament-divider
section.dossier-section        Appeared In (session list)
.ornament-divider
section.dossier-section--notes My Notes
```

**Notes section** has a dashed border and slightly warm background to distinguish it as the PC's private voice.

**Session links** point to `/sessions/{slug}` — these pages do not yet exist.

---

### `NpcRelationshipsTab.astro`

**Purpose:** The Links tab content — PC's personal ratings + observed relationships between this NPC and other characters.

**Props:**
```typescript
friendship: number
flirting: number
observedDynamics?: {
  name: string
  slug?: string             // If provided, name becomes a clickable /npcs/{slug} link
  friendship?: number
  flirting?: number
  notes?: string            // If provided, shows a › chevron and expands on click
}[]
```

**Structure:**
```
section.dossier-section      With Me
  └── .rel-card
      ├── .rel-row  Friendship  ★★★☆☆  "Friend"
      └── .rel-row  Flirting    ♥♥☆☆☆  "Intrigued"
.ornament-divider
section.dossier-section      Observed Dynamics
  └── ul.dynamics-list
      └── li × N
          └── details.dynamic-details   (native HTML expand/collapse)
              ├── summary.dynamic-summary
              │   ├── .dynamic-name (link if slug provided)
              │   ├── .dynamic-mini-icons  (★★★ / ♥ inline preview)
              │   └── .dynamic-chevron  › (rotates 90° when open)
              └── p.dynamic-notes-text  (shown when expanded)
```

**Observed Dynamics expand/collapse:** Uses native `<details>`/`<summary>` — no JavaScript needed. The `›` chevron rotates 90° via CSS on `details[open]`. Clicking a linked name inside `<summary>` uses `event.stopPropagation()` to navigate without also toggling the expand.

**Empty state:** If `observedDynamics` is empty or not provided, a soft italic "No observed connections yet." message is shown.

---

## Pages

---

### `index.astro` — Hub Page

**Purpose:** Landing page / NPC gallery. Currently shows a single hardcoded NPC card.

**What's hardcoded:** The `npc` object at the top. When ready for real content, this becomes a content collection query.

**Adding more cards:** Duplicate/extend the npc object (or array) and add more `<NpcCard>` instances inside `.npc-showcase`.

**Animation:** Page header fades down via `anime.js` on load.

---

### `npcs/[slug].astro` — NPC Dossier Page

**Purpose:** The full dossier view for a single NPC. Handles data, static path generation, layout grid, portrait panel, and page-level entrance animations.

**Data:** Defined in `getStaticPaths()` as a hardcoded `Record<string, NpcEntry>`. Each key becomes the URL slug.

**Layout:** CSS Grid, two columns — portrait panel (sticky, left) + `DossierCard` (right).

**Animation responsibility:** This page owns all entrance `anime.js` calls:
1. Portrait panel — fades in from the left (delay 100ms)
2. Dossier panel (card shell) — fades up (delay 250ms)
3. Tab strip — fades in from the right (delay 450ms)
4. Info panel sections — staggered fade up (start 400ms)

`DossierCard` handles only the tab-switch fade (CSS keyframe, no `anime`).

**View Transition targets:**
- `transition:name="npc-photo-{slug}"` on the portrait panel ↔ `card-photo-area` in `NpcCard`
- `transition:name="npc-name-{slug}"` on `h1.dossier-name` ↔ `h2.card-name` in `NpcCard`

---

## Adding a New NPC

1. Open [`src/pages/npcs/[slug].astro`](src/pages/npcs/%5Bslug%5D.astro)
2. Inside `getStaticPaths()`, add a new entry to the `npcs` object:

```typescript
'your-npc-slug': {
  name: 'Full Name',
  role: 'Short Role',
  tags: ['Tag1', 'Tag2'],
  quote: 'One-liner shown on the hub card.',
  bio: `First paragraph of bio.\n\nSecond paragraph.`,
  sessions: [
    { slug: 'session-1', title: 'Session 1 — Title', date: '2024-01-15' },
  ],
  notes: `Private PC observation.\n\nSecond note paragraph.`,
  imageSrc: '/images/npcs/your-npc.jpg',
  relationship: { friendship: 2, flirting: 0 },
  observedDynamics: [
    {
      name: 'Other Character',
      slug: 'other-character',   // omit if no dossier page yet
      friendship: 3,
      flirting: 1,
      notes: 'What you observed about their dynamic.',
    },
  ],
},
```

3. Open [`src/pages/index.astro`](src/pages/index.astro) and add a corresponding `<NpcCard>` in the `.npc-showcase` section:

```astro
<NpcCard
  name="Full Name"
  role="Short Role"
  tags={['Tag1', 'Tag2']}
  quote="One-liner shown on the hub card."
  slug="your-npc-slug"
/>
```

**Portrait images:** Drop them in `public/images/npcs/` and set `imageSrc="/images/npcs/your-npc.jpg"` on both `NpcCard` and in the `NpcEntry` data. The placeholder silhouette appears automatically if `imageSrc` is omitted.

---

## Known Gaps

- **Session pages** (`/sessions/{slug}`) — linked from the Info tab but not yet built
- **Types duplication** — `NpcEntry` / `ObservedDynamic` are defined inline in `[slug].astro` and partially in `NpcRelationshipsTab.astro`. Move to a shared `src/types.ts` when adding content collections
- **Hub NPC list** — currently the index page has one hardcoded card; needs to loop over all NPCs
- **PC pages** — observed dynamics can link to NPC pages but there's no PC profile system yet
