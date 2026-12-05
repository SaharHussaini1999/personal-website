# Sahar Hussaini — Personal Website

A personal website for TSIS #01 (Software Engineering, KBTU). It is available in three languages: English, Dari and Russian.

## Live site
https://saharhussaini.freedev.app

## Files
| Path | What it does |
|---|---|
| `index.html` | Page structure (semantic HTML) |
| `css/style.css` | All styling: black and green theme, responsive layout, animations |
| `js/i18n.js` | All text in the three languages (content kept separate from layout) |
| `js/main.js` | Language switcher, mobile menu, scroll animations |
| `assets/sahar.jpg` | Profile photo |
| `assets/favicon.svg` | Browser tab icon |
| `.htaccess` | Forces HTTPS and adds security headers on InfinityFree |
| `docs/diagrams/` | Mermaid source for the sitemap and UML diagrams |

## How the language switch works
- Every text element has a `data-i18n="key"` attribute.
- `main.js` looks up the key in `window.I18N[lang]` and puts the text in the element.
- It also sets `<html lang>` and `dir` (`rtl` for Dari), the page title and the meta description.
- The chosen language is saved in `localStorage` and in the URL (`?lang=fa`).

## Run locally
Open `index.html` in a browser. No build step or packages are needed.

## Deploy (InfinityFree)
1. Create a free account and a free subdomain on InfinityFree.
2. Open **File Manager** and go to the `htdocs` folder.
3. Upload `index.html`, `.htaccess`, and the `css`, `js` and `assets` folders.
4. Turn on free SSL and open the site with `https://`.
5. Check all 3 languages on a computer and on a phone.

## License
Code: MIT. Photo and personal content: © 2026 Sahar Hussaini, all rights reserved.
Fonts: system fonts only (no external font service).
