# Web Identity Design Journal

A narrative record of design decisions, component choices, and visual identity evolution for my web projects.

## Purpose

This document captures the **why** behind design decisions, not just the **what**. As I build components and refine the visual identity, I'll document:
- What Bootstrap components I chose
- Why I chose them over alternatives
- How I customized them
- What problems they solve
- Lessons learned from using them

## Format

Each entry follows the pattern:
- **Date**: When the decision was made
- **Context**: What I was building / problem I was solving
- **Decision**: What component or pattern I chose
- **Rationale**: Why this choice
- **Implementation**: How I customized it
- **Outcome**: How it worked in practice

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

## Component Entries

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

