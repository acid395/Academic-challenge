# Academic Challenge Website

A static site for Academic Challenge, generated from data files by a small
Node script. Deployed output is plain HTML/CSS/JS in `dist/`.

## Run it locally

```
npm install                 # only needed once, for Playwright (testing)
node build.js                # generates the site into dist/
node scripts/serve.js        # serves dist/ at http://localhost:8080
```

Then open http://localhost:8080. Re-run `node build.js` after any data or
template change and refresh the browser.

## Project structure

```
data/            content — JSON, edited directly or via the /admin panel
  site.json      club-wide copy, meeting info
  contact.json   contact page content
  instagram.json home page Instagram feed (manual list or live widget)
  programs/      one <slug>.json per program
  people/        one <id>.json per officer/captain/alumnus
  *.js           thin loaders/shims so the templates can `require` the JSON

lib/
  render.js      shared helpers: nav, breadcrumbs, footer sitemap, avatars,
                  tables — everything URL/derivation-related lives here
  templates/     one file per page type; each reads from data/ via render.js

public/          static assets copied as-is into dist/
  admin/         the Sveltia/Decap CMS panel (index.html + config.yml) → served at /admin/
  css/styles.css design system ("Scoreboard")
  js/main.js     dropdown/mobile-nav/scroll-spy behavior
  assets/photos/ person photos (manual)
  assets/uploads/ photos added through the admin panel

scripts/
  serve.js       zero-dependency local static server
  screenshot.js  Playwright screenshot helper
  crawl-links.js internal link/anchor checker
  interact-check.js  Playwright interaction smoke test (dropdowns, nav, scroll-spy)

build.js         the generator — run this after any data/template change
dist/            generated output — this is what you deploy
```
