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
