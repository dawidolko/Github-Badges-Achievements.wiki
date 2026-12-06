# FAQ

**Why do some tiers show `(?)`?**
GitHub has not published those thresholds. The reference leaves them unknown rather than inventing numbers.

**Can I hide achievements on my profile?**
Yes. The page links to [GitHub profile settings](https://github.com/settings), where achievements can be turned off.

**Why does my Starstruck or Quickdraw badge look different from the one here?**
These two badges follow your emoji skin-tone preference in [appearance settings](https://github.com/settings/appearance). The page shows all six variants.

**Can I still earn Mars 2020 Contributor or Arctic Code Vault Contributor?**
No. Both are listed under badges that are no longer earnable and are kept for the record.

**Which file should I edit, `README.md` or `index.md`?**
The live site is built from `index.md`. `README.md` is what GitHub shows on the repository page. They cover the same content but are separate files, so a change to one does not reach the other.

**How do I change the page title or description in search results?**
Edit the entry for `index.md` in `_data/pages.json`; `_layouts/default.html` reads the title and description from there.

**Can I reuse the badge images?**
The code and text are MIT-licensed, but the badge artwork belongs to GitHub, Inc. and is not covered by that licence (see `CREDITS.md`).
