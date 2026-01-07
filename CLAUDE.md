# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository Name:** JonathanGBowen.github.io
**Type:** GitHub Pages Personal Website
**Purpose:** Personal website/portfolio hosted on GitHub Pages
**URL:** https://jonathanbowen.github.io (when deployed)

This is a GitHub Pages repository for hosting a personal website. The repository name follows the GitHub Pages convention for user sites: `<username>.github.io`.

## Current Repository State

**Status:** Minimal/Early Stage
**Last Updated:** January 2026

### File Structure
```
JonathanGBowen.github.io/
├── README.md          # Basic repository description
└── CLAUDE.md          # This file - AI assistant documentation
```

The repository currently contains only basic documentation files. The actual website content has not yet been implemented.

## Development Workflows

### GitHub Pages Deployment

GitHub Pages will automatically deploy content from either:
- **Main/master branch** (root directory or `/docs` folder)
- **gh-pages branch** (if configured)

The site will be accessible at: `https://jonathanbowen.github.io`

### Branch Strategy

**Feature Development:**
- Create feature branches with descriptive names
- Claude-created branches follow pattern: `claude/<description>-<sessionId>`
- Always develop on designated feature branches, never directly on main

**Integration:**
- Create pull requests to merge features into main
- Main branch should always be in a deployable state

### Local Development

For testing before deployment:
```bash
# If using Jekyll
bundle exec jekyll serve

# If using plain HTML
python -m http.server 8000
# or
npx serve
```

## Codebase Conventions

### File Organization (Recommended)

When building out the site, follow these conventions:

```
JonathanGBowen.github.io/
├── index.html              # Homepage (required)
├── css/                    # Stylesheets
│   ├── main.css
│   └── responsive.css
├── js/                     # JavaScript files
│   └── main.js
├── images/                 # Image assets
│   ├── profile.jpg
│   └── projects/
├── pages/                  # Additional pages
│   ├── about.html
│   ├── projects.html
│   └── contact.html
├── assets/                 # Other assets (fonts, icons, etc.)
├── _config.yml             # Jekyll config (if using Jekyll)
├── README.md
└── CLAUDE.md
```

### Technology Stack Options

GitHub Pages supports multiple approaches:

1. **Static HTML/CSS/JS**
   - Pure HTML, CSS, and JavaScript
   - No build process required
   - Immediate deployment

2. **Jekyll (Default)**
   - Static site generator supported by GitHub Pages
   - Uses Markdown and Liquid templates
   - Automatic build on push
   - Config file: `_config.yml`

3. **Custom Static Site Generator**
   - Build locally, commit built files
   - Use GitHub Actions for CI/CD
   - Examples: Hugo, Gatsby, Next.js (static export), Eleventy

### Code Style Guidelines

