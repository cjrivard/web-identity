# Web Identity

Personal Bootstrap theme and component library for Chris Rivard's web projects.

## Purpose

This repository contains a shared design system used across multiple projects:
- **work-journal**: Daily work activity tracking and time reporting
- **personal-journal** (future): Personal project and learning documentation
- **Other projects**: Any web interface needing consistent branding

## Philosophy

- **Bootstrap-based**: Builds on Bootstrap 5 framework
- **Customized**: Brand colors, fonts, spacing tailored to personal preference
- **Documented**: Design decisions narrated in `design-journal.md`
- **Reusable**: Components designed for cross-project use
- **Maintainable**: Single source of truth for visual identity

## Structure

```
web-identity/
├── src/
│   ├── scss/              # Source SCSS files
│   └── components/        # HTML component examples
├── dist/                  # Compiled CSS for production
├── examples/              # Full-page examples
├── design-journal.md      # Design decision narrative
└── README.md              # This file
```

## Usage

### Installation & Setup
1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Build the theme**:
   ```bash
   npm run build        # One-time build
   npm run watch        # Watch mode for development
   npm run build:min    # Minified for production
   ```

3. **View component gallery**:
   - Open `examples/index.html` in your browser
   - See all components and styles

### Quick Start
1. Link to compiled CSS in your project:
   ```html
   <link rel="stylesheet" href="../web-identity/dist/identity.css">
   ```

### Development
1. Make changes in `src/scss/`
2. Compile: `npm run build`
3. Copy `dist/identity.css` to your project
4. Test in your project
5. Commit changes to both repos

### Customization Workflow
1. **Edit variables**: Customize `src/scss/_variables.scss` (colors, fonts, spacing)
2. **Add components**: Create styles in `src/scss/_components.scss`
3. **Document decisions**: Add entry to `design-journal.md` explaining why
4. **Create examples**: Add HTML examples to `src/components/`
5. **Update gallery**: Add to `examples/index.html` for visual reference

## Getting Started with Work-Journal

To use this theme in the work-journal project:

```html
<!-- In your PHP/HTML files -->
<link rel="stylesheet" href="../web-identity/dist/identity.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js">
```

**Folder structure**:
```
@github/
├── work-journal/
│   └── web/
│       ├── index.php       # Uses theme
│       └── css/
│           └── identity.css # Copied from ../web-identity/dist/
└── web-identity/           # This repo
    └── dist/
        └── identity.css    # Source of truth
```

## Project Management & Time Tracking

See **`TIME-REPORTING.md`** for detailed tracking of estimated vs. actual time per PBI.

This ledger is essential for:
- Calibrating future estimates
- Understanding AI pair-programming patterns
- Identifying scope creep and iteration depth
- Improving estimation accuracy across different work types

## Design Principles

- **Clean & Modern**: Minimal, focused interfaces
- **Accessible**: WCAG 2.1 AA compliance
- **Mobile-first**: Responsive by default
- **Fast**: Optimized for performance
- **Consistent**: Predictable patterns across projects

## Projects Using This Theme

- [work-journal](https://github.com/cjrivard/work-journal) - Work activity tracking system

## Future Enhancements

- [ ] Publish as npm package
- [ ] Add dark mode variant
- [ ] Create Figma design file
- [ ] Build component showcase site (GitHub Pages)

---

**Version**: 0.1.0 (MVP)  
**Last Updated**: November 9, 2025
