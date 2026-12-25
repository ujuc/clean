# CLAUDE.md - Clean Theme

This file provides guidance to Claude Code when working with the "Clean" theme
for the Korean personal blog.

## Theme Overview

Clean is a custom Pelican theme designed for Korean content with a minimalist
aesthetic. It features Korean web fonts, responsive design, and modern web
standards support.

## Directory Structure

```
clean/
├── CLAUDE.md              # This documentation file
├── README.md              # Basic theme information
├── static/                # Static assets
│   ├── css/
│   │   ├── pygments.css   # Syntax highlighting styles
│   │   └── style.css      # Main theme stylesheet
│   └── js/
│       ├── medium-zoom-1.1.0.min.js  # Image zoom, loaded by article.html (see README.md)
│       └── medium-zoom-LICENSE.txt
└── templates/             # Jinja2 templates
    ├── _include/          # Reusable template components
    │   ├── footer.html           # Site footer
    │   ├── ga.html              # Google Analytics
    │   ├── gads.html            # Google AdSense
    │   ├── giscus.html          # Giscus comments
    │   ├── head.html            # HTML head section
    │   ├── nav.html             # Navigation menu
    │   ├── pagination.html      # Page navigation
    │   └── title.html           # Site title display
    ├── archives.html        # Archive page template
    ├── article.html         # Individual article template
    ├── categories.html      # Categories index template
    ├── category.html        # Single category template
    ├── index.html           # Homepage template
    ├── page.html            # Static page template
    ├── pages.html           # Pages directory listing template
    ├── period_archives.html # Year/month/day archives (extends archives.html)
    ├── shell.html           # Base template (all others extend it)
    ├── tag.html             # Single tag template
    └── tags.html            # Tags index template
```

## Key Features

### Typography & Fonts
- **Body**: Nanum Gothic Coding, 0.9rem (Google Fonts)
- **Decorative**: ChusaLove for site title, Binggrae for article titles
  (noonfonts on jsDelivr, `font-display: swap`)
- **Headers**: IBM Plex Sans 400/700 (Google Fonts)
- **Code**: Ubuntu Mono with Nanum Gothic Coding fallback
- **Font Loading**: one Google Fonts `<link>` with preconnect in
  `_include/head.html`; no CSS `@import`

### Responsive Design
- Bootstrap-based responsive grid system
- Mobile-friendly navigation and layout
- Flexible container widths

### SEO & Social
- Open Graph meta tags for social sharing
- Twitter Card support
- Korean language meta tags (ko-KR)
- Article metadata with published/modified dates

### Comment Systems
- Giscus only (`data-lang="ko"`, `data-loading="lazy"`), enabled by `GISCUS`
  in publishconf.py

### Analytics & Monetization
- Google Analytics integration
- Google AdSense support

## Template Hierarchy

1. **shell.html** - Base template with HTML structure, meta tags, navigation
2. **index.html** - Homepage with article summaries and pagination
3. **article.html** - Individual post template with comments and metadata
4. **page.html** - Static pages template
5. **pages.html** - Directory-organized pages listing template
6. **archives.html** - Chronological article listing
7. **categories.html/category.html** - Category-based navigation
8. **tags.html/tag.html** - Tag-based navigation

## CSS Variables

The theme uses CSS custom properties for easy customization:

```css
:root {
  --site-title-font: 'ChusaLove', serif;
  --article-title-font: 'Binggrae', serif;
  --article-title-font-size: 1.8rem;
  --header-font: 'IBM Plex Sans', sans-serif;
  --body-font: 'Nanum Gothic Coding', sans-serif;
  --body-font-size: 0.9rem;
  /* pygments.css */
  --code-font: 'Ubuntu Mono', 'Nanum Gothic Coding', monospace;
}
```

## Framework Dependencies

- **Jinja**: fast, expressive, extensible templating engine.
- **Bootstrap 5.3.9**: CSS only, pinned with SRI; no Bootstrap JS is loaded
- **Font Awesome**: kit `44208652df` on v7; the version is set in the
  fontawesome.com kit dashboard, not in this repository
- **Pygments**: `dracula` token styles generated for `.highlight` (Markdown)
  and `pre.code` (reStructuredText `.. code::`); the regeneration command is
  in the header comment of `static/css/pygments.css`
- **SRI**: only version-pinned jsDelivr assets carry `integrity`; the FA kit,
  giscus, gtag and AdSense scripts change server-side and cannot

## Customization Guidelines

When modifying this theme:

1. **Maintain Korean Typography**: Preserve Korean font selections and sizing
2. **Respect Template Structure**: Use the established template hierarchy
3. **Follow Bootstrap Conventions**: Maintain responsive grid patterns
4. **Update CSS Variables**: Use custom properties for consistent theming
5. **Test Mobile Layout**: Ensure responsive behavior across devices

## Template Variables

Key Pelican variables used throughout templates:

- `SITENAME`, `AUTHOR` - Site metadata
- `DEFAULT_LANG` - `<html lang>` value (`ko`)
- `SITEURL` - Base URL for links
- `MENU` - Navigation menu items with Font Awesome icons
- `PAGE_MENU` - Second menu group rendered after `MENU` (same name/link/icon tuples)
- `article.title`, `article.summary`, `article.tags` - Article metadata
- `article.locale_date`, `article.locale_modified` - Localized dates
- `pages` - Collection of static pages for directory organization

## Integration Notes

This theme integrates with the main blog's configuration:
- Uses Korean timezone (Asia/Seoul)
- Supports both Markdown and reStructuredText
- Compatible with Mermaid.js diagrams
- Works with custom CLI management tools
