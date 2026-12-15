# Task 4: Make a Website Mobile-Friendly Using CSS Media Queries

I took a desktop-only cafe page and converted it to a responsive layout using CSS media queries.

## Folders
- `before/` - the original desktop-only page (fixed 1200px widths, no viewport tag). It overflows on phones.
- `after/` - the responsive version (open `after/index.html`).
- `screenshots/` - before and after views.

## What I changed
- Added `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Replaced fixed pixel widths with `%`, `rem`, `min()`, `clamp()` and `max-width`
- Made images scale with `max-width: 100%; height: auto`
- Wrote media queries for `max-width: 768px` and `max-width: 480px`
- Stacked the 3-column sections into one column on mobile and used 2/1 columns for the gallery
- Collapsed the nav into a hamburger menu (CSS-only, no JavaScript)
- Reduced hero image height and font sizes on small screens
- Stacked the footer columns on mobile
- Checked there is no horizontal scrolling

## How I tested
Opened with Live Server and used Chrome DevTools device toolbar (`F12` then `Ctrl+Shift+M`) at 375px, 768px and desktop widths.

## Tools
VS Code, Chrome DevTools, Live Server
