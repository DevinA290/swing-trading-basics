# Progress

## 2026-12-15: stop limit lesson with real screenshots, DMI settings

- Lesson 13 (Stop loss): the three text placeholders are now five real steps (`sl1.jpg` to `sl5.jpg`).
  Added "Stop and limit: which is which" with a price ladder (HTML/CSS, `.lad`), why leave a gap, how
  to pick them, GTC not Day, and a "Watch out" box. The placeholder style (`.slot`) is gone from
  `index.html` because nothing used it any more. No screenshots are missing from the page now.
- Lesson 8: added step 4, the DMI colors (`dmi.jpg`).
- Glossary: added Stop limit order and Stop price.
- Lesson 9 already pointed to the "in the money" explanation, so nothing changed there.
- How the phone screenshots are made, for next time: crop the 1320x2868 original to 1320x2543 starting
  150 pixels down, cover any account number with a flat #E8E8E8 box, draw the red box (#D64545, about
  4 pixels, rounded), resize to 560x1079, save as JPEG quality 84.

## 2026-12-15: strikes and puts explained

- New Lesson 10, "Strikes and puts, spelled out", in Part 3 right after Option basics. It was too long
  to fit inside Lesson 9, so it is its own lesson. Lesson 9 is unchanged.
- Renumbered: The Step 2 alert is now Lesson 11, Place a trade is 12, Stop loss is 13. No links
  pointed at lesson numbers, so none needed changing (`account.html` and `step3.html` untouched).
- Glossary: updated Call, Put and Strike, added Time value.
- Added one small table style (`.tbl`) to `index.html` for the call and put examples.

## Published on 2026-12-13

- Repo: https://github.com/DevinA290/swing-trading-basics (public).
  It was created private first, but GitHub Pages refused it ("Your current plan does not support
  GitHub Pages for this repository"), so it was made public.
- GitHub Pages serves the `main` branch root at https://devina290.github.io/swing-trading-basics/
- Checked live on 2026-12-13: the page loads, all 19 pictures load, and the noindex tag is present.
- Note: search engines only read `robots.txt` at the top of a domain (devina290.github.io/robots.txt),
  not inside a project folder, so the `noindex` meta tag in `index.html` is what keeps this page out
  of search results. Keep it.

**To update the live site** after editing files in `~/projects/swing-trading-basics`:

```bash
cd ~/projects/swing-trading-basics && git add -A && git commit -m "Update site" && git push
```

It redeploys on its own in a minute or two. This repo's own git settings send pushes through the
`gh` login (DevinA290), because the Mac's saved GitHub password belongs to another account and gets a
403. If a push is ever refused, check `gh auth status`. If a changed picture still shows the old version, rename
the file (or add `?v=2` to its `src` in `index.html`) so browsers fetch the new one.

**To unpublish** (takes the site offline; the repo and files stay as they are):

```bash
gh api -X DELETE repos/DevinA290/swing-trading-basics/pages
```

**To bring it back:**

```bash
gh api -X POST repos/DevinA290/swing-trading-basics/pages -f 'source[branch]=main' -f 'source[path]=/'
```
