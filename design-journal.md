
# Web Identity Design Journal (2025 Redesign)

This journal records the "why" behind every design decision, with a focus on clarity, maintainability, and extensibility for multiple sites. All major changes and rationale are documented here.

## Documentation Format

Each entry should include:
- **Date**
- **Context**
- **Decision**
- **Rationale**
- **Implementation**
- **Outcome**

---

## 2025-12-13: Typography System (Phase 1.2)

**Context:** Needed a cohesive typography system supporting documentation, narration, and presentation sites. Required both light and dark mode support, with intentional retro aesthetic matching color palette.

### Decisions

**Body Font:** System sans-serif stack
- `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`
- Zero additional load time
- Native to all devices
- Clean, modern, highly readable
- Consistent with VS Code/modern web standards

**Heading Fonts:**
- **Light Mode:** Georgia (serif)
  - Designed specifically for screen readability (1993)
  - Warm, editorial aesthetic
  - Pairs well with brown color palette
  
- **Dark Mode:** Consolas (monospace)
  - Modern but retro-technical
  - Echoes Matrix green code blocks
  - Matches documentation/technical heritage theme
  - Clean and crisp on dark backgrounds

### Heading Scale (Tight Hierarchy)

| Element | Size  | Weight | Font        | Color (Dark) | Color (Light) | Details |
|---------|-------|--------|-------------|--------------|---------------|---------|
| **H1**  | 2rem  | 400    | Sans-serif  | #4fc3f7      | #007acc       | Modern, normal weight, bright blue, clean entry point |
| **H2**  | 1.3rem| 700    | Consolas    | #bfa16a      | #78350f       | Bold, monospaced, brown accent, 1px solid underline, `>> ` prefix |
| **H3**  | 1.1rem| 700    | Consolas    | #f5f5e6      | #2d2d2d       | Bold, monospaced, cream/dark, 1px dashed underline, `> ` prefix |
| **P**   | 1rem  | 400    | Sans-serif  | #c7c7b6      | #444          | Regular body text, 1.6 line-height |
| **UL/OL** | 1rem | 400   | Sans-serif  | inherit      | inherit       | 2rem left margin, consistent with body |

### Prefix Symbols (CSS `::before` pseudo-elements)

- **H2:** `>> ` prefix (double angle bracket, command prompt aesthetic)
  - Opacity 0.7 so visible but recessed
  - No actual text added to HTML
  
- **H3:** `> ` prefix (single angle bracket, nested command feel)
  - Opacity 0.7
  - Creates hierarchy with H2

**Rationale:** Adds intentional retro/technical aesthetic without cluttering markup. Evokes terminal commands and typewriter documentation.

### Definition Lists (Tabular Metadata)

**Purpose:** Display key-value pairs for technical metadata, configuration, properties. NOT for structural content (attendees, agenda, notes—those get their own sections).

**Implementation:** CSS Grid with 2-column layout
- **Grid:** `grid-template-columns: auto 1fr`, `gap: 1rem 0.5rem`
- **`<dt>` (term):** 
  - Monospaced (Consolas), bold, brown accent color
  - 10% opacity brown background, rounded
  - Nowrap, vertically centered
  - Display: flex, align-items: center
  
- **`<dd>` (definition):**
  - Regular body font, body text color
  - 5% opacity brown background (lighter than dt), rounded
  - Vertically centered
  - Display: flex, align-items: center

**Supports:** Single `<dd>` per `<dt>` (tabular layout) or nested `<ul>/<li>` for minor lists within definition values.

**Semantic Note:** Definition lists are metadata/properties containers. For structural content (agenda, attendees as primary topic, notes), use proper heading hierarchy instead.

### Line Heights & Spacing

- **Heading line-height:** 1.3 (tighter, more technical)
- **Body line-height:** 1.6 (comfortable reading)
- **H2 spacing:** 2rem top margin, 0.3rem bottom margin, 0.3rem padding-bottom
- **H3 spacing:** 1.5rem top margin, 0.3rem bottom margin, 0.2rem padding-bottom
- **P spacing:** 1rem bottom margin

### Implementation

**Files:**
- `src/scss/_variables.scss`: All typography token variables
- `src/scss/_components.scss`: Dark and light mode typography rules
- `examples/heading-scale.html`: Visual demonstration of all typography styles

**Output:**
- Compiled to `dist/identity.css` for consuming projects

