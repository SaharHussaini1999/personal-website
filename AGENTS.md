# AGENTS.md — instructions for AI coding assistants

## Scope
A static, three-language (English, Dari, Russian) personal website for Sahar Hussaini, a KBTU student.
No backend, no database, no login, no tracking and no cookies.

## Commands
- Run: open `index.html` in a browser.
- There is no build, install or test runner. Check changes manually in the browser at 375px, 768px and 1280px widths.

## Conventions
- All visible text lives in `js/i18n.js`. Never hard-code text in `index.html` without a `data-i18n` key.
- Every key must exist in `en`, `fa` and `ru`.
- Dari uses `lang="fa-AF"` and `dir="rtl"`. Use CSS logical properties (`inset-inline-start`, `padding-inline-start`) so the layout mirrors correctly.
- Colours: black background and green accent (`--green: #3ddc84`). Use only the CSS variables in `:root`.
- Keep the page accessible: semantic tags, alt text, visible focus, `prefers-reduced-motion` support.
- Do not add external packages or frameworks.

## Privacy rules (must not break)
- Never add a phone number, home address, grades, ID numbers or documents.
- Contact uses only the email address and the GitHub link.
- Do not invent achievements or facts. Only use information the owner gave.

## Acceptance criteria
- All 3 languages are complete, and switching works from every section.
- The layout works on mobile and desktop with no horizontal scrolling.
- All links open correctly, and external links use `rel="noopener noreferrer"`.
- The site loads over HTTPS on InfinityFree.
