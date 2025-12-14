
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

---

## Timeboxing Estimate

| Task                        | Est. Time |
|-----------------------------|-----------|
| Color & base styles         | 1 day     |
| Layout components           | 1 day     |
| Example pages & docs        | 0.5 day   |
| Review & polish             | 0.5 day   |
| **Total (initial relaunch)**| **2-3 days** |

---

## Next Steps

1. Approve or adjust this plan.
2. Begin with color/typography tokens and base layouts.
3. Document every major decision in `design-journal.md` as you go.

---

**Last Updated:** December 13, 2025
