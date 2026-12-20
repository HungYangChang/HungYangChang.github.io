# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

James (Hung-Yang) Chang's personal portfolio website: a static single page built with vanilla HTML, CSS, and JavaScript, hosted on GitHub Pages. Its content mirrors the LaTeX CV (kept in a separate `CV` repo); when the CV changes, the site should be updated to match.

## Architecture

- **Single page**: all content is in `index.html`; all JavaScript is inline at the bottom of that file
- **No build process**: edit and refresh. Do not add build tools or dependencies
- **Static hosting**: GitHub Pages deploys the `main` branch automatically (live within 1-2 minutes)

### Key Files
- `index.html` - content plus inline script
- `style.css` - all styling, themed through CSS variables
- `.nojekyll` - disables Jekyll processing on GitHub Pages
- `attachment/` - CV PDF and the original profile photo
- `picture/` - web-sized profile photo (`profile.jpg`), favicon, university logos (`*-256.png`), pet photos

### Page structure
Sticky top bar (section nav, language toggle, theme toggle, version history) → hero → stats strip → sections: `about-education` (About summary only), `experience`, `skills`, `education`, `publications`, `app-gallery` (personal + academic projects), `awards`, `hobbies`. The hero, stats strip and sections are all inside `<main id="main">` (the skip link's target).

Each section is `<section id>` containing `.section-header` (number, `h2`, `.minimize-btn`) and `.section-content > .section-inner`.

### Features

**Trilingual (EN/ZH/FR)**
- English is the markup itself; Traditional Chinese goes in a `data-zh` attribute and Canadian French in a `data-fr` attribute on the same element
- On load the script caches the English `innerHTML` of every `[data-zh], [data-fr]` element into `data-en`, then swaps `innerHTML` on toggle
- Fallback: an element with no attribute for the chosen language shows the cached English. Dates, GPA labels, stats values and some skill chips have `data-fr` only, because the Chinese version keeps them in English
- Every element with `data-zh` must also have `data-fr`; where French keeps the English wording (publication titles, app names), repeat the English text in `data-fr`
- `data-zh` / `data-fr` may contain HTML; use single quotes for attributes inside them, and keep the same tags and links as the English
- Never nest a `data-zh` / `data-fr` element inside another one (the outer swap would destroy the inner one); put the attribute on the innermost text element
- Links needing a different URL use `data-zh-href` / `data-fr-href`; a missing one falls back to the English `href`
- French typography: decimal comma, `&nbsp;` before `%`, `:` and units and as the thousands separator, lowercase month abbreviations
- To add a language: add its `data-xx` attributes, a `#lang-xx` button in `.language-toggle`, and an entry in the `languages` object in the script

**Theme (light/dark)**
- Light tokens in `:root`, dark tokens in `body[data-theme="dark"]`; with no saved choice the page follows the visitor's system setting (`prefers-color-scheme`), and only an explicit toggle is saved to localStorage
- All colours must come from the variables, never hard-coded or inline (the print stylesheet overrides the variables to print on white)

**Collapsible sections**
- `.minimize-btn` toggles the `minimized` class on its section; CSS animates the collapse
- The experience section is never restored as collapsed on page load

**Matrix rain**
- Canvas behind the page; colour, fade and opacity come from `--rain-color`, `--rain-fade`, `--rain-opacity`
- Paused when the tab is hidden; not started when the visitor prefers reduced motion

**localStorage keys**: `preferredTheme`, `preferredLanguage`, `minimizedSections`

## Development

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

When making changes, verify: both themes, all three languages (French strings are the longest), section collapse, the nav highlight, and a phone-width layout (~390px).

## Content Management

### Updating from a new CV
1. Copy the new PDF to `attachment/CV_Hung_Yang_Chang_YYYY_MM_DD.pdf` and remove the old one
2. Update the CV link and its "Updated" label in the hero (the English text, `data-zh` and `data-fr`)
3. Bring the hero title, stats strip, About summary, Experience, Skills, Publications, Projects and Awards in line with the CV
4. Add a line to the version history list in the top bar

### Adding an experience / publication / project
Copy an existing item in the relevant section and add `data-zh` and `data-fr` to every translatable element.

### Images
Resize before adding (the site has no build step): e.g. `sips -Z 900 in.jpeg --out picture/out.jpg`.
