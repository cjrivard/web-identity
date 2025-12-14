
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

## Notes & Ideas

- Consider dark mode variant for evening work sessions
- Explore floating label forms (modern, space-efficient)
- Need good markdown preview styling for journal entries
- Time picker component for activity logging
- **Alert Star Icon**: Red/yellow star burst with black exclamation point in center - signature visual element for important alerts/warnings (from previous site design)

