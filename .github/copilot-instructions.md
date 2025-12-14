# Copilot Instructions for AI Agents

## Project Overview
- **Web Identity** is a Bootstrap 5-based design system for consistent branding across Chris Rivard's web projects.
- Used by projects like `work-journal` and intended for reuse in future apps.
- All design decisions and rationale are documented in `design-journal.md`.

## Architecture & Structure
- **SCSS Source:** `src/scss/` contains all source styles. Edit here for any changes.
- **Component Examples:** `src/components/` holds HTML snippets and usage examples.
- **Compiled Output:** `dist/identity.css` is the build artifact to use in consuming projects.
- **Gallery:** `examples/index.html` visually demonstrates all components and color tokens.

## Key Workflows
- **Build:**
  - `npm run build` — Compile SCSS to CSS (one-time build)
  - `npm run watch` — Watch for changes during development
  - `npm run build:min` — Minified CSS for production
- **Development:**
  1. Edit SCSS in `src/scss/`
  2. Run build command
  3. Copy `dist/identity.css` to consuming project if needed
  4. Test changes in `examples/index.html` or downstream project
- **Customization:**
  - Change colors, fonts, spacing in `src/scss/_variables.scss`
  - Add new components in `src/scss/_components.scss` and document in `design-journal.md`
  - Add HTML examples in `src/components/` and update `examples/index.html`

## Project Conventions
- **Document all design decisions** in `design-journal.md` (see format at top of file).
- **Color palette and accessibility**: Use only approved color/text combos from the journal.
- **Component structure:** Keep SCSS modular and reusable; avoid project-specific hacks.
- **No JavaScript**: This repo is CSS/HTML only; JS is handled by consuming projects.

## Integration Points
- **Consuming projects** should link to `dist/identity.css` after Bootstrap 5 CSS.
- **No direct NPM package yet**; copy CSS manually for now.
- **See `README.md` for folder structure and usage examples.**

## Examples
- To add a new button style:
  1. Add SCSS in `src/scss/_components.scss`
  2. Document rationale in `design-journal.md`
  3. Add example HTML in `src/components/forms/` and update `examples/index.html`

---
For any new pattern, always:
- Document the "why" in `design-journal.md`
- Provide a visual example in `examples/index.html`
- Follow the color and accessibility rules from the journal