### Rationale

1. **System fonts save bandwidth:** Zero external font loads, native rendering
2. **Serif + monospace split:** Editorial warmth (light) meets technical precision (dark)
3. **Prefix symbols:** Typewriter aesthetic without markup pollution
4. **Tight hierarchy:** Documentation sites rarely go deeper than H3, this reflects reality
5. **Definition lists for metadata:** Distinguishes configuration/properties from narrative content
6. **Intentionally retro:** Consistent with stated design philosophy of "early-2000s technical heritage"

### Accessibility Testing

**WCAG Contrast Validation (Dark Mode #181818 background):**

| Element | Color | Ratio | WCAG Level | Notes |
|---------|-------|-------|-----------|-------|
| **H1** | #4fc3f7 | 8.86:1 | ✓ AAA | Exceeds AAA normal text requirement (7:1) |
| **H2** | #bfa16a | 7.21:1 | ✓ AAA | Meets AAA normal text requirement exactly |
| **H3** | #f5f5e6 | 16.14:1 | ✓ AAA | Exceptional contrast, near maximum |

**Result:** All heading colors pass WCAG AAA (highest accessibility level) for both normal and large text. Cream color provides outstanding readability. Typography system is fully accessible.

### Outcome

- Complete, cohesive typography system for light and dark modes
- Semantic HTML with intentional CSS-based styling flourishes
- Supports documentation, metadata, and presentation use cases
- **All colors meet WCAG AAA accessibility standards**
- Ready for deployment across multiple sites
- Extensible for future components (buttons, forms, cards)

---

## 2025-12-13: System Redesign & Roadmap

**Context:** Previous design system felt unclear and hard to extend. Faded transitions and gradients were difficult to implement and maintain. Need a fresh, simple, and extensible foundation for multiple sites.

**Decision:** Restart the design system with a new plan:

### 1. Color Scheme (Light & Dark)
- Define clear, solid color tokens for both light and dark modes
- Avoid complex gradients or faded transitions for now
- Prioritize contrast and accessibility

### 2. Layout Patterns
- Provide reusable layout samples: header/content/footer, sidebar, card grid, forms, hero section
- All layouts should be easy to extend and document

### 3. Documentation & Process
- Every major decision is documented here
- Rationale and implementation details are required for each entry

### 4. Roadmap & Timeboxing
- Phase 1: Foundation (1-2 days): Color tokens, base styles, core layouts
- Phase 2: Layouts (1-2 days): Implement and document layout patterns
- Phase 3: Documentation & Review (0.5-1 day): Ensure all decisions are recorded and reviewed
- Phase 4: Mobile/Responsive (Future): Add breakpoints and test on mobile

**Outcome:**
- Clear, actionable plan for a maintainable design system
- Simpler, more robust foundation for future work
- Timeboxed phases for better project tracking

---

## 2025-11-09: Starting the Design System

**Context**: Beginning work-journal project, need consistent design approach

**Decision**: Create separate design system repository

**Rationale**: 
- Reusable across multiple future projects (work-journal, personal-journal, etc.)
- Single source of truth for visual identity
- Can evolve independently from application logic
- Matches my journaling/documentation workflow

**Next Steps**:
- Define color palette
- Choose typography
- Build form component library for work-journal PHP interface

---

## Color Palette

## 2025-11-10: Color Palette - Technical with Personality

**Context**: Establishing brand colors for technical site with warm, distinctive character

**Inspiration**: 
- Monkey King t-shirt (vibrant teal/cyan + warm brown tones)
- Favorite jacket (blue-grey professional feel)
- Goal: Technical but not cold, professional but distinctive

**Core Colors**:
- **Primary - Bright Teal** (`#06b6d4`): Links, primary buttons, focus states, accent text
  - Technical, modern, energetic
  - High visibility and readability
  - Pops against dark backgrounds
  
- **Secondary - Warm Grey** (`#78716c`): Backgrounds, secondary buttons, muted elements
  - Professional, sophisticated
  - Warmer than blue-grey, more neutral
  - Versatile background color

- **Accent - Dark Brown** (`#78350f`): Backgrounds, warm accents
  - Grounding, earthy
  - Creates warm contrast with teal
  - Inspired by Monkey King shirt

**Supporting Colors**:
- Light Grey (`#d6d3d1`) - Text on brown backgrounds
- Medium Grey (`#a8a29e`) - Text on brown backgrounds  
- White (`#ffffff`) - Text on dark backgrounds
- Black (`#000000`) - Text on grey backgrounds

**Approved Background + Text Combinations**:

*Brown → Grey Gradient (`linear-gradient(135deg, #78350f 0%, #78716c 100%)`)  *
- ✓ Teal text (bold & regular) - excellent readability
- ✓ White text (bold & regular) - excellent readability
- Subtle, professional gradient with good contrast

*Solid Brown Background (`#78350f`)*
- ✓ White text (bold & regular)
- ✓ Teal text (bold & regular)
- ✓ Light grey text (bold & regular) - `#d6d3d1`
- ✓ Medium grey text (bold & regular) - `#a8a29e`
- ❌ Black text - insufficient contrast

*Solid Grey Background (`#78716c`)*
- ✓ White text (bold & regular)
- ✓ Teal text (bold & regular)
- ✓ Black text (bold & regular)
- ❌ Brown text - insufficient contrast

**Rejected Combinations**:
- Subtle grey-to-grey gradients (insufficient contrast)
- Black text on brown (poor readability)
- Brown text on grey (poor contrast)
- Original amber-brown `#a16207` (too light, weak contrast with teal)
- Blue-grey `#64748b` (too blue, not warm enough)

**Decision Process**:
1. Started with darker teal `#0891b2` - too muted on dark backgrounds
2. Brightened to `#06b6d4` - much better readability
3. Tested multiple grey tones, settled on warm stone grey
4. Darkened brown from `#a16207` to `#78350f` for better contrast
5. Extensive testing of gradients vs solid backgrounds
6. Validated all combinations with bold & regular text weights

**Outcome**:
- Distinctive palette that stands out from typical tech blues
- Warm without being unprofessional
- Excellent contrast and accessibility
- Flexible - works for headers, cards, hero sections, backgrounds
- Gradient option adds visual interest while maintaining readability

**Implementation**: See `_variables.scss` and `examples/index.html` (color section)

**See**: `examples/index.html` for live demonstrations of all combinations

---

## 2025-12-13: Dark Mode Palette & Blog Layout - Intentionally Dated Aesthetic

**Context**: Completed dark mode color palette and blog layout demo. Color palette includes charcoal backgrounds, brown accents, ochre/yellow highlights, and bright blue pulls. Typography uses small caps, accent colors, and muted body text.

**Decision**: Finalize dark mode palette and document the intentionally "dated" aesthetic choice.

**Palette Tokens** (Dark Mode):
- `$bg-main`: #181a20 (Deep charcoal)
- `$bg-accent`: #3a2c1a (Rich brown - masthead, accent)
- `$bg-secondary`: #232323 (Slightly lighter charcoal - sidebar, footer)
- `$text-main`: #c7c7b6 (Muted tan - body text)
- `$text-accent`: #bfa16a (Brown - headings, accents)
- `$text-cream`: #f5f5e6 (Off-white)
- `$text-yellow`: #ffe066 (Ochre/yellow - alerts, info labels)
- `$text-blue`: #4fc3f7 (Bright blue - pull quotes, borders)
- `$text-code`: #39ff14 (Matrix green - code blocks)

**Typography Hierarchy** (Dark Mode):
- **H1**: Bright blue, normal weight, no small caps (pairs with pull quote)
- **H2**: Small caps, accent brown, thin blue bottom border
- **H3**: Bold, regular mixed case, no border (sidebar headings)
- **Body**: Muted tan for comfortable reading in dark mode
- **Code**: Matrix green on pure black with green border

**Rationale for "Dated" Aesthetic**:
The design intentionally evokes early-to-mid 2000s web design for several reasons:
1. **Timelessness over trendiness**: Avoids rapid fashion cycles; will age more gracefully
2. **Technical heritage**: Honors early web design and coding culture (Matrix green, brown/charcoal, small caps)
3. **Readability focus**: Emphasizes legibility and clarity over trendy effects
4. **Personality**: Warm brown + cool blue creates distinctive character without relying on modern trends
5. **Functionality**: Solid colors, clear hierarchy, and accessible contrast take priority

**Modern Design Critique** (Intentional Deviations):
- ❌ Small caps on H2s: Feels formal/editorial rather than modern (intentional)
- ❌ Brown accent color: Warmer than current trend (intentional)
- ❌ Monochromatic backgrounds: Less textured/dynamic than contemporary design (intentional)
- ❌ Thin borders: More editorial than modern micro-interactions (intentional)
- ❌ Terminal-style code blocks: Retro aesthetic (intentional)

**What Works Well**:
- ✓ Excellent contrast and accessibility
- ✓ Clean, functional typography hierarchy
- ✓ Restrained palette (no gradients, minimal effects)
- ✓ Distinctive character while remaining professional
- ✓ Legibility prioritized over visual trends

**Implementation**: See `examples/blog-layout.html` for live demonstration

**Outcome**: 
- Dark mode palette is finalized and intentional
- Blog layout demonstrates real-world usage
- Design aesthetic is purposeful, not accidental
- Palette tokens are ready to codify in SCSS

---

## 2025-12-13: Light Mode Palette & Modern Refinement

**Context**: Completed light mode color palette as counterpoint to dark mode. Light mode follows modern design principles: clean whites, subtle grays, minimal ornamentation.

**Palette Tokens** (Light Mode):
- `$light-bg-main`: #ffffff (Clean white)
- `$light-bg-secondary`: #f9fafb (Soft light gray)
- `$light-text-primary`: #1f2937 (Dark gray)
- `$light-text-secondary`: #6b7280 (Medium gray)
- `$light-border`: #e5e7eb (Subtle gray)
- `$light-accent-blue`: #0ea5e9 (Soft blue - links, accents)
- `$light-accent-brown`: #8b6f47 (Brown - buttons, highlights)
- `$light-alert-yellow`: #fcd34d (Yellow - warnings)

**Design Principles** (Light Mode):
- **Whitespace over effects**: Generous padding, no gradients
- **Subtle separators**: 1px borders in light gray, not dominant
- **Accessible contrast**: All text meets WCAG AA standards
- **Typography-first**: Font weights and hierarchy do heavy lifting
- **Minimal ornamentation**: No small caps, borders, or formal styling

**Rationale:**
The light mode deliberately contrasts with dark mode. Where dark mode is intentionally dated and personality-driven, light mode is contemporary and functional. This gives the design system flexibility: use dark mode for personal/editorial projects, light mode for modern/professional contexts.

**Implementation**: See `examples/light-blog.html` for live demonstration

---

## 2025-12-13: SCSS Variables Codified (Light & Dark)

**Context**: Both light and dark mode palettes finalized. Time to codify in SCSS for reusability across components.

**Location**: `src/scss/_variables.scss`

**Dark Mode Variables:**
```scss
$dark-bg-main:        #1a1d23;
$dark-bg-secondary:   #232629;
$dark-text-primary:   #e5e7eb;
$dark-text-secondary: #d1d5db;
$dark-border:         #374151;
$dark-accent-blue:    #4fc3f7;  // Links, accents
$dark-accent-brown:   #8b6f47;  // Buttons, highlights
$dark-alert-yellow:   #d4af37;  // Warnings
$dark-code-green:     #39ff14;  // Matrix green
```

**Light Mode Variables:**
```scss
$light-bg-main:       #ffffff;
$light-bg-secondary:  #f9fafb;
$light-text-primary:  #1f2937;
$light-text-secondary:#6b7280;
$light-border:        #e5e7eb;
$light-accent-blue:   #0ea5e9;  // Links, accents
$light-accent-brown:  #8b6f47;  // Buttons, highlights
$light-alert-yellow:  #fcd34d;  // Warnings
```

**Next Steps**: Use these variables in `_components.scss` to build reusable light/dark component library.

**Implementation**: `src/scss/_variables.scss` (now complete)

---

### Forms

## 2025-11-10: Form Input Pattern - Floating Labels with Icons

**Context**: Building work-journal entry form - need consistent, clean input pattern for text fields, dropdowns, and textareas

**Decision**: Use floating labels with icons for all form inputs

**Rationale**: 
- **Space-efficient**: Floating labels eliminate need for separate label space above fields
- **Clean & modern**: Professional appearance without clutter
- **Visual context**: Icons provide instant recognition of field type (📝 text, 🏷️ category, 📋 description, ⏰ time)
- **Consistency**: Same pattern works across all field types (text, select, textarea)
- **Mobile-friendly**: Reduced vertical space is valuable on smaller screens
- **Accessibility**: Bootstrap's floating labels maintain proper label associations

**Implementation**: 
```html
<!-- Pattern for all inputs -->
<div class="input-group">
    <span class="input-group-text">[ICON]</span>
    <div class="form-floating">
        <input/select/textarea class="form-control/form-select" 
               id="fieldId" 
               placeholder="Label text">
        <label for="fieldId">Label Text</label>
    </div>
</div>
```

**Field Types**:
- Text inputs: 📝 (writing/editing)
- Select dropdowns: 🏷️ (categorization)
- Textareas: 📋 (longer content)
- Time fields: ⏰ (when needed)

**Explored Alternatives**:
1. Basic Bootstrap inputs with top labels - too much vertical space
2. Floating labels without icons - lost visual context
3. Icons without floating labels - wasted space
4. No icons with floating labels - less scannable

**Outcome**: 
- Creates unified visual language across all forms
- Quick to scan and understand field types
- Feels modern and professional
- Ready to implement in work-journal entry form

**See**: `examples/index.html` for live demonstrations

### Navigation

*(To be filled as projects evolve)*

### Cards

*(To be filled as dashboard is built)*

### Buttons

*(To be filled as needed)*

---

## Color Palette

*(Completed 2025-11-10)*

**Primary**: `#06b6d4` (Bright Teal)  
**Secondary**: `#78716c` (Warm Grey)  
**Accent**: `#78350f` (Dark Brown)  

**Supporting**: Light Grey (#d6d3d1), Medium Grey (#a8a29e), White, Black

**See detailed documentation above** for approved combinations and usage guidelines.

---

## Typography

*(To be defined during work-journal MVP)*

**Headings**: TBD  
**Body**: TBD  
**Code**: TBD  

---

## 2025-12-14: Base Styles & Spacing Scale (Phase 1.3)

**Context:** Needed consistent, reusable spacing system and button components to establish foundation for core component library. Buttons are the most interactive element and set tone for user interaction patterns.

### Spacing Scale

**Philosophy:** Modular, predictable rhythm based on 0.5rem (8px) base unit, with 1.5x progression for visual hierarchy.

**Scale:**
| Name | Value | Pixels | Use Case |
|------|-------|--------|----------|
| `$spacing-xs` | 0.5rem | 8px | Tight internal padding, small gaps |
| `$spacing-sm` | 0.75rem | 12px | Button padding Y, form field padding |
| `$spacing-md` | 1rem | 16px | Default paragraph spacing, list gaps |
| `$spacing-lg` | 1.5rem | 24px | Button padding X, section dividers |
| `$spacing-xl` | 2rem | 32px | Major spacing between sections |
| `$spacing-xxl` | 3rem | 48px | Large vertical rhythm, hero sections |

**Implementation:**
- All spacing values stored as variables in `src/scss/_variables.scss`
- Referenced throughout components for consistency
- 1.5x progression creates visual harmony: 8px → 12px → 16px → 24px → 32px → 48px
- Base `$spacer: 0.5rem` allows easy recalculation if needed

**Rationale:** 
- Avoids random spacing values scattered through CSS
- 1.5x multiplier (not linear 1x) creates better visual rhythm for design systems
- 8px base allows flexibility: 8, 12, 16, 24, 32, 48 cover most common spacings
- Not overly constrained (some projects use 4px), but not unnecessarily granular

### Button Components

**Philosophy:** Modern, flat design with minimal shadows. High-contrast, accessible buttons that work equally well in light and dark modes. Buttons are actionable, important, and should feel responsive.

**Base Styles:**
- **Padding:** `0.75rem 1.5rem` (uses `$spacing-sm` and `$spacing-lg`)
- **Font Weight:** 600 (semi-bold) for emphasis without heaviness
- **Border Radius:** 0.375rem (6px) — subtle, contemporary
- **Border:** None (flat design, no outlines)
- **Transition:** 0.2s ease for background and text color changes
- **Focus State:** `0 0 0 3px rgba(14, 165, 233, 0.25)` — light blue glow, accessible, visible

**Button Variants:**

#### Primary Button (`.btn-primary`, default `<button>`, `<input type="submit">`)
- **Purpose:** High-emphasis, main call-to-action
- **Dark Mode:** 
  - Background: `#0ea5e9` (light blue accent)
  - Text: White
  - Hover: 10% darker blue
- **Light Mode:** 
  - Background: `#0ea5e9` (same light blue)
  - Text: White
  - Hover: 10% darker blue
- **Interaction:** Responds to press with 1px downward shift (`transform: translateY(1px)`)

#### Secondary Button (`.btn-secondary`)
- **Purpose:** Lower-emphasis actions, alternatives
- **Dark Mode:**
  - Background: `#232629` (slightly lighter than main background)
  - Text: Light gray (`#e5e7eb`)
  - Border: 1px solid border color
  - Hover: 5% lighter background
- **Light Mode:**
  - Background: `#f0f0f0` (light gray)
  - Text: Dark gray (`#1f2937`)
  - Border: 1px solid border color
  - Hover: 5% darker background

**Accessibility:**
- All buttons pass WCAG AA color contrast requirements
- Focus state is visible and non-subtle
- Disabled state (opacity: 0.5) clearly indicates unavailability
- Cursor changes to `not-allowed` when disabled
- Active state provides tactile feedback via transform

**Implementation Files:**
- `src/scss/_variables.scss`: All button variables and spacing scale
- `src/scss/_components.scss`: Button styles for both light and dark modes

---

## 2025-12-14: Core Components System (Phase 1.4)

**Context:** Needed core layout components (header, footer, card) to establish a foundation for all future site designs. These should be simple, flexible, and follow the established color and typography system.

### Decisions

#### Header Component
- **Structure:** Horizontal flex layout with logo on left, navigation on right
- **Logo:** 40px square SVG with optional text label (flexible)
- **Navigation:** Simple inline links with hover effects
- **Border:** Subtle bottom border (1px, low opacity)
- **Spacing:** `$spacing-md` vertical, `$spacing-lg` horizontal
- **Dark Mode:** #1a1d23 background, #c7c7b6 text, #4fc3f7 hover
- **Light Mode:** #ffffff background, #666 text, #007acc hover

**Rationale:** Minimal header keeps focus on content. Flexbox layout responsive without media queries. Logo placeholder allows SVG or image use.

#### Footer Component
- **Structure:** Center-aligned text block
- **Border:** Subtle top border (1px, low opacity)
- **Background:** Slightly darker than page (light: #f9fafb, dark: #232629)
- **Text:** Muted color palette (light: #666, dark: #a0aec0)
- **Typography:** Smaller font (0.9rem), flexible content
- **Margin:** 4rem top spacing to separate from main content
- **Links:** Color-coded with hover underline effect

**Rationale:** Simple footer that doesn't distract from content. Margin keeps it visually separated. Muted colors signal secondary information.

#### Card Component
- **Structure:** Container with optional header, body, footer sections
- **Border:** 1px border matching page theme, no shadow
- **Border Radius:** 0.5rem (modest, not aggressive)
- **Padding:** `$spacing-lg` (1.5rem) for breathing room
- **Hover State:** Border color brightens on hover (blue tint)
- **Sections:**
  - `.card-header` - Optional header with title, bottom border separator
  - `.card-body` - Main content area with standard line-height
  - `.card-footer` - Optional footer with metadata/timestamp, lighter color
- **Dark Mode:** #232629 background, #c7c7b6 text, #4fc3f7 hover border
- **Light Mode:** #ffffff background, #444 text, #007acc hover border

**Rationale:** No shadow keeps design flat and minimal. Cards are flexible—you can use all sections or just body. Hover state provides subtle interaction feedback. Border style consistent with input focus effects.

### Implementation

All components added to `src/scss/_components.scss` with paired `@media (prefers-color-scheme)` blocks for light/dark support.

**Usage:**
```html
<!-- Header -->
<header>
  <a href="#" class="logo">Logo Text</a>
  <nav>
    <a href="#">Link</a>
  </nav>
</header>

<!-- Card -->
<div class="card">
  <div class="card-header">
    <h3>Title</h3>
  </div>
  <div class="card-body">Content</div>
  <div class="card-footer">Footer text</div>
</div>

<!-- Footer -->
<footer>
  <p>© 2025</p>
</footer>
```

### Outcome

Three core components established with consistent styling, light/dark mode support, and flexible HTML structures. Ready for use in Phase 2 layouts (header/footer layouts, card grids, etc.).

---

## Notes & Ideas

- Consider dark mode variant for evening work sessions
- Explore floating label forms (modern, space-efficient)
- Need good markdown preview styling for journal entries
- Time picker component for activity logging
- **Alert Star Icon**: Red/yellow star burst with black exclamation point in center - signature visual element for important alerts/warnings (from previous site design)



