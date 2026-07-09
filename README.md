<<<<<<< HEAD
# Sarngi Portfolio — Personal Portfolio

A clean, responsive static portfolio website built with HTML, CSS and vanilla JavaScript. This repository contains the site assets (styles, scripts, images) under the `public/` folder and a single-page entry at `index.html`.

## Summary

This project is a single-page portfolio template showcasing projects, technical skills, and contact information. It was adapted for Sarngi Kumbhani (GitHub: @Sarngi1524).

Key features
- Responsive layout with Bootstrap grid
- Lightweight animations using Animate.css and AOS
- Theme toggle support (dark/light)
- Simple preloader and navigation hamburger

## Tech stack
- HTML5
- CSS3 (plain CSS + organized files in `public/css/`)
- JavaScript (plain JS in `public/js/`)
- Optional: Node/Express (if you decide to convert to a dynamic site)

## Repo structure

Root
- `index.html` — single page entry
- `public/` — all static assets
	- `public/css/` — stylesheets
	- `public/js/` — scripts (index.js, rollUp.js, toggleTheme.js)
	- `public/content/` — images and media
	- `public/dist/` — third-party static assets (hamburger css)

## Run locally

This is a static site; serve the folder via a local HTTP server to avoid file:// path issues.

Using a local static server (recommended):

If you have Node/npm installed you can use a lightweight static server:

```powershell
npx http-server -p 8000
# or
npx serve .
```

Then open http://localhost:8000 in your browser.

## Customize
- To change the displayed name, edit the title and heading in `index.html` (they are already set to `Sarngi Kumbhani`).
- Replace images in `public/content/` to update profile/project graphics.
- CSS lives in `public/css/` and is split by section for easy edits.

## Notes
- External CDN assets are used (Bootstrap, AOS, Animate.css). If you need full offline support, download those files and update the `index.html` references.
- Some live links and domains (e.g. `borisedison.in`) may still appear in project descriptions or project live URLs — update them in `index.html` if you want to replace those domains.

## License
This project is released under the MIT License. See `LICENSE.txt` for details.

## Author
Sarngi Kumbhani — https://github.com/Sarngi1524

=======
# Devfolio
My personal portfolio Website
>>>>>>> 7a6a9d8cecbd0d497a5fbb59762ab3ec653b87bb
