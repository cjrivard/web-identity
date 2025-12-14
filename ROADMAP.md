
# Web Identity Roadmap (2025 Redesign)

A fresh, actionable plan for a maintainable, multi-site design system.

**Structure:** Phases (1-5) are **Epics**. Sub-phases (1.1, 1.2, etc.) are **Product Backlog Items (PBIs)**, each representing a complete, committable unit of work.

## Philosophy

Start simple, document every decision, validate with real use. Avoid complex gradients/fades for now. Focus on clarity, extensibility, and accessibility.

---

## Phase 1: Foundation (Epic)
**Goal:** Define color tokens (light/dark), base typography, and core layout samples
**Status:** In Progress (37% complete)

### 1.1 Color Tokens (PBI)
**Status:** ✅ COMPLETE
- ✅ List required color roles
- ✅ Choose light mode palette
- ✅ Choose dark mode palette
- ✅ Add variables to `src/scss/_variables.scss`
- ✅ Test color contrast
- ✅ Document color choices in `design-journal.md`
- **Commit:** `feat(epic/phase-1.1): Define and codify color palette system`

### 1.2 Typography (PBI)
**Status:** ✅ COMPLETE
- ✅ Choose body font (10m)
- ✅ Choose heading font (10m)
- ✅ Define heading scale (h1-h6 sizes) (10m)
- ✅ Define font weights (10m)
- ✅ Add to `src/scss/_variables.scss` (10m)
- ✅ Test readability (10m) — WCAG AAA validated
- ✅ Document typography in `design-journal.md` (10m)
- **Time:** 1h
- **Commit:** `feat(epic/phase-1.2): Define typography system`

### 1.3 Base Styles (PBI)
**Status:** Not Started
- [ ] Set up base spacing scale (10m)
- [ ] Define button base style (15m)
- [ ] Add button variants (primary, secondary, etc.) (15m)
- [ ] Add to `src/scss/_components.scss` (10m)
- [ ] Document button/spacing conventions (10m)
- **Est. Time:** 1h
- **Commit:** `feat(epic/phase-1.3): Implement base styles and spacing`

### 1.4 Core Components (PBI)
**Status:** Not Started
- [ ] Build header (15m)
- [ ] Build footer (10m)
- [ ] Build card (20m)
- [ ] Add to `src/scss/_components.scss` (10m)
- [ ] Document rationale in `design-journal.md` (5m)
- **Est. Time:** 1h
- **Commit:** `feat(epic/phase-1.4): Build core components (header, footer, card)`

---

## Phase 2: Layouts (Epic)
**Goal:** Implement and document reusable layout patterns
**Status:** Not Started

### 2.1 Layout Samples (PBI)
- [ ] Header/content/footer layout in HTML (20m)
- [ ] Sidebar layout in HTML (20m)
- [ ] Hero section layout in HTML (20m)
- **Est. Time:** 1h
- **Commit:** `feat(epic/phase-2.1): Create core layout patterns`

### 2.2 Card Grid & Forms (PBI)
- [ ] Card grid sample in `examples/index.html` (20m)
- [ ] Form layout sample in `examples/index.html` (20m)
- [ ] Add example content for each (20m)
- **Est. Time:** 1h
- **Commit:** `feat(epic/phase-2.2): Build card grid and form layouts`

### 2.3 Accessibility Review (PBI)
- [ ] Test color contrast (10m)
- [ ] Test keyboard navigation (10m)
- [ ] Document accessibility findings (10m)
- **Est. Time:** 0.5h
- **Commit:** `feat(epic/phase-2.3): Validate accessibility standards`

---

## Phase 3: Documentation & Review (Epic)
**Goal:** Ensure all decisions and patterns are documented and reviewed
**Status:** Not Started

### 3.1 Design Journal & Rationale (PBI)
- [ ] Update `design-journal.md` with Phase 1-2 decisions
- [ ] Review all layouts for consistency and extensibility
- [ ] Identify areas for future mobile/responsive work
- **Est. Time:** 0.5h
- **Commit:** `feat(epic/phase-3.1): Complete design documentation`

### 3.2 README & Usage Guide (PBI)
- [ ] Update README.md with new component library usage
- [ ] Add quick-start examples
- [ ] Document how to apply light/dark themes
- **Est. Time:** 0.5h
- **Commit:** `feat(epic/phase-3.2): Write usage documentation`

---

## Phase 4: Mobile/Responsive (Epic)
**Goal:** Add responsive breakpoints and test on mobile devices
**Status:** Future

### 4.1 Responsive Breakpoints (PBI)
- [ ] Add responsive breakpoints (mobile, tablet, desktop)
- [ ] Test all layouts on mobile/tablet
- [ ] Adjust typography scales for smaller viewports
- **Est. Time:** 1.5h

