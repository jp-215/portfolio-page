# 🧑‍💻 Personal Portfolio (React)

A personal portfolio landing page — React 18 + Babel via CDN (no build step), rendering from
`resume.json` at runtime. Hero, skills, experience timeline, projects grid, socials.

**Built by the [intelligent-router](https://github.com/jp-215/intelligent-router)**, which split
the work across model tiers to minimize cost:
- `resume.json` (data) → `gemini-3.5-flash` (mini)
- About/bio copy → `gemini-3.5-flash` (mini)
- React `index.html` (UI) → `gemini-3.1-pro-preview` (pro)

Open `index.html` (served over HTTP) or see the live GitHub Pages URL.
