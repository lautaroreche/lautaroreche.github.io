# Personal Portfolio 🌐

## Description ℹ️
Source code of my personal portfolio, live at [lautaroreche.github.io](https://lautaroreche.github.io/). A static site built with HTML, CSS and vanilla JavaScript, hosted on GitHub Pages.

## Structure 🗂️
- `index.html` → page structure and hero.
- `css/style.css` → styles and design tokens.
- `js/portfolio.js` → renders each section from the JSON files.
- `json/` → content: `projects.json`, `technologies.json`, `experience.json`, `education.json`, `certifications.json`.

To update the content, edit the JSON files; no build step is needed.

## Run locally 🚀
```bash
git clone https://github.com/lautaroreche/lautaroreche.github.io
cd lautaroreche.github.io
python3 -m http.server
```
Then open `http://localhost:8000` (the JSON files are loaded with `fetch`, so the page needs to be served rather than opened as a file).

## Let's Connect! 📧
- **LinkedIn**: [lautaroreche](https://www.linkedin.com/in/lautaroreche/)
