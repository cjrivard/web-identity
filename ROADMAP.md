
# Web Identity Roadmap (2025 Redesign)

A fresh, actionable plan for a maintainable, multi-site design system.

## Philosophy

Start simple, document every decision, validate with real use. Avoid complex gradients/fades for now. Focus on clarity, extensibility, and accessibility.

---

## Phase 1: Foundation (1-2 days)
**Goal:** Define color tokens (light/dark), base typography, and core layout samples
**Status:** Not Started

### 1.1 Color Tokens (1-2h)
- [ ] List required color roles (primary, secondary, accent, background, text, etc.) (10m)
- [ ] Choose light mode palette (20m)
- [ ] Choose dark mode palette (20m)
- [ ] Add variables to `src/scss/_variables.scss` (20m)
- [ ] Test color contrast (10m)
- [ ] Document color choices in `design-journal.md` (10m)

### 1.2 Typography (1h)
- [ ] Choose body font (10m)
- [ ] Choose heading font (10m)
- [ ] Define heading scale (h1-h6 sizes) (10m)
- [ ] Define font weights (10m)
- [ ] Add to `src/scss/_variables.scss` (10m)
- [ ] Test readability (10m)
- [ ] Document typography in `design-journal.md` (10m)

### 1.3 Base Styles (1h)
- [ ] Set up base spacing scale (10m)
- [ ] Define button base style (15m)
- [ ] Add button variants (primary, secondary, etc.) (15m)
- [ ] Add to `src/scss/_components.scss` (10m)
- [ ] Document button/spacing conventions (10m)

### 1.4 Core Components (1h)
- [ ] Build header (15m)
- [ ] Build footer (10m)
- [ ] Build card (20m)
- [ ] Add to `src/scss/_components.scss` (10m)
- [ ] Document rationale in `design-journal.md` (5m)

## Phase 2: Layouts (1-2 days)
**Goal:** Implement and document reusable layout patterns
**Status:** Not Started

### 2.1 Layout Samples (1h)
- [ ] Header/content/footer layout in HTML (20m)
- [ ] Sidebar layout in HTML (20m)
- [ ] Hero section layout in HTML (20m)

### 2.2 Card Grid & Forms (1h)
- [ ] Card grid sample in `examples/index.html` (20m)
- [ ] Form layout sample in `examples/index.html` (20m)
- [ ] Add example content for each (20m)

### 2.3 Accessibility Review (0.5h)
- [ ] Test color contrast (10m)
- [ ] Test keyboard navigation (10m)
- [ ] Document accessibility findings (10m)

## Phase 3: Documentation & Review (0.5-1 day)
**Goal:** Ensure all decisions and patterns are documented and reviewed
**Status:** Not Started

- [ ] Update `design-journal.md` with new decisions and rationale
- [ ] Review all layouts for consistency and extensibility
- [ ] Identify areas for future mobile/responsive work

## Phase 4: Mobile/Responsive (Future)
**Goal:** Add responsive breakpoints and test on mobile devices
**Status:** Future

- [ ] Add responsive breakpoints and test on mobile devices

## Phase 5: WordPress Theme (Future)
**Goal:** Convert Web Identity design system into a custom WordPress theme
**Status:** Future (Post-2025, after core design system is complete)

### 5.1 Theme Structure
- [ ] Set up WordPress theme scaffolding (`functions.php`, `style.css`, templates)
- [ ] Migrate SCSS variables to theme
- [ ] Implement WordPress theme hooks and filters

### 5.2 Core Templates
- [ ] Create template files (single.php, archive.php, header.php, footer.php, sidebar.php)
- [ ] Build blog post layout with light/dark mode support
- [ ] Implement navigation, breadcrumbs, pagination

### 5.3 Pop-Art Design Elements
- [ ] Develop text-based hero/section headers (no image dependency)
- [ ] Create stylized typography treatments (borders, backgrounds, color overlays)
- [ ] Design pop-art inspired accent shapes and borders using CSS only
- [ ] Build featured content cards with bold color blocks

### 5.4 Customizer & Settings
- [ ] Add WordPress Customizer support for light/dark mode toggle
- [ ] Allow color scheme switching in admin panel
- [ ] Document theme usage and customization options

### 5.5 Accessibility & Testing
- [ ] Test theme with WordPress accessibility standards
- [ ] Validate WCAG AA compliance for both light/dark modes
- [ ] Test on Twenty Fifteen migration path (if replacing)

**Note:** This theme will demonstrate the design system's reusability and serve as primary showcase for future projects.

---

## Timeboxing Estimate

| Task                        | Est. Time |
|-----------------------------|-----------|
| Color & base styles         | 1 day     |
| Layout components           | 1 day     |
| Example pages & docs        | 0.5 day   |
| Review & polish             | 0.5 day   |
| **Total (initial relaunch)**| **2-3 days** |
| WordPress Theme (Phase 5)   | **5-7 days** (future) |

---

## Design Notes for Future Work

### Blog Post (Scheduled: December 14, 2025)
- Topic: "From Dated to Modern: A Design System Evolution"
- Content: Progression of dark-mode design (dated → refined), light-mode approach, color system rationale
- Visuals: Screenshots of `blog-layout.html`, `dark-blog-refined.html`, `light-blog.html`
- Current Theme: Twenty Fifteen (will migrate to Web Identity theme in Phase 5)

### Pop-Art Design Elements (For WordPress Theme)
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

1. Approve or adjust this plan.
2. Begin with color/typography tokens and base layouts.
3. Document every major decision in `design-journal.md` as you go.
4. After Phase 1-3 complete, plan WordPress theme development.

---

**Last Updated:** December 13, 2025
