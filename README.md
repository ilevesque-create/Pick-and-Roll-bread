# 🍞 Pick and Roll Bread — Family Bakery Website

Easy-to-navigate one-page website for our family's baking business.

**Live preview:** Enable GitHub Pages (Settings → Pages → Deploy from branch → main) then visit your Pages URL.

## Files
- `index.html` — entire website (menu, gallery, reviews, order form, contact). No build step needed.
- `README.md` — this guide

## Fill in later (for sister's info)
Search `index.html` for `✏️` or replace these:
- [ ] Address: `123 Main Street, Your Town, USA`
- [ ] Phone: `(555) 123-4567`
- [ ] Email: `hello@pickandrollbread.com`
- [ ] Instagram: `@pickandrollbread`
- [ ] Hours: Mon–Fri 7-6, Sat 8-4, Sun 8-2
- [ ] Menu items + prices (search for `data-price`)
- [ ] Photos: replace Gallery emoji cards with real `<img>` later if you want

## Run locally
Just double-click `index.html`, or:
```
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish to GitHub Pages
1. Create new repo on github.com named `pick-and-roll-bread`
2. Upload `index.html` + `README.md` (or push this folder)
3. Repo Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save
4. Your site will be live in ~1 min at `https://YOUR-USERNAME.github.io/pick-and-roll-bread/`
