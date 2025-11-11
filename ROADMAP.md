# Web Identity Roadmap

A structured plan for building a complete, reusable design system.

## Philosophy

Build incrementally, document intentionally, validate through real use (work-journal).

---

## Phase 1: Foundation (Current)
**Goal**: Establish core visual identity and form patterns  
**Status**: In Progress  
**Estimated Time**: 4-6 hours  
**Time Spent**: ~3 hours

### 1.1 Form Components ✅ (~2 hours - COMPLETED)
- [x] Research input patterns (30 min)
- [x] Choose floating labels + icons (30 min)
- [x] Document decision in design-journal.md (20 min)
- [x] Create examples in index.html (40 min)

### 1.2 Color Palette ✅ (~1 hour - COMPLETED)
- [x] Choose primary color (links, primary buttons, active states) (20 min)
- [x] Choose secondary color (secondary buttons, muted elements) (10 min)
- [x] Define success/warning/danger colors (or keep Bootstrap defaults) (10 min)
- [x] Test color accessibility (contrast ratios) (10 min)
- [x] Document color decisions in design-journal.md (5 min)
- [x] Update `_variables.scss` (5 min)

### 1.3 Typography 🔲 (~45 min)
- [ ] Choose body font (system fonts vs. web fonts) (15 min)
- [ ] Choose heading font (same as body or contrasting?) (10 min)
- [ ] Define heading scale (h1-h6 sizes) (5 min)
- [ ] Define font weights used (5 min)
- [ ] Test readability across devices (5 min)
- [ ] Document typography decisions (3 min)
- [ ] Update `_variables.scss` (2 min)

### 1.4 Buttons & Actions 🔲 (~1.5 hours)
- [ ] Define primary button style (15 min)
- [ ] Define secondary button style (10 min)
- [ ] Define tertiary/text button style (if needed) (10 min)
- [ ] Define button sizes (sm, default, lg) (10 min)
- [ ] Define icon button pattern (15 min)
- [ ] Create button examples in index.html (20 min)
- [ ] Document button decisions (10 min)

### 1.5 Spacing & Layout 🔲 (~30 min)
- [ ] Review Bootstrap's spacing scale (or customize) (10 min)
- [ ] Define standard container widths (5 min)
- [ ] Define common component spacing (10 min)
- [ ] Document spacing conventions (5 min)

---

## Phase 2: Component Library
**Goal**: Build reusable components needed for work-journal  
**Status**: Not Started  
**Estimated Time**: 4-5 hours

### 2.1 Cards 🔲 (~45 min)
- [ ] Define card style (borders, shadows, padding) (15 min)
- [ ] Create card examples (basic, with header, with footer) (20 min)
- [ ] Test card responsiveness (5 min)
- [ ] Document card usage patterns (5 min)

### 2.2 Navigation 🔲 (~1 hour)
- [ ] Define nav bar style (if needed) (20 min)
- [ ] Define breadcrumb style (10 min)
- [ ] Define tab navigation (if needed) (15 min)
- [ ] Create navigation examples (10 min)
- [ ] Document navigation patterns (5 min)

### 2.3 Tables 🔲 (~45 min)
- [ ] Define table style (borders, stripes, hover) (15 min)
- [ ] Define responsive table behavior (15 min)
- [ ] Create table examples (10 min)
- [ ] Document table usage (5 min)

### 2.4 Alerts & Messages 🔲 (~45 min)
- [ ] Define alert styles (success, warning, error, info) (15 min)
- [ ] Define toast/notification pattern (if needed) (15 min)
- [ ] Create alert examples (10 min)
- [ ] Document messaging patterns (5 min)
- [ ] **Consider**: Star burst alert icon (red/yellow star + black !) for critical alerts

### 2.5 Modal Dialogs 🔲 (~45 min)
- [ ] Define modal style (if needed) (15 min)
- [ ] Define confirmation dialog pattern (15 min)
- [ ] Create modal examples (10 min)
- [ ] Document modal usage (5 min)

---

## Phase 3: Specialized Components
**Goal**: Build work-journal specific components  
**Status**: Not Started  
**Estimated Time**: 6-8 hours

### 3.1 Time Range Picker 🔲 (~2-3 hours)
- [ ] Research time picker options (native vs. custom) (30 min)
- [ ] Design time range UI (start/end time) (30 min)
- [ ] Handle "ongoing" activities (no end time) (30 min)
- [ ] Calculate duration automatically (20 min)
- [ ] Create working prototype (40 min)
- [ ] Document implementation (10 min)
- [ ] Add to component library (10 min)

### 3.2 Cascading Dropdowns 🔲 (~2-3 hours)
- [ ] Design activity type → metadata field pattern (30 min)
- [ ] Implement dynamic field visibility (45 min)
- [ ] Define configuration structure (20 min)
- [ ] Create working prototype (40 min)
- [ ] Document implementation (10 min)
- [ ] Add to component library (10 min)

### 3.3 Activity Entry Form 🔲 (~2 hours)
- [ ] Combine all form patterns into complete form (30 min)
- [ ] Add form validation (30 min)
- [ ] Add save/cancel actions (20 min)
- [ ] Test mobile experience (20 min)
- [ ] Document complete form pattern (10 min)
- [ ] Add to component library (10 min)

---

## Phase 4: Polish & Refinement
**Goal**: Make it production-ready and well-documented  
**Status**: Not Started  
**Estimated Time**: 3-4 hours

