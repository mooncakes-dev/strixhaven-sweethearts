# Roadmap & Open Questions

Things to build, things to improve, and questions to settle before committing to real content.

---

## Todos

- [ ] **Hub page** — game-start-screen feel, three nav shortcuts (NPCs / Sessions / Locations), each with a squiggly CSS underline on hover
- [ ] **Activity feed** — sidebar on the hub, in-world diary voice ("I met Elara at the market today"), newest entry at top, functional first pretty second
- [ ] **Session pages** — `/sessions/{slug}` linked from every NPC Info tab but the pages don't exist yet
- [ ] **Floating particles inside NPC card** — contained ambient hearts/butterflies within the card bounds (`overflow: hidden` already set on card)
- [ ] **Relationship map** — D3 force graph, PC-perspective only for now, one-way relationships

---

## Improvements

### Architecture
- **Shared types file** — `NpcEntry` and `ObservedDynamic` are defined inline in `[slug].astro` and partially duplicated in `NpcRelationshipsTab.astro`. Move to `src/types.ts` before adding real content.
- **Hub NPC list doesn't loop** — adding a new NPC requires editing both `getStaticPaths()` in `[slug].astro` AND `index.astro` separately. Should be one source of truth.
- **Astro Content Collections** — the current hardcoded `npcs` record in `getStaticPaths()` should eventually become a proper content collection with a Zod schema for validation.

### UI / UX
- **Keyboard navigation on dossier tabs** — clicking works but the ARIA tab pattern (arrow keys to move between tabs) isn't wired up.
- **Dead session links** — every "Appeared In" entry links to `/sessions/{slug}` which returns a 404 until session pages are built.
- **`--clr-silver` / `--clr-silver-light`** — defined in `global.css` but unused in the current UI. Remove or put to use.

### Polish (later)
- **Book-flip / folder-open animation** on the dossier entrance (currently just a fade up)
- **@slug tooltip preview** — mentioned characters in notes/bio could show a hover card rather than a plain link
- **NPC portrait images** — full image pipeline (where files live, naming convention, how `imageSrc` is set)

---

## Open Questions

| # | Question | Why it matters |
|---|----------|----------------|
| 1 | Will you use Astro Content Collections or keep a flat data file? | Determines when/how to move off hardcoded `getStaticPaths` data |
| 2 | What are the three hub nav sections? NPCs / Sessions / ___? | Needed to design the hub page layout |
| 3 | What data does a session entry need? (date, attendees, summary, full writeup?) | Defines the session page schema |
| 4 | Are the relationship labels final? ("Acquaintance / Familiar / Friend…") | Labels are currently hardcoded in `[slug].astro` |
| 5 | Should particles inside the NPC card match the page ones, or be subtler? | Informs implementation of the in-card ambient effect |
| 6 | Are squiggly underlines hub-nav only, or all anchor links sitewide? | Scope affects where the CSS goes |
| 7 | Will portraits be AI-generated, commissioned, or something else? | Affects image sizing/aspect ratio decisions |
| 8 | Will there be multiple PC characters, or just one diary? | Affects whether PC profiles need their own pages |
| 9 | Will you replace Cormorant Garamond with an Etsy font later? | Font is swappable via `--font-display` in `global.css` — just confirming the plan |
