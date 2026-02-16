# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static website for "ノバコネクト株式会社" (NovaConnect Inc.), a fictional AI customer support company. The site is a single-page Japanese corporate landing page.

## Architecture

- **index.html**: Single-file static site containing all HTML, CSS, and JavaScript inline
- **Styling**: Tailwind CSS via CDN (`cdn.tailwindcss.com`), plus custom CSS for scroll animations (`.fade-up` / `.is-visible`)
- **Fonts**: Google Fonts (Noto Sans JP + Inter)
- **JavaScript**: Vanilla JS at the bottom of `<body>` handling navbar scroll effect, mobile menu toggle, IntersectionObserver animations, and contact form submission
- **assets/**: Contains `favicon.svg`
- **test/**: Misc test files (Python script, Iris CSV dataset) — not related to the main site

## Development

No build tools or package manager. Open `index.html` directly in a browser or use any static file server:

```
python3 -m http.server 8000
```

## Language

Site content is in Japanese. Use Japanese for user-facing text when editing the site.
