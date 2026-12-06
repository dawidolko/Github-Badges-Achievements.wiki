# GitHub Badges and Achievements

A reference for the achievements that appear on a GitHub profile: what each badge is, how it is earned, and how many actions each tier (default, bronze, silver, gold) takes. Where GitHub has never published a threshold, the tables show `(?)` instead of a guess.

This is an adaptation of [GitHub-Achievements](https://github.com/drknzz/GitHub-Achievements) by Kamil Jankowski ([drknzz](https://github.com/drknzz)), MIT licence. The [LICENSE](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/LICENSE) keeps both copyright lines (Kamil Jankowski 2022, Dawid Olko 2024). The badge artwork belongs to GitHub, Inc. and is not covered by the MIT licence; see [CREDITS.md](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/CREDITS.md). The project is not affiliated with or endorsed by GitHub.

Live site: [achievements.dawidolko.pl](https://achievements.dawidolko.pl/)

## What is in it

- Every current achievement with the threshold of each tier
- Step-by-step notes for Quickdraw, YOLO, Galaxy Brain, Pull Shark, Starstruck, Pair Extraordinaire and Public Sponsor
- Achievements still being tested (Heart On Your Sleeve, Open Sourcerer)
- Skin-tone variants of Starstruck and Quickdraw
- Badges no longer earnable: Mars 2020 Contributor and Arctic Code Vault Contributor
- How tiers and profile highlights work
- Badge images committed to the repository, so the tables still render if an external host goes away

## How the site is built

- [`index.md`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/index.md) is the page content; [`README.md`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/README.md) carries the same reference for readers on GitHub.
- Jekyll on GitHub Pages renders it with the `jekyll-theme-midnight` theme set in [`_config.yml`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/_config.yml) and a custom [`_layouts/default.html`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/_layouts/default.html).
- The layout takes the page title and description from [`_data/pages.json`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/_data/pages.json), sets a Content-Security-Policy, and can shift heading levels per page.
- Images used by the site are WebP copies in `assets/site/`; the original PNGs are in `images/` and `assets/badges/`.
- [`CNAME`](https://github.com/dawidolko/Github-Badges-Achievements/blob/main/CNAME) holds `achievements.dawidolko.pl`. There is no GitHub Actions workflow; GitHub Pages builds the Jekyll site from `main`.
- An accessibility panel (`a11y/`) is included on the page.

## Pages

- [[FAQ]]
- [[Support]]