**HTML:**
- Use semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<footer>`, `<article>`, `<section>`)
- Indent with 2 spaces
- Include proper meta tags for SEO and responsiveness
- Ensure accessibility (ARIA labels, alt text, semantic structure)

**CSS:**
- Mobile-first responsive design
- Use CSS custom properties (variables) for theming
- Organize by component or page
- Consider using a methodology (BEM, SMACSS, or similar)

**JavaScript:**
- Modern ES6+ syntax
- Avoid jQuery unless specifically needed for legacy compatibility
- Use modules when appropriate
- Keep dependencies minimal

**Performance:**
- Optimize images (use modern formats like WebP when possible)
- Minify CSS and JavaScript for production
- Lazy load images and defer non-critical scripts
- Keep total page size reasonable (<3MB initial load)

### Accessibility Requirements

- WCAG 2.1 Level AA compliance as minimum
- Keyboard navigation support
- Proper heading hierarchy
- Sufficient color contrast (4.5:1 for normal text)
- Alt text for all meaningful images
- Form labels and ARIA attributes where needed

### SEO Best Practices

- Include descriptive `<title>` tags (unique per page)
- Add meta description tags
- Use proper heading hierarchy (single H1 per page)
- Include Open Graph tags for social sharing
- Create a `sitemap.xml`
- Add `robots.txt` if needed

## Git Workflow for AI Assistants

### Making Changes

1. **Before Making Changes:**
   ```bash
   # Ensure you're on the correct branch
   git status

   # Pull latest changes
   git fetch origin
   git pull origin <branch-name>
   ```

2. **Making Commits:**
   - Write clear, descriptive commit messages
   - Use conventional commit format when appropriate:
     - `feat:` new features
     - `fix:` bug fixes
     - `docs:` documentation changes
     - `style:` formatting, missing semicolons, etc.
     - `refactor:` code restructuring
     - `test:` adding tests
     - `chore:` maintenance tasks

3. **Pushing Changes:**
   ```bash
   # Push to feature branch
   git push -u origin <branch-name>

   # Retry logic: If push fails due to network, retry up to 4 times
   # with exponential backoff (2s, 4s, 8s, 16s)
   ```

4. **Branch Naming:**
   - Claude branches: `claude/<description>-<sessionId>`
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Documentation: `docs/<description>`

### Creating Pull Requests

When creating PRs:
- Provide clear title describing the change
- Include summary of changes with bullet points
- Reference any related issues
- Add test plan or verification steps
- Request review if applicable

## Common Tasks for AI Assistants

### Creating a New Page

1. Create HTML file in appropriate location
2. Link from navigation/index
3. Ensure consistent styling
4. Test responsiveness
5. Verify accessibility
6. Update sitemap if applicable

### Adding Styling

1. Check if styles should be in existing CSS or new file
2. Follow mobile-first approach
3. Use CSS custom properties for reusable values
4. Test across different viewport sizes
5. Verify color contrast and accessibility

### Adding Interactive Features

1. Prefer vanilla JavaScript over heavy frameworks
2. Use progressive enhancement (work without JS)
3. Handle errors gracefully
4. Test across different browsers
5. Ensure keyboard accessibility

### Updating Content

1. Read existing files first to understand structure
2. Maintain consistent tone and formatting
3. Update navigation if needed
4. Verify all links work
5. Check for spelling and grammar

## Testing Checklist

Before committing changes, verify:

- [ ] All pages load without errors
- [ ] Links work correctly
- [ ] Images display properly (with alt text)
- [ ] Responsive design works on mobile, tablet, and desktop
- [ ] No console errors
- [ ] Accessibility: keyboard navigation works
- [ ] Accessibility: screen reader friendly
- [ ] Cross-browser compatibility (Chrome, Firefox, Safari, Edge)
- [ ] SEO: proper meta tags and headings
- [ ] Performance: page loads quickly

## Common File Patterns

### index.html Template
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Description for SEO">
    <title>Page Title</title>
    <link rel="stylesheet" href="css/main.css">
</head>
<body>
    <header>
        <nav>
            <!-- Navigation -->
        </nav>
    </header>

    <main>
        <!-- Main content -->
    </main>

    <footer>
        <!-- Footer content -->
    </footer>

    <script src="js/main.js"></script>
</body>
</html>
```

### _config.yml Template (if using Jekyll)
```yaml
title: Your Site Title
description: Site description
url: "https://jonathanbowen.github.io"
baseurl: ""

# Build settings
markdown: kramdown
theme: minima  # or custom theme

# Exclude from build
exclude:
  - README.md
  - CLAUDE.md
  - Gemfile
  - Gemfile.lock
```

## Troubleshooting

### Site Not Updating

1. Check GitHub Pages settings in repository
2. Verify branch is correctly configured for deployment
3. Check for build errors in Actions tab
4. Clear browser cache
5. Wait 5-10 minutes for propagation

### Jekyll Build Errors

1. Check `_config.yml` syntax
2. Verify Jekyll version compatibility
3. Check for plugin issues
4. Review GitHub Pages supported plugins

### 404 Errors

1. Verify file paths are correct (case-sensitive)
2. Check `.gitignore` isn't excluding needed files
3. Ensure `index.html` exists in root
4. Verify relative vs absolute paths

## Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Can I Use](https://caniuse.com/) - Browser compatibility

## AI Assistant Guidelines

### Always Do
- ✅ Read existing files before modifying
- ✅ Maintain consistent code style
- ✅ Test changes before committing
- ✅ Write descriptive commit messages
- ✅ Follow accessibility guidelines
- ✅ Use semantic HTML
- ✅ Optimize for performance
- ✅ Create responsive designs
- ✅ Work on designated feature branches

### Never Do
- ❌ Push directly to main without review
- ❌ Add unnecessary dependencies
- ❌ Ignore accessibility requirements
- ❌ Create non-responsive layouts
- ❌ Use inline styles extensively
- ❌ Commit build artifacts (unless required for GitHub Pages)
- ❌ Overcomplicate simple solutions
- ❌ Add features beyond what was requested

### When In Doubt
- Ask for clarification on design preferences
- Suggest multiple approaches for complex features
- Verify technology stack choices
- Confirm before making breaking changes
- Test thoroughly before committing

---

**Last Updated:** January 7, 2026
**Maintained by:** AI Assistants working on this repository