### 4.2 Mobile Navigation (PBI)
- [ ] Design hamburger menu pattern
- [ ] Implement mobile-friendly navigation
- [ ] Test touch interactions
- **Est. Time:** 1h

---

## Phase 5: WordPress Theme (Epic)
**Goal:** Convert Web Identity design system into a custom WordPress theme
**Status:** Future (Post-Phase 3)

### 5.1 Theme Structure & Setup (PBI)
- [ ] Set up WordPress theme scaffolding (`functions.php`, `style.css`, templates)
- [ ] Migrate SCSS variables to theme
- [ ] Implement WordPress theme hooks and filters
- **Est. Time:** 2h

### 5.2 Core Templates (PBI)
- [ ] Create template files (single.php, archive.php, header.php, footer.php, sidebar.php)
- [ ] Build blog post layout with light/dark mode support
- [ ] Implement navigation, breadcrumbs, pagination
- **Est. Time:** 2h

### 5.3 Pop-Art Design Elements (PBI)
- [ ] Develop text-based hero/section headers (no image dependency)
- [ ] Create stylized typography treatments (borders, backgrounds, color overlays)
- [ ] Design pop-art inspired accent shapes and borders using CSS only
- [ ] Build featured content cards with bold color blocks
- **Est. Time:** 2h

### 5.4 Customizer & Settings (PBI)
- [ ] Add WordPress Customizer support for light/dark mode toggle
- [ ] Allow color scheme switching in admin panel
- [ ] Document theme usage and customization options
- **Est. Time:** 1.5h

### 5.5 Accessibility & Testing (PBI)
- [ ] Test theme with WordPress accessibility standards
- [ ] Validate WCAG AA compliance for both light/dark modes
- [ ] Test on Twenty Fifteen migration path (if replacing)
- **Est. Time:** 1h

---

## Timeboxing Estimate (by Epic)

| Epic                        | PBIs | Est. Time | Status |
|-----------------------------|------|-----------|--------|
| Phase 1: Foundation         | 4    | 3-4 hours | 25% (1.1 complete) |
| Phase 2: Layouts            | 3    | 2-2.5 hrs | Not Started |
| Phase 3: Documentation      | 2    | 1 hour    | Not Started |
| Phase 4: Mobile/Responsive  | 2    | 2.5 hours | Future |
| Phase 5: WordPress Theme    | 5    | 8.5 hours | Future |
| **TOTAL (Phases 1-3)**      | **9**| **6-7.5 hrs** | **25% Complete** |
| **TOTAL (All Phases)**      | **16**| **17-19 hrs** | **25% Complete** |

---

## Recent Progress

### Completed Commits
- `feat(epic/phase-1.1): Define and codify color palette system` ✅

### Upcoming Commits (Planned)
- `feat(epic/phase-1.2): Define typography system`
- `feat(epic/phase-1.3): Implement base styles and spacing`
- `feat(epic/phase-1.4): Build core components`
- `feat(epic/phase-2.1): Create core layout patterns`
- ... (continuing through Phase 5)

---

## Design Notes for Future Work

### Blog Post (Scheduled: December 14, 2025)
- Topic: "From Dated to Modern: A Design System Evolution"
- Content: Progression of dark-mode design (dated → refined), light-mode approach, color system rationale
- Visuals: Screenshots of `blog-layout.html`, `dark-blog-refined.html`, `light-blog.html`
- Current Theme: Twenty Fifteen (will migrate to Web Identity theme in Phase 5)

### Pop-Art Design Elements (For WordPress Theme - Phase 5.3)
**Context:** User prefers text-based, no hero images; pop-art style aesthetic
**Future Implementation Ideas:**
- Bold typography with color-block backgrounds
- Geometric shapes using CSS borders/pseudo-elements
- Layered text effects with contrasting colors
- Featured post cards with pop-art color combinations
- Accent borders and dividers in bright colors
- No image dependencies; pure CSS + typography

**Example Approach:**
- Large, bold h2 headers with full-width color backgrounds
- Cards with alternating color schemes (blue bg + yellow text, brown bg + white text)
- Thick geometric borders on featured content
- Color transitions between sections
- Emphasis on whitespace + color contrast over images

---

## Next Steps

1. ✅ Phase 1.1 (Color Tokens) — COMPLETE
2. → **Phase 1.2 (Typography)** — Next focus
3. Phase 1.3 (Base Styles)
4. Phase 1.4 (Core Components)
5. Phase 2 (Layouts)
6. Phase 3 (Documentation)
7. Phase 4+ (Future)

---

**Last Updated:** December 13, 2025
