# Architecture

A small Jekyll site. GitHub Pages builds it from the `main` branch; there is nothing to compile by hand.

## Folder structure

```text
index.md            the page of the website
README.md           the same reference for readers on GitHub
_config.yml         title, theme and address of the site
_data/pages.json    page title, description and heading levels
_includes/          parts of the page head
_layouts/           default.html, the layout of the site
_sass/, assets/css/ styles
assets/steps/       step by step notes for each achievement
assets/badges/, images/   badge images (PNG)
assets/site/        WebP and SVG copies used by the website
a11y/               accessibility panel
```

## How the site is built


- [`index.md`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/index.md) is the page content; [`README.md`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/README.md) carries the same reference for readers on GitHub.
- Jekyll on GitHub Pages renders it with the `jekyll-theme-midnight` theme set in [`_config.yml`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/_config.yml) and a custom [`_layouts/default.html`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/_layouts/default.html).
- The layout takes the page title and description from [`_data/pages.json`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/_data/pages.json), sets a Content-Security-Policy, and can shift heading levels per page.
- Images used by the site are WebP copies in `assets/site/`; the original PNGs are in `images/` and `assets/badges/`.
- [`CNAME`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/CNAME) holds `achievements.dawidolko.pl`. There is no GitHub Actions workflow; GitHub Pages builds the Jekyll site from `main`.
- An accessibility panel (`a11y/`) is included on the page.