### 4.1 Accessibility 🔲 (~1.5 hours)
- [ ] Review all components for ARIA labels (30 min)
- [ ] Test keyboard navigation (20 min)
- [ ] Test with screen reader (20 min)
- [ ] Fix accessibility issues (15 min)
- [ ] Document accessibility features (5 min)

### 4.2 Responsive Behavior 🔲 (~1 hour)
- [ ] Test all components on mobile (20 min)
- [ ] Test all components on tablet (15 min)
- [ ] Adjust breakpoints if needed (15 min)
- [ ] Document responsive behavior (10 min)

### 4.3 Documentation 🔲 (~1 hour)
- [ ] Complete all design-journal.md entries (20 min)
- [ ] Add code examples to component READMEs (20 min)
- [ ] Create usage guidelines (10 min)
- [ ] Add screenshots to documentation (5 min)
- [ ] Review README.md for completeness (5 min)

### 4.4 Component Gallery 🔲 (~30 min)
- [ ] Organize index.html into logical sections (10 min)
- [ ] Add search/filter capability (if needed) (skip or 30+ min)
- [ ] Add "copy code" buttons (10 min)
- [ ] Consider GitHub Pages deployment (5 min)
- [ ] Make it easy to browse (5 min)

---

## Phase 5: Integration & Validation
**Goal**: Use in work-journal, iterate based on real use  
**Status**: Not Started  
**Estimated Time**: 3-4 hours (+ ongoing iteration)

### 5.1 Work-Journal Integration 🔲 (~2 hours)
- [ ] Copy identity.css to work-journal (5 min)
- [ ] Implement entry form with identity components (45 min)
- [ ] Implement activity list/table (30 min)
- [ ] Implement dashboard cards (20 min)
- [ ] Test complete user flows (15 min)
- [ ] Identify gaps or issues (5 min)

### 5.2 Iteration 🔲 (~1-2 hours, ongoing)
- [ ] Gather feedback from actual use (ongoing)
- [ ] Adjust components based on real needs (30 min)
- [ ] Fix usability issues discovered (30 min)
- [ ] Document lessons learned (10 min)
- [ ] Update component library (20 min)

### 5.3 Refinement 🔲 (~30 min)
- [ ] Optimize CSS file size (if needed) (10 min)
- [ ] Consider critical CSS extraction (optional)
- [ ] Add minified version (5 min)
- [ ] Version the release (v1.0.0) (5 min)
- [ ] Tag in git (5 min)

---

## Phase 6: Future Expansion (Optional)
**Goal**: Extend for additional projects  
**Status**: Future  
**Estimated Time**: Variable (as needed)

### 6.1 Dark Mode 🔲 (~2-3 hours)
- [ ] Define dark mode color palette (30 min)
- [ ] Implement dark mode variants (60 min)
- [ ] Add theme switcher (30 min)
- [ ] Test all components in dark mode (30 min)
- [ ] Document dark mode usage (10 min)

### 6.2 Personal-Journal Theme 🔲 (~1-2 hours)
- [ ] Clone work-journal structure (15 min)
- [ ] Customize colors/branding for personal use (30 min)
- [ ] Document differences from work-journal (10 min)
- [ ] Validate minimal refactoring assumption (30 min)

### 6.3 npm Package (Maybe) 🔲 (~2-3 hours)
- [ ] Prepare for npm publishing (30 min)
- [ ] Write installation docs (30 min)
- [ ] Create versioning strategy (15 min)
- [ ] Publish to npm (30 min)
- [ ] Create changelog process (15 min)

---

## Time Summary

| Phase | Estimated Time | Status |
|-------|---------------|--------|
| Phase 1: Foundation | 4-6 hours | In Progress (2h done) |
| Phase 2: Component Library | 4-5 hours | Not Started |
| Phase 3: Specialized Components | 6-8 hours | Not Started |
| Phase 4: Polish & Refinement | 3-4 hours | Not Started |
| Phase 5: Integration & Validation | 3-4 hours | Not Started |
| Phase 6: Future Expansion | 5-8 hours | Optional |
| **Total (Phases 1-5)** | **20-27 hours** | **Core MVP** |
| **Total (All Phases)** | **25-35 hours** | **Complete** |

**Realistic Schedule Estimates:**
- **Quick MVP** (Phases 1-3 only): ~12-16 hours (2-3 evening sessions)
- **Production Ready** (Phases 1-5): ~20-27 hours (4-6 evening sessions)
- **Complete with extras** (All Phases): ~25-35 hours (6-8 evening sessions)

---

## Current Priority

**Focus**: Phase 1 - Foundation  
**Next Task**: Choose color palette (1.2) - ~1 hour  
**Why**: Colors will inform all subsequent components

**Quick Wins Available:**
- Color palette (1h) ← Do this next
- Typography (45m)
- Complete remaining Phase 1 (2h)

---

## Progress Tracking

- **Total Tasks**: ~90
- **Completed**: 10 (11%)
- **Time Invested**: ~3 hours
- **Time Remaining (MVP)**: ~17-24 hours
- **Current Phase**: 1/6 (Phase 1: 50% complete)
- **Blocked**: None

**Recent Completions (2025-11-10)**:
- ✅ Color Palette defined and tested (~1 hour)
- ✅ Gradient combinations explored
- ✅ Text color combinations validated  
- ✅ Design journal documentation complete

---

## Notes

- Don't build everything before using it - validate through work-journal
- Document decisions, not just implementations
- Keep it simple - add complexity only when needed
- Bootstrap provides 80% - customize the 20% that matters

---

**Last Updated**: November 10, 2025
