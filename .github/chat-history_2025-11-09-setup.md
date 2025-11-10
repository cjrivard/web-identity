# Web Identity Setup Session - November 9, 2025

## Context

Created separate design system repository to support multiple journal projects (work-journal, future personal-journal, etc.)

## Discussion Summary

**Question**: How to collect Bootstrap elements and develop consistent identity across websites?

**Decision**: Create separate `web-identity` repository as shared design system

**Rationale**:
- Reusable across multiple projects
- Independent versioning from application logic
- Matches narrative documentation workflow
- Minimal refactoring needed for future projects (5-15%)
- Can clone work-journal → personal-journal with just config changes

## Architecture Decision

**Chosen**: Option 1 - Separate Repository (not submodule, not monorepo)

**Workspace Structure**:
```
1-Projects/@github/
├── work-journal/          # Work activities tracking
│   └── Uses web-identity theme
├── web-identity/          # Shared design system (THIS REPO)
│   ├── theme/
│   ├── components/
│   └── design-journal.md
└── personal-journal/      # Future: Personal projects tracking
    └── Uses web-identity theme
```

## Initial Scaffold

**Files Created**:
- `README.md` - Project overview and usage
- `design-journal.md` - Narrative design decisions
- `package.json` - Build scripts for SCSS
- `.gitignore` - Standard ignores
- `src/scss/` - Bootstrap customization structure
- `src/components/` - Component library
- `examples/index.html` - Component gallery
- `dist/` - Compiled CSS output directory

## Next Steps (After Initial Setup)

### 1. Install Dependencies
```bash
cd C:\Users\chris\OneDrive\Documents\1-Projects\@github\web-identity
npm install
```

This installs:
- `sass` - SCSS compiler
- `bootstrap` - Base framework

### 2. Build the Theme
```bash
# One-time build
npm run build

# Watch mode for development
npm run watch
```

Compiles `src/scss/identity.scss` → `dist/identity.css`

### 3. Customize Bootstrap Variables

Edit `src/scss/_variables.scss`:

```scss
// Uncomment and customize as you build work-journal form
$primary:       #0066cc;  // Your brand blue
$font-family-sans-serif: "Segoe UI", Roboto, sans-serif;
$border-radius: .375rem;
```

### 4. Use in Work-Journal

In work-journal PHP files:
```html
<link rel="stylesheet" href="../web-identity/dist/identity.css">
```

### 5. Development Workflow

1. **Design component in work-journal context**
   - Build form field, card, etc. in work-journal
   - Test functionality

2. **Extract to web-identity**
   - Add SCSS to `src/scss/_components.scss`
   - Create HTML example in `src/components/`
   - Document in `design-journal.md`

3. **Document the "why"**
   ```markdown
   ## 2025-11-15: Floating Label Forms
   
   **Context**: Building work-journal entry form
   **Decision**: Use Bootstrap floating labels
   **Rationale**: Clean, modern, space-efficient
   **Implementation**: Custom focus color, added icons
   **Outcome**: Works great on mobile
   ```

4. **Rebuild and test**
   ```bash
   npm run build
   # Copy dist/identity.css to work-journal
   # Test in work-journal
   ```

5. **Commit to both repos**
   - Commit component to web-identity
   - Commit usage to work-journal

## Future Evolution

### Phase 1 (Current - MVP)
- Build work-journal form components
- Document in design-journal.md
- Simple copy workflow for CSS

### Phase 2 (After MVP Validated)
- Clone work-journal → personal-journal
- Minimal config changes needed (5-15% refactoring)
- Both use same web-identity theme

### Phase 3 (Optional - Later)
- Extract common journal engine
- Publish web-identity as npm package
- Add dark mode variant
- Create component showcase on GitHub Pages

## Key Principles

- **Narrative Documentation**: Document decisions in design-journal.md with context
- **Bootstrap-based**: Build on Bootstrap 5, customize thoughtfully
- **Reusable First**: Design components for cross-project use
- **Simple Workflow**: Copy CSS for now, sophisticate later if needed
- **Version Control**: Both repos tracked separately

## Connection to Work-Journal

Work-journal will reference this theme in its documentation:

```markdown
## Design System
- Uses `web-identity` theme (separate repo: github.com/cjrivard/web-identity)
- Theme CSS: `web/css/theme.css` (copied from web-identity/dist/)
- Bootstrap customizations documented in web-identity/design-journal.md
- Update theme: compile in web-identity, copy to work-journal
```

## Commands Reference

```bash
# Install dependencies
npm install

# Build CSS (one-time)
npm run build

# Build minified CSS
npm run build:min

# Watch for changes (development)
npm run watch

# View component gallery
# Open examples/index.html in browser
```

## GitHub Setup (When Ready)

```bash
# Create GitHub repo (via GitHub.com UI)
# Then connect local repo:
git remote add origin https://github.com/cjrivard/web-identity.git
git branch -M main
git push -u origin main
```

## Notes

- Theme is Bootstrap 5 based
- SCSS compilation via `sass` package
- Components documented as built
- Design decisions captured narratively
- Independent of work-journal application logic
- Minimal future refactoring for additional projects

---

**Repository**: https://github.com/cjrivard/web-identity (to be created)  
**Related Project**: https://github.com/cjrivard/work-journal  
**Session Date**: November 9, 2025  
**Initial Commit**: f6602f1
